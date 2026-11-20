# openclaw-rhdh-plugin

An [OpenClaw](https://openclaw.io) plugin for **Red Hat Developer Hub (RHDH)**
and any [Backstage](https://backstage.io)-based portal. It gives an agent two
capabilities:

1. **Catalog reads** — query entities, read relations, and analyze blast
   radius through the standard Backstage REST API.
2. **TechDocs publishing** — generate a maintainer manual from service source
   code and publish it as a MkDocs site through a pull request.

The wire protocol is the standard Backstage catalog REST API, so the plugin
works against RHDH, backstage.io, or any Backstage distribution without
changes. RHDH is Red Hat's supported distribution of Backstage.

## What the agent can do

- `rhdh-catalog get|query|relations` — read entities, filter lists, and walk
  the relation graph (read-only).
- `rhdh-publish` — commit a generated `mkdocs.yml` + `docs/` tree to a branch
  and open a pull request. Never pushes to protected branches.

## Configuration

| Variable | Purpose |
| --- | --- |
| `RHDH_BASE_URL` | Portal base URL, e.g. `https://rhdh.example.com` |
| `RHDH_TOKEN` | Portal backend token, sent as Bearer. **Issue one token per agent identity** so portal RBAC policies scope each agent (see below). |
| `GITHUB_TOKEN` | Git provider token with read + pull-request write access to the docs repositories (publishing only) |

## Permissions

The portal token is subject to the portal's RBAC policies. Give each agent
its own service identity in RHDH and attach policies to it:

- A docs agent: narrow catalog read, one team's repos.
- A dependency-radar agent: broad catalog read.

Enforcement is two-layered: the token holder only reaches what RHDH RBAC
allows, and git-side permissions govern write scope. Catalog reads and write
authorization never share a credential.

## Security notes

- The token is never printed, logged, or committed by the tooling.
- Catalog commands are read-only; publishing is PR-gated.
- `rhdh-catalog` refuses to retry after HTTP 401/403 (report instead of
  hammering the token).

## Status

Pilot. Tested against the Backstage catalog REST contract
(`/api/catalog/entities*`). See `skills/rhdh/SKILL.md` for the agent-facing
workflow documentation.

## License

Apache-2.0
