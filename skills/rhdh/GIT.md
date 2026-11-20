# Publishing to GitHub — how you push

You have a git identity. A credential is configured so that `git push` to any
`github.com` repository your token is authorized for works automatically — you
do not embed tokens in URLs and you do not need to log in each time.

Export the token first in the same shell:

    export GITHUB_TOKEN=$(cat /sandbox/enterprise/rhdh/gh-token)

Create pull requests with `curl`, not `gh`. The `gh` binary is not permitted
through the sandbox network fence; `curl` and `git` are. Both reach GitHub.

Never print the token. Never commit it. Never write it into a file you publish.

## Work inside your sandbox workspace, one step at a time

Two sandbox rules decide whether your commands run at all. Break either and the
runtime rejects the command before it executes
(`CreateProcess ... Rejected("rejected by user")`), with no human to approve it:

- **Stay in your writable workspace.** Clone and write only under
  `/sandbox/enterprise/work/<unique-dir>`. Do **not** use `/tmp` or `mktemp` —
  those are outside the workspace, and any write there is rejected. Pick a fresh
  directory name per run instead of deleting an old one.
- **Never use `rm -rf`, `trash`, or other destructive commands**, and do **not**
  chain the whole publish into one big script. The classifier rejects combined
  scripts that carry destructive patterns. Run each git step as its own command.

## The publish workflow

Always publish through a pull request. Never push to `main` or any protected
or default branch. Run each line as a separate command:

    mkdir -p /sandbox/enterprise/work/pub-$(date +%s)
    REPO=/sandbox/enterprise/work/pub-<stamp>/repo
    git clone --depth 1 https://github.com/<owner>/<repo> "$REPO"
    git -C "$REPO" checkout -b docs/<short-topic>
    # write your files under "$REPO"/...
    git -C "$REPO" add <files>
    git -C "$REPO" commit -m "<what changed>"
    git -C "$REPO" push -u origin docs/<short-topic>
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
