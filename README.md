# renovate-config

The Renovate preset that zcxy-dev repositories extend with `"extends": ["github>zcxy-dev/renovate-config"]` in their `.github/renovate.json`. Every zcxy-dev repository extends it except one that keeps its own update tooling.

It is public so Renovate can read it from any repository, whatever that repository's visibility.

## What the preset does

Renovate updates every extending repository's dependencies; Dependabot only raises alerts.

- **Base.** `config:best-practices` pins GitHub Actions and reusable workflows to commit SHAs. It pins Docker images by digest except for images managed by `argocd`, `devcontainer`, `helmv3` or `pyenv`. It also pins development dependencies to exact versions, refreshes lock files weekly (Monday before 04:00) and opens a pull request when Renovate retires a config option. Commits use semantic messages with the scope `deps`. Pull requests get no labels.
- **Dependency Dashboard.** Each repository has a "Dependency Dashboard" issue listing pending, waiting and failed updates; ticking an update there opens it at once.
- **Schedule.** Routine updates open Mondays 00:00–03:59 Asia/Taipei. Allow two open update PRs per repository (`prConcurrentLimit: 2`) with no hourly cap. This limits repeat CI runs while leaving room for a second update if one needs review. Security updates can open at any time.
- **Up-to-date branches.** Renovate brings a branch up to date when the base advances (`rebaseWhen: behind-base-branch`). This lets required checks run against the new base before auto-merge. Existing PRs can be refreshed outside the creation window.
- **Seven days old.** A release is offered only once it is seven days old (`minimumReleaseAge`, npm included), so a compromised release is usually pulled before it reaches a repository. Exceptions: Docker images, whose tags carry the date of their last push rather than of their release (official images are rebuilt under the same tag every few days, so they would never come of age), Node and the Python interpreter (below), and lock-file maintenance and version pins, which have no release date to wait for. Lock-file maintenance of a `pnpm-lock.yaml` merges on its own: pnpm's `minimumReleaseAge` in each repository holds it to releases at least seven days old. Other lock files' maintenance waits for a person to merge it, unless the repository's own config says otherwise. mise gets no lock-file maintenance: without a `mise.lock` it has nothing to refresh, and its empty upgrade would share the pnpm refresh's pull request and keep it from merging on its own.
- **Grouped.** One pull request each for the npm, Python, mise, Docker and GitHub Actions minor and patch updates. Playwright's packages have their own group (a new version needs new screenshot baselines), matched by source repository. Next.js with its packages and OpenNext move together (OpenNext supports a narrow range of Next.js versions), matched by both source repository and npm package name (`next`, `@next/*`, `@opennextjs/*`) because `next` omits the full GitHub URL from its npm metadata. `oxfmt` also gets its own pull request (a new version can change formatting and fail the format check until the tree is reformatted, so it does not hold up the npm group). The Playwright group also takes the browser image a repository pins as `mcr.microsoft.com/playwright:vX.Y.Z-<codename>@sha256:…` in a shell script under a `scripts/` directory or in `mise.toml`. The image has no release date, so a seven-day wait would hold it forever; it skips the wait like every Docker image, and instead its version update opens only in a branch of at least two updates (`minimumGroupSize: 2`), so a package normally joins it. Each copy of the image counts, so a repository that names it in two files sets 3 in its own config. The image can still run ahead of a package that is inside its seven days; the repository's own check that the image tag equals the package version keeps such a pull request red until the package catches up. A major still opens apart from its group's minor and patch updates.
- **Majors wait for approval.** Every major update opens only once it is ticked on the Dependency Dashboard; so does a Python minor, which opens apart from the interpreter's patch updates and, like a major, waits for a person to merge it.
- **Node and Python.** Node moves in one pull request wherever it is named (the Docker image, `.node-version`, mise, `engines`), and so does the Python interpreter (`.python-version`, the python image, mise), so files that must match never land apart. Both skip the seven-day wait, since their Docker images never come of age and a group would never complete.
- **Merged on its own.** Minor, patch, pin and digest updates (`pinDigest` included), and lock-file maintenance of a `pnpm-lock.yaml`, merge through GitHub's auto-merge once the required checks pass, in every repository; an approved major waits for a person to merge it.
- **Security updates.** Renovate turns each Dependabot alert into a pull request at once, without the seven-day wait (Renovate's default for `vulnerabilityAlerts`). Dependabot security updates are off in every extending repository, so the two never open the same update.

## Using it in a repository

`.github/renovate.json` is `{"extends": ["github>zcxy-dev/renovate-config"]}`, plus only the repository's own additions, each with its reason: an update group its checks do not cover, which waits for review, or a manager the base does not set up right for it (requirements files compiled with hashes by `uv pip compile` need the `pip-compile` manager, with `pip_requirements` off for them).

To validate locally, use Node.js `^24.11.0` and replace `<version>` with the Renovate version pinned in [the validation workflow](.github/workflows/validate.yml).

```sh
npx --yes --package "renovate@<version>" -- renovate-config-validator --strict --no-global .github/renovate.json
```
