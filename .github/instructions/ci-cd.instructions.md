---
applyTo: ".github/workflows/**"
name: webrtc-core CI/CD
description: Use when analyzing or changing GitHub Actions workflows or semantic-release publish configuration.
---

# CI/CD Instructions — webrtc-core

Read the current files under `.github/workflows/` before analyzing or modifying CI configuration.

## Pipeline (GitHub Actions)

- **Pull requests:** `.github/workflows/pull-request-checks.yml` — checkout, Node (see workflow for version), `yarn install`, `yarn test:lint`, `yarn test:coverage` (Jest).
- **Main branch:** `.github/workflows/release.yaml` has two jobs.
  - `validate-and-build` runs `yarn test:lint`, `yarn test:coverage`, and `yarn build` with read-only permissions and no secrets, then uploads `dist` as the `dist` artifact.
  - `release` runs in the `npm-publish` environment, installs dependencies with `--ignore-scripts`, downloads the `dist` artifact without rebuilding, and runs `yarn release`.

The publish workflow reads Node from `.nvmrc`. Keep the pull request workflow aligned with `.nvmrc` when you change either.

## Release

- semantic-release runs on **`main`** after merge (publish workflow).
- Next version comes from **conventional commit** types on merged commits.
- Publishes `@webex/webrtc-core` to the npm public registry through npm Trusted Publishing (GitHub OIDC).
- The `release` job needs `id-token: write`, must run from `release.yaml` in the `npm-publish` environment, and must use a GitHub-hosted runner. npm binds the trusted publisher to that repository, workflow file, and environment, so renaming any of them breaks publishing.
- `publishConfig.registry` must stay `https://registry.npmjs.org/` with the trailing slash. `@semantic-release/npm` compares it exactly and skips OIDC otherwise.
- `repository.url` in `package.json` must match `webex/webrtc-core`, because npm verifies it against the OIDC token and generates provenance from it.
- semantic-release pushes the release commit and version tag before it publishes to npm. Re-running the `release` job only recovers failures that happen before the tag is pushed, such as a failed OIDC exchange. If the tag exists but npm does not have that version, a re-run finds no new commits and publishes nothing, so treat it as a release incident.
- Release may update generated files (`CHANGELOG.md`, `package.json`, lockfile) via semantic-release plugins.

## Failure triage

- **Lint or Jest failure in a PR** — fix code or tests; do not rerun hoping for green.
- **Infra failure** (runner, registry, transient network) — rerun after infra is healthy.
- **Release failure on main** — treat as an incident; do not publish locally without coordination.

## Safety

- Never expose or log CI secrets (`CI_TOKEN`, `GITHUB_TOKEN`).
- Never add an npm token to a workflow or `.npmrc`. Publishing must use the OIDC trust relationship.
- Only rerun for infrastructure failures, not code failures.
- Do not run `yarn release` / `semantic-release` locally unless intentionally publishing with team approval.
