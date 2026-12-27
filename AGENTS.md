# renovate-config

Shared Renovate preset. Keep `README.md` matching `default.json` in the same PR.

This repository is public: keep names of private repositories, hosts and people out of files, commits and pull requests.

Renovate does not update the validator version in `.github/workflows/validate.yml`; bump it manually when needed.

## Release, checks and rollback

Merging to `main` releases `default.json` to extending repos on their next Renovate run (reverting stops future updates; already-merged PRs need reverts in those repos).

Run the pinned strict validator from `.github/workflows/validate.yml` on both configs. After merging a `default.json` change, immediately check for open issues: `gh search issues --owner zcxy-dev --state open "Fix Renovate Configuration"`.
