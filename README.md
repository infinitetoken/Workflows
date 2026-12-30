# Workflows

Shared, reusable GitHub Actions workflows for InfiniteToken repos. One canonical definition per stack/task, referenced by every consuming repo instead of copy-pasted.

## Available workflows

| File | Purpose |
| --- | --- |
| `npm-ci.yml` | Install (`npm ci`) + run a package's own `npm run ci` script (lint/test/typecheck/build, as defined per-repo) |
| `npm-publish.yml` | Install + `npm publish` via OIDC trusted publishing (no token required) |
| `eb-docker-deploy.yml` | Build a Docker image, push to ECR, and deploy it to AWS Elastic Beanstalk (create/update environment, wait until it runs the new version with green health, failing if Elastic Beanstalk refused it) |

## Usage

Copy [`examples/npm-ci.yml`](examples/npm-ci.yml) into a consuming repo's `.github/workflows/ci.yml`, [`examples/npm-publish.yml`](examples/npm-publish.yml) into `.github/workflows/publish.yml`, and [`examples/eb-docker-deploy.yml`](examples/eb-docker-deploy.yml) into `.github/workflows/deploy-aws.yml`. These files are the source of truth for what a caller should look like. Update the `@vX.Y.Z` tag in each to the latest release ([tags](https://github.com/infinitetoken/Workflows/tags)), rather than copying from whatever some other consuming repo happens to have. Example files are named by toolchain (`npm-ci.yml`, later `pip-ci.yml`, `swift-ci.yml`, ...), matching the reusable workflow each one calls, not by what kind of repo consumes them, since the caller shape doesn't actually vary by repo type, only by which files a given repo needs (e.g. server apps and Expo apps only need the `-ci` example, not `-publish`).

`npm-ci.yml` defaults to running `npm run verify` (the current standard script name). Repos still on the older `ci` name need to override it explicitly until renamed:

```yaml
    with:
      script: ci
```

`npm-ci.yml` runs on Node 26 by default (`node-version` input), the version used for development, so a failure on GitHub can be reproduced locally. A server should pass the version it runs in production instead. If a repo has its own `deploy.yml`, set the same version there.

`npm-ci.yml` also caps the job at 20 minutes by default (`timeout-minutes` input). A caller job that `uses:` a reusable workflow isn't allowed to set `timeout-minutes` itself, so the cap has to live here; without it, a hung step (e.g. a Jest worker that never reports back) runs until GitHub's 6-hour default cancels it. A repo whose normal run legitimately takes longer can raise it with `timeout-minutes: 30` under `with:`.

`npm-publish.yml` needs `permissions: contents: read` / `id-token: write` granted explicitly on the calling job (see the example): a called workflow can never receive more permissions than its caller grants, and `id-token: write` (required for OIDC trusted publishing) is never on by default.

`eb-docker-deploy.yml` only requires `app-name` and the `aws-role-to-assume` secret; everything else defaults to the common case (EB environment `<app-name>-prod`, the EB-managed S3 bucket, an `.platform` dir included in the bundle). Override `s3-bucket`/`s3-key-prefix` for a repo that deploys through a shared bucket instead of the EB-managed one, `include-platform-dir: false` for a repo with no `.platform` directory, and `pre-deploy-command` (plus the `database-url` secret) for a repo that runs migrations before deploying — see the example for all of them commented out. Its own build/test gate calls `npm-ci.yml` internally (via a local `uses: ./...` reference, so it always resolves to the exact commit this workflow itself is running at) rather than duplicating the install-and-verify steps, since a repo's separate `ci.yml` run can't gate a same-push `deploy-aws.yml` run — they're independent workflow files triggered by the same event, not steps in a chain.

Pin to `@v1` (the major-version alias, see Tagging scheme below), not `@main`: a bad edit to a `@main`-referenced workflow breaks every consuming repo's CI simultaneously on their next run.

## Tagging scheme

Every release creates two tags:

- An exact, immutable tag (`v1.2.3`): the real release, never moves.
- A major-version alias (`v1`): force-repointed at the exact tag on every release via `scripts/move-major-tag.sh`, which `npm run release` calls automatically after pushing.

This means consuming repos that pin `@v1` pick up every future patch/minor release automatically, matching semver's actual contract (patch = non-breaking, minor = additive) and the same convention `actions/checkout@v4` etc. use. `preversion` (`npm run lint`) is what makes that safe to do automatically: nothing gets tagged, let alone force-pushed as the new `v1`, without `actionlint` and `shellcheck` passing first. A breaking change goes out as `release:major` (`npm version major`), which creates `v2.0.0` and moves a *new* `v2` alias; `v1` stays frozen at its last release, so existing consumers are unaffected until they deliberately bump their `uses:` line to `@v2`.

## Prerequisites

Cutting a release runs `preversion` locally (`actionlint` + `shellcheck`) before anything is tagged or pushed. Install both first:

```bash
brew install actionlint   # pulls in shellcheck as a dependency
```

## Adding a new stack

GitHub does not support subdirectories under `.github/workflows/`: files must live flat in that folder. Name new files by the specific toolchain they invoke (`npm-ci.yml`, `pip-ci.yml`, `poetry-ci.yml`), not by language, wherever a language has more than one real package-manager choice. Where it doesn't (e.g. Swift), a language-level name (`swift-ci.yml`) is fine.
