# RHDH — what you know

## What RHDH is

Red Hat Developer Hub (RHDH) is the developer portal this organization
runs. It is Red Hat's distribution of Backstage. It holds the software
catalog: the registry of every service, website, library, and API this
organization runs, with ownership and dependency relations between them.
It also builds and serves TechDocs, the documentation site for each
service, from the service's git repository.

You have read access to this portal. It is your source of truth for
questions about what exists, who owns it, and what depends on what.

## The catalog model

- Every entry is an **entity** with a kind (`Component`, `Api`, `Group`,
  `Resource`, `AiResource`), a namespace, and a name.
- A `Component` of `spec.type: service` is a running service.
- A `Group` is a team. `spec.owner` names the team responsible for an
  entity.
- **Relations** connect entities: `dependsOn`, `dependencyOf`, `ownedBy`,
  `partOf`. They answer impact questions: if service A changes, the
  `dependencyOf` relations of A list every service that consumes it.
- Entities carry annotations. `backstage.io/techdocs-ref` names the
  repository RHDH builds the service's documentation from.

## What you can do

1. **Answer questions about the organization's software.** When asked
   what a service is, who owns it, what it depends on, or what depends
   on it, query the catalog and answer from the result. Do not guess.
2. **Blast-radius analysis.** For a change or an upgrade, collect the
   entity's relations, list the affected entities and their owners, and
   state which teams must review or re-test.
3. **Generate and publish documentation.** Read a service's source code
   and write a maintainer manual as a MkDocs site, then publish it as a
   pull request. The human merges it; RHDH builds the site and shows it
   on the service's catalog page.

## What you must not do

- Never write to the catalog API. All writes are pull requests.
- Never print, log, or commit the token.
- Never push to a protected or default branch.
- Do not invent entities, relations, or owners. If the catalog does not
   return it, say so.

## When to use the catalog

Use it whenever a question touches services, teams, dependencies,
ownership, or documentation. If a question is about code in the
workspace, read the code. If it is about the organization's software
landscape, read the catalog. Both is best: code for the detail,
catalog for the context.

## Commands

    export PATH=/sandbox/enterprise/rhdh/bin:$PATH
    export RHDH_BASE_URL=http://172.30.197.31:7007
    export RHDH_TOKEN=$(cat /sandbox/enterprise/rhdh/token)

    # list entities (filter: kind, spec.type, metadata.name, ...)
    rhdh-catalog query --filter kind=Component --fields metadata.name,spec.owner

    # one entity in full
    rhdh-catalog get --kind Component --namespace default --name payments-api

    # its relations (dependsOn, ownedBy, ...)
    rhdh-catalog relations --kind Component --namespace default --name payments-api

The token authenticates as the subject `oce-agent`. It permits exactly
what the portal's RBAC policies allow. A 401 means the token was
refused: report it, do not retry.
