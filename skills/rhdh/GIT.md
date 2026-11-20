# Publishing to GitHub — how you push

You have a git identity. A credential is configured so that `git push` to any
`github.com` repository your token is authorized for works automatically — you
do not embed tokens in URLs and you do not need to log in each time.

Export the token first in the same shell:

    export GITHUB_TOKEN=$(cat /sandbox/enterprise/rhdh/gh-token)

Create pull requests with `curl`, not `gh`. The `gh` binary is not permitted
through the sandbox network fence; `curl` and `git` are. Both reach GitHub.

Never print the token. Never commit it. Never write it into a file you publish.

## The publish workflow

Always publish through a pull request. Never push to `main` or any protected
or default branch.

    cd <repo>
    git checkout -b docs/<short-topic>
    git add <files>
    git commit -m "<what changed>"
    git push -u origin docs/<short-topic>
    export GITHUB_TOKEN=$(cat /sandbox/enterprise/rhdh/gh-token)
    curl -sS -X POST \
      -H "Authorization: Bearer $GITHUB_TOKEN" \
      -H "Accept: application/vnd.github+json" \
      https://api.github.com/repos/<owner>/<repo>/pulls \
      -d '{"title":"<title>","head":"docs/<short-topic>","base":"main","body":"<why>"}'

The response includes `html_url`, the pull request link. A person reviews and
merges. Do not merge your own pull request.

## Watch the repository target

`gh` defaults to the parent of a fork. Before creating a pull request, confirm
the repository is the one you intend:

    git remote get-url origin

Set `<owner>/<repo>` in the curl URL above to your own fork, never the
upstream parent, so the pull request opens on your repository.

## Catalog ownership

When you write a `catalog-info.yaml`, set `spec.owner` to a real catalog
group, not a user. This catalog uses `group:default/platform-team`. Do not use
`user:guest`.

## After merge

RHDH builds TechDocs from the merged repository. If the service is not yet in
the catalog, register it — see RHDH.md for the catalog-register step — or rely
on RHDH's GitHub discovery if the instance has it configured.
