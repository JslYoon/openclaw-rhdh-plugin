# Using this plugin with OpenClaw Enterprise (OCE)

This repository is the plugin. `scripts/build-oce-package.sh` adapts it into
the package layout OCE's managed plugin catalog loads, so the scripts and
skills you see here ship to agents unchanged.

These instructions cover the full path from this repository to a deployed
agent that reads your RHDH catalog. They were verified on an OpenShift
cluster on 2026-12-03 against an `openclaw-enterprise` checkout at upstream
main (`4f80cd4430`) plus the plugin support branch; see
[Verification status](#verification-status) for exactly what was proven.

## Prerequisites

- An OCE installation, at a revision that includes managed static Bearer
  Connection Templates for plugin credentials (upstream PR #7725 or newer).
- RHDH running and reachable from the cluster, with a static backend token
  registered (see [Obtaining a portal token](README.md#obtaining-a-portal-token)
  in the README).
- An `openclaw-enterprise` checkout whose controller carries this plugin's
  credential policy (see step 2).
- `jq`, Docker, and the OCE `occ` CLI built from the matching checkout
  (`go build -o bin/occ ./cmd/occ`).

## 1. Generate the OCE package

```sh
scripts/build-oce-package.sh <output-directory> <rhdh-base-url>
```

Example:

```sh
scripts/build-oce-package.sh ../openclaw-enterprise/apps/controller/plugins/oce-rhdh \
  http://rhdh-pilot-developer-hub.rhdh.svc.cluster.local:7007
```

The generator:

- Copies `scripts/rhdh-catalog` and `scripts/rhdh-publish` unchanged and adds
  a thin `bin/rhdh` dispatcher (`rhdh catalog …`, `rhdh publish …`). The
  default `RHDH_BASE_URL` is baked into the dispatcher; the environment can
  still override it.
- Merges `skills/rhdh/SKILL.md`, `RHDH.md` and `GIT.md` into the single skill
  document OCE verifies.
- Emits `ai.openclaw.oce/release.json` with real digests for the skill and
  the executable, and `ai.openclaw.oce/operations.json` describing the
  token-credentialed catalog reads.
- Pins the RHDH endpoint into the package. The endpoint is a per-deployment
  decision: regenerate the package when the RHDH URL changes.

The RHDH host must be a DNS hostname. The plugin's scripts reach RHDH through
`curl`; OCE's request rules and the sandbox fence therefore name
`/usr/bin/curl` as the connecting binary.

## 2. Controller-side pieces (openclaw-enterprise checkout)

The package alone is not a plugin. The OCE checkout needs three things; the
`feat/rhdh-plugin` branch of `JslYoon/openclaw-enterprise` carries them as a
reference:

1. The generated package at `apps/controller/plugins/oce-rhdh/` and its
   entry in `apps/controller/plugins/marketplace.json`.
2. The credential policy at
   `apps/controller/src/drivers/plugin/rhdh/credential-policy.ts`, registered
   in `managed-catalog.ts`'s `cliCredentialPolicies`. The policy accepts a
   static TokenService source whose `static_bearer` Connection Template
   covers the reviewed catalog reads on the pinned RHDH host.
3. The runtime image Dockerfile section that installs `bin/` under
   `/usr/local/lib/oce/plugins/rhdh/bin/` and verifies the release digests
   at build time.

The controller validates the package eagerly at startup: a digest mismatch
or malformed release crashes the API pod. If the API boots, the package is
loaded.

## 3. Build and install the images

Build the controller and runtime images from the checkout (see the
repository's `production-installation-preparation.md`), then install OCE with
those images. On OpenShift, the internal registry needs flat repository
names (`oce-system/openclaw-controller`, not `openclaw/controller`) and the
ImageStreams created before the first push.

## 4. Installation settings

Add these to the Installation (through `upgrade_installation`):

- `drivers.plugin` must include the OpenClaw plugin driver alongside the
  Codex one, or plugin capabilities return `501`:

  ```json
  "drivers": { "plugin": [
    { "id": "codex-plugin", "configuration": { "catalogSource": "openai-curated" } },
    { "id": "occ-plugin", "configuration": {} }
  ] }
  ```

- `sandboxNetworkPolicyCeiling` must admit the model endpoint for the
  harness binary the agent uses (the stock Codex binary for Codex agents,
  `/usr/local/bin/node` for OpenClaw agents).
- The `rhdh-catalog` fence rule in
  `drivers.sandbox.configuration.policy.networkPolicies`, granting
  `/usr/bin/curl` to the RHDH service on its port.

## 5. Register the RHDH credential

Create a `static_bearer` Connection Template for the RHDH catalog reads
(installation-wide, or in the agent's namespace), then a static source that
carries the portal token:

```json
POST /connection-templates
{ "displayName": "RHDH catalog", "mode": "static_bearer",
  "destinations": [
    { "method": "GET", "host": "rhdh-pilot-developer-hub.rhdh.svc.cluster.local",
      "port": 7007, "path": "/api/catalog/entities/**" } ] }
```

```json
POST /namespaces/<ns>/credential-sources
{ "name": "fred-rhdh-rhdh", "type": "static",
  "connectionTemplateId": "ctp_…", "secret": "<portal token>" }
```

The template's destinations must cover the reviewed requests; admission
narrows them to the exact authorized request.

## 6. Create the agent

The model source authenticates the harness; the RHDH source binds **only**
through the plugin's credential slot — do not list it in
`credentialSources` (the API refuses with
*"This TokenService source must authenticate the selected Agent Harness"*):

```json
POST /namespaces/<ns>/agents
{ "name": "fred-rhdh", "configurationId": "cfg_…",
  "executionMode": "dedicated", "gatewayManagedMode": true,
  "harnessAuth": { "method": "credential_source", "sourceId": "<model source>" },
  "credentialSources": [{ "sourceId": "<model source>" }] }
```

Grant the agent's principal `operate` on both sources, provision transport,
then enable the plugin — resolve the release SHA from capabilities and bind
the RHDH source in the slot:

```json
GET  /namespaces/<ns>/agents/<id>/plugins/capabilities
PATCH /namespaces/<ns>/agents/<id>
{ "configurationId": "cfg_…",
  "plugins": { "occ-plugin:rhdh@<version>": { "enabled": true,
    "driverPolicy": { "releaseSha256": "<from capabilities>",
                      "credentials": { "account": "<rhdh source>" } } } } }
```

Deploy with the model provider override your credential authorizes.

Two API quirks observed repeatedly: a first `POST /configurations` or
`POST /agents` can answer `409` and succeed with the identical body on
retry; and on OpenShift the bootstrap `default` namespace can fail its
reconcile deadline before the worker starts — create a fresh namespace
instead and apply the tenant RBAC immediately.

## 7. OpenShift specifics

- Grant the `nonroot-v2` security context constraint in every namespace
  running OCE workloads (see the upstream `openshift.md` guide).
- The agent-deploy policy renderer must select `openshift-dns`/`dns-default`
  on ports 53 and 5353 (OVN-Kubernetes evaluates egress policy after DNAT).
- OpenClaw-harness agents need an ingress NetworkPolicy admitting TCP 18791
  from the node CIDR to the gateway pods, or the worker never sees the
  runtime become ready:

  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata: { name: allow-status-proxy-openclaw-gateways, namespace: <tenant> }
  spec:
    podSelector: { matchLabels: { openclaw.dev/workload-role: gateway } }
    policyTypes: [Ingress]
    ingress:
    - from: [{ ipBlock: { cidr: 10.0.0.0/16 } }]
      ports: [{ port: 18791, protocol: TCP }]
  ```

## Verification status

Verified live on 2026-12-04 (OpenShift, OCE at upstream main + plugin
branch; record in `verification/fred-rhdh-20261204.md`): the generated
package loads in the running controller, both connection templates
register, the RHDH source reaches `ready`, the plugin is enabled with the
pinned release SHA and the bound credential slot, the deployment passes
credential-policy admission, `RHDH_TOKEN` is delivered into the harness's
credentialed plugin service processes, and an agent catalog request
reaches RHDH through the authorized route.

Root cause of the last mile (found 2026-12-04, after rebasing onto
upstream #7770/#8147): a CLI plugin with a bound credential runs through
a **`commands/` wrapper** in the plugin catalog. The OCE runtime image
installs `deploy/runtime/managed-cli.cjs` as
`/usr/local/lib/oce/plugin-catalog/<package>/commands/<executable>`; the
native worker entrypoint puts `commands/` on the worker PATH and records
the issued placeholder in the worker tool data; the wrapper resolves the
placeholder and execs the real `bin/` executable with the credential
environment set. **The OCE checkout's runtime Dockerfile must install
this wrapper for the package** (one COPY line, mirroring Google
Workspace) — without it the package falls back to the unbound `bin/`
path and shell invocations never receive the credential. The fork branch
`feat/rhdh-plugin` carries the line; regenerate this package and rebuild
the runtime image together.

Not yet verified: a completed model turn that returns catalog data. The
verification cluster expired immediately after the wrapper fix was
committed; rebuild, redeploy, and run the catalog turn on the next
cluster, then record it in `verification/`. Three Installation requirements
discovered during verification are folded into the steps above: the
`occ-plugin` driver registration, ceiling entries for every destination
and binary (the plugin's requests must fall within
`sandboxNetworkPolicyCeiling`), and no overlapping sandbox default
network rule (a fence rule on the same destination makes admission refuse
to narrow it). On OpenShift, also pin the tenant namespace's SCC UID
range to the sandbox UID (`oc annotate namespace <tenant>
openshift.io/sa.scc.uid-range=10001/1`).
