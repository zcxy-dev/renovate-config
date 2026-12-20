# renovate-config

The shared Renovate preset. `README.md` is the one description of what the preset does and how a repository uses it; read it before changing `default.json`, and keep it matching in the same PR.

This repository is public: keep the names of private repositories, hosts and people out of its files, commits and pull requests.

Renovate does not update the validator version in `.github/workflows/validate.yml`; raise it by hand when needed.

## Release and rollback

Merging to `main` is the release: every extending repository picks up a `default.json` change on its next Renovate run, with no tag or deploy. Reverting the PR stops new updates under the bad rules; updates Renovate already merged in extending repositories need their own reverts there.

## Finish line

Run the pinned strict validator from `.github/workflows/validate.yml` on both configuration files. For workflow or tool changes, also run `actionlint` with ShellCheck on PATH and `zizmor --offline --min-severity low .github/`.

Require a green `validate` check. Workflow changes await the owner's merge. For a `default.json` change, check immediately for any open "Action Required: Fix Renovate Configuration" issues across extending repositories (`gh search issues --owner zcxy-dev --state open "Fix Renovate Configuration"`) instead of waiting for the next scheduled Renovate run.
