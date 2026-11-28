# Profile

## Verify

Run by `/milestone-implement` (per task) and `/hotfix` (gate-lite). The hard
gate is lint + build; scanning is recommended-but-optional:
- After Dockerfile or build-context changes, before a task is checked off:
  `hadolint Dockerfile` clean and `docker build` succeeds.
- Recommended-but-optional (not a hard gate): a vulnerability scan
  (`trivy image` / `grype`) with no new high/critical findings, and a
  `container-structure-test` run when a structure spec exists.
- `/hotfix` gate-lite: `hadolint` clean + `docker build` succeeds; run the scan
  / structure test only if the repo already wires one.

Toolchain checks `/milestone-review` runs *in addition to* the universal
cairn-file checks (`cairn_validate`, coverage completeness, `cairn_impact`):
- `docker build` succeeds from a clean context and `hadolint Dockerfile` reports
  no violations.
- The base image is pinned (a digest `@sha256:…` or explicit version tag, never
  a bare `latest`) so the build is reproducible.
- No secrets are baked into layers (no credentials/tokens in `ENV`/`COPY`);
  build-time secrets use BuildKit `--secret` mounts (which never persist in the
  image), never `--build-arg` (visible in `docker history`) or committed files.
- A `.dockerignore` is present and excludes build-context noise (`.git`, local
  caches) — stray context is drift.
- The declared changelog (`## changelog` slot) has an entry for this milestone's
  user-visible changes (no milestone numbers in user-facing text).

## Changelog

The repo's changelog file, read by `/hotfix`, the release-walk, and the
consistency-gate: **`CHANGELOG.md`**.

## Release

Followed by `/cairn-release` — a container-registry release (never self-pushes):
- Version decision (patch/minor/major) from the declared changelog; pre-1.0
  conventions per DESIGN.md.
- Changelog consolidation (the declared file): retitle the dev heading to the
  version; group entries; prune noise.
- Full local verification: `hadolint` clean and `docker build` succeeds; run the
  scan / structure test if wired.
- Resolve the base digest (`docker buildx imagetools inspect rocker/r2u:24.04`).
  A multi-arch image can't be `--load`ed locally, so the release build and push
  are a single buildx step (the handoff below).
- Handoff checklist (user runs): once per machine, `docker buildx create --use`
  (a container-driver builder — the default `docker` driver can't build
  multi-arch) and `docker login ghcr.io`. Then `docker buildx build --push
  --platform linux/amd64,linux/arm64 --build-arg BASE_DIGEST=<digest> -t
  ghcr.io/jmgirard/r2u-ssh:v<version> -t ghcr.io/jmgirard/r2u-ssh:latest .`;
  confirm both tags, record the base digest in the GitHub release notes, then tag
  the git commit `v<version>` and cut the GitHub release. cairn pushes nothing.
