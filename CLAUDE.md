# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

An OpenClaw plugin (not an application) for Red Hat Developer Hub / Backstage. There is no build system, package manager, or test suite — the deliverables are two standalone bash scripts and the skill documentation that tells an agent how to use them. `plugin.json` is the plugin manifest and points at `skills/rhdh` as the skill entry.

Two capabilities are provided:

- **Catalog reads** — `scripts/rhdh-catalog` (read-only, Backstage catalog REST API)
- **TechDocs publishing** — `scripts/rhdh-publish` (pushes a docs branch and opens a pull request via the GitHub git data API; never touches a protected/default branch)

## Layout

- `scripts/rhdh-catalog`, `scripts/rhdh-publish` — the implementation. Plain bash using only `curl` and `jq`; no other runtime dependencies. Changes here must keep that true (these run inside a sandboxed agent with a restricted network fence — see `skills/rhdh/GIT.md`).
- `skills/rhdh/SKILL.md` — agent-facing workflow: catalog queries, blast-radius analysis, and the TechDocs authoring rules (required manual sections, MkDocs structure, `nav` paths relative to `docs/`, mandatory `docs/index.md`).
- `skills/rhdh/RHDH.md` — background the agent is given about the portal and catalog model, plus deployment-specific env/paths.
- `skills/rhdh/GIT.md` — sandbox execution rules for the publishing agent (workspace paths, no `rm -rf`, PRs via `curl` not `gh`).
- `verification/` — dated notes recording what has been manually verified against a real deployment.

When you change a script, update the corresponding skill documentation in the same change — the docs are the contract the consuming agent follows, and drift between them is the main way this plugin breaks.

## Checking changes

Syntax-check scripts after editing:

```sh
bash -n scripts/rhdh-catalog
bash -n scripts/rhdh-publish
```

Functional verification is manual against a real portal (`RHDH_BASE_URL` + `RHDH_TOKEN`) and a real docs repo (`GITHUB_TOKEN`); record what was verified in `verification/`.

## Script internals worth knowing

- `rhdh-catalog` resolves its token from `RHDH_TOKEN`, falling back to `~/.config/rhdh/token` or `~/.rhdh-token` (sandboxed agents get credentials as workspace files, not env). It deliberately fails fast with a "report, do not retry" message on HTTP 401/403 — keep that behavior.
- `rhdh-catalog relations` fetches the full entity and extracts `.relations`; current Backstage has no per-entity relations subpath.
- `rhdh-publish` works without a local git clone: it resolves the default branch, creates the ref (reusing it on 422), uploads blobs, builds a tree, commits, force-updates the ref, and opens the PR. File content travels base64-encoded in JSON; `mkdocs.yml` plus everything under `docs/` is the publishable set.
- `jq` is used to build every JSON payload (never string interpolation of user data into `-d` bodies) — preserve that pattern.

## Security invariants (apply to any change)

- Tokens are never printed, logged, or committed; catalog reads and git writes never share a credential.
- Catalog access stays read-only; all writes go through pull requests.
- No pushes to protected or default branches, no `rm -rf` or other destructive commands in the publish path.
