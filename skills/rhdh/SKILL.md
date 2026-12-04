---
name: rhdh
description: Use Red Hat Developer Hub and Backstage - query the software catalog, analyze blast radius from relations, and publish TechDocs through pull requests.
---

# Red Hat Developer Hub / Backstage

Read `RHDH.md` beside this skill first: it explains what the portal is,
the catalog model, and what you may and may not do.

The `RHDH_BASE_URL` environment variable holds the portal base URL. The
`RHDH_TOKEN` environment variable holds the portal backend token. The token
authorizes exactly what the portal's RBAC policies allow for this identity.
Never print the token. Never write the token to output, files, or pull
requests.

Two scripts are installed beside this skill:

- `rhdh-catalog` reads the catalog. It is read-only.
- `rhdh-publish` opens a pull request with generated documentation.

Credential rules:

- `RHDH_TOKEN` is provisioned for the `rhdh-catalog` command through the
  managed plugin wrapper. Never assign or export `RHDH_TOKEN` yourself, and
  never read or print its value. If the command reports a missing token,
  state that the credential is unavailable instead of working around it.
- Invoke the commands exactly as documented. Do not invent token file paths
  or base URLs; `RHDH_BASE_URL` is provisioned with a default.

## Read the catalog

Read one entity. Kind, namespace, and name are case-sensitive. Query first
when a value is unknown. Do not guess values.

```sh
rhdh-catalog get --kind Component --namespace default --name payments-api
```

List entities with filters. Request only the fields the task needs. Use
`limit` and page through large results.

```sh
rhdh-catalog query --filter kind=Component --filter spec.type=service --fields metadata.name,spec.owner
```

## Blast radius

Before you report the effect of a change, read the entity's relations. The
`relations` array connects the entity to other catalog entities. For a
dependency or upgrade analysis, collect these items for each affected entity:

1. The entity itself and its owner.
2. `dependsOn` and `dependencyOf` relations.
3. The owner of every related entity.

```sh
rhdh-catalog relations --kind Component --namespace default --name payments-api
```

The command returns the entity's `relations` array. Each entry has a `type`
and a `targetRef` like `component:default/charging-api`.

## Publish TechDocs

Generate a maintainer and developer manual from the service source code. The
output is NOT an end-user manual. Do not write end-user instructions or
marketing copy.

1. Read the repository of the owning service. Start from the source code, not
   from existing documents. Read the build files, the entry points, and the
   test layout.
2. Draft the manual with these sections:
   - Architecture: components, data flow, and external dependencies.
   - Module layout: the purpose of each top-level directory or package.
   - Local development setup: prerequisites, commands, and expected results.
   - API reference: the operations or interfaces that the service exposes.
   - Operational notes: configuration, logs, metrics, and failure behavior.
3. Write the output as a MkDocs site: a `mkdocs.yml` file with `site_name`
   set to the service name, and one Markdown file per section under `docs/`.
   Include a `docs/index.md` landing page that lists the sections — MkDocs
   builds no site root without it, and the TechDocs viewer 404s.
   In `mkdocs.yml`, write `nav` paths relative to the `docs/` directory:
   `architecture.md`, not `docs/architecture.md`. A `docs/` prefix makes
   MkDocs look for `docs/docs/architecture.md`; the section pages then 404.
4. Run `mkdocs build --strict` when MkDocs is available. Fix warnings that
   report broken links or missing files. When MkDocs is not available, state
   in the pull request that the build was not validated.
5. Publish with `rhdh-publish`. Never push directly to a protected branch.
   Never commit to the default branch. The `GITHUB_TOKEN` environment
   variable holds the repository credential for the pull request.

```sh
rhdh-publish --repo my-org/payments-api --branch docs/regen-manual --title "docs: regenerate maintainer manual"
```

## After merge — how RHDH builds the site

Know these behaviors when you report the status of a published manual or
diagnose a failed build.

The service's catalog entity carries the `backstage.io/techdocs-ref`
annotation. It names the repository RHDH builds the docs from. With the
`local` builder, RHDH runs MkDocs itself when the docs are needed.

- **Build trigger.** The build runs on demand: when a reader opens the
  entity's TechDocs tab, or when the sync endpoint is called:
  `GET /api/techdocs/sync/{namespace}/{kind}/{name}` (a GET, not a POST).
- **Slow storage race.** A successful build can still end with
  "published files are taking longer to show up in storage". Re-run the
  sync once; a second run reports the cached site.
- **Site root 404.** A 404 for the entity's docs page, while section
  pages render, means `docs/index.md` is missing (see step 3 above).
- **Verify a build.** The built site is served at
  `/api/techdocs/static/docs/{namespace}/{kind}/{name}/index.html`.
  A 200 there means the site root is intact.
- **Where the manual appears.** Catalog → the service's entity → TechDocs
  tab. This is the page a reviewer sees after merging.

## Content rules

- Write for engineers who maintain the service.
- State facts that the source code shows. Do not invent behavior.
- Mark unclear items with a `TODO` and the open question.
- Do not put credentials, tokens, or secret values into documentation or
  pull requests.
