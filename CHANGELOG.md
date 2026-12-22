# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.26] - 2026-12-21

### Security

- Raised the `urllib3` floor in `requirements.txt` to 2.8.1
  (Dependabot #45).
- Added `CVE-2026-144963` (`docutils` 0.19, TeX injection in the LaTeX
  writer) to `.scoutignore`. The fix needs docutils 0.23.1, which
  `awscli` 1.46.3 caps at 0.19, and the CLI never uses the LaTeX writer.
  Recorded in `SECURITY.md`.

### Documentation

- `SECURITY.md` now records the ten `python` 3.14.10 advisory findings
  from the 2026-12-21 Grype scan, with the release that fixes each.

## [1.1.25] - 2026-12-15

### Security

- Raised `requirements.txt` floors to `cryptography` 51.0.1 and `idna`
  3.21 (Dependabot #41, #42).
- Raised the `idna` floor to 3.22 (Dependabot #43) and moved the
  supercronic builder stage from `golang:1.27.4-alpine` to
  `golang:1.27.5-alpine` (Dependabot #44).
- Added `.scoutignore` with the five Docker Scout HIGH findings already
  reviewed for Trivy or Grype (`setuptools` 70.3.0 in pip's vendored
  copy and four unfixed `sqlite-libs` CVEs), so the CI Scout gate
  applies the same decisions.

## [1.1.24] - 2026-12-06

### Security

- Rebuilt on the current `python:3.14-alpine3.23` packages, which
  update `busybox` to 1.37.0-r31 (CVE-2026-140044) and OpenSSL
  (`libssl3`/`libcrypto3`) to 3.5.10-r0 (CVE-2026-107494,
  CVE-2026-124709).

### Changed

- Regenerated `build`, `include/logging`, and `include/logging.md` from
  the 1121-citrus generator.

## [1.1.23] - 2026-11-27

### Fixed

- `healthcheck`: a new scheduler-mode container no longer reports
  `unhealthy` ("backup has not run recently") until its first scheduled
  rotation, which with `@daily` could take up to 24 hours after every
  deploy. Scheduler mode now writes a start file
  (`HEALTHCHECK_START_FILE`, default `/tmp/.rotate-aws-backups-started`),
  and the healthcheck measures age from the newer of that file and the
  success marker. A container whose rotations never succeed still turns
  `unhealthy` one 25-hour cycle after it starts.

### Changed

- Raise the minimum versions in `requirements.txt` for `cryptography`
  (`50.0.2`), `idna` (`3.20`), `setuptools` (`84.2.1`), `urllib3`
  (`2.8.0`), and `zipp` (`4.1.2`) to match the available Dependabot
  updates.
- Upgrade the `supercronic` builder image to `golang:1.27.4-alpine`,
  including the Go standard-library fixes present in 1.27.3.
- Upgrade both pipeline artifact downloads to `actions/download-artifact`
  v8.0.2, pinned to its full commit SHA. This action version requires
  Actions Runner 2.327.1 or later.

## [1.1.22] - 2026-10-30

### Security

- Add `.trivyignore` exceptions for three newly disclosed CVEs in pip's own
  vendored dependency copies (`pip/_vendor/*`, bundled inside pip 26.2.2's
  wheel): `CVE-2026-114613` (`msgpack` 1.1.2, DoS via memory leak during map
  deserialization) and `CVE-2026-97687`/`CVE-2026-97689` (`urllib3` 2.7.0,
  HTTPS proxy TLS configuration override and unbounded memory allocation in
  the chunk parser). Confirmed via `docker run --entrypoint sh` against the
  built image that both vendored copies are isolated from this project's own
  `urllib3>=2.7.0` floor in `requirements.txt`, which installs cleanly to
  2.8.0 as a separate top-level package. Confirmed against pypa/pip's
  `main`-branch `vendor.txt` that `urllib3` is still pinned at `2.7.0`
  upstream (no fix available yet even on `main`), while `msgpack` has moved
  to `1.2.3` there but no pip release has shipped it. Neither is
  independently upgradable from this Dockerfile.
- Upgrade the `supercronic` builder image from `golang:1.27.0-alpine` to
  `golang:1.27.3-alpine`, resolving all Grype-reported Go `stdlib`
  Critical/High/Medium findings in the embedded `supercronic` binary
  (`CVE-2026-78663`, `CVE-2026-78659`, `CVE-2026-78669`, `CVE-2026-97031`,
  `CVE-2026-94440`, `CVE-2026-97032`, `CVE-2026-78667`, `CVE-2026-56866`,
  `CVE-2026-78660`, `CVE-2026-94439`, `CVE-2026-94448`, `CVE-2026-97030`,
  `CVE-2026-94447`, `CVE-2026-94444`, `CVE-2026-111943`, and their `GO-2026-*`
  advisory equivalents).
- Pin `ENV GOTOOLCHAIN=local` in the `supercronic-builder` stage so a future
  builder-image bump cannot be silently defeated by Go auto-downloading a
  different toolchain version (the failure mode found and fixed in
  `aws-backup-base` on the same date).
- Reconfirm the `.trivyignore` exceptions for `msgpack 1.1.2`
  (`GHSA-6v7p-g79w-8964`) and `setuptools 70.3.0` (`CVE-2025-47273`): both
  remain vendored, unchanged, inside pip 26.2.2's bundled dependency copy.
- Document the remaining Grype Medium findings in `SECURITY.md` as
  confirmed unfixable upstream: `CVE-2025-15367`/`CVE-2026-12345` (Python,
  fix only in a 3.15 pre-release), `CVE-2016-2781`/`CVE-2026-56391`
  (`coreutils`), and `CVE-2025-60876` (`busybox`) — none have an Alpine
  secfix entry as of 2026-10-28.

### Fixed

- `build`: Docker Scout now runs only as a non-gating advisory stage
  (`--advise scout`/`--advise all`), matching the behavior it already had
  in practice. The previous Stage 4c claimed to gate the build on Scout
  findings, but the underlying `docker scout cves` call never passed
  `--exit-code`, so it always exited 0 regardless of severity. Enabling
  real gating (a fix already applied upstream in the shared build
  generator) would have failed this build on the same pip-vendored CVEs
  already reviewed and accepted above, with no local suppression
  mechanism for Scout equivalent to `.trivyignore`.

## [1.1.21] - 2026-09-03

### Security

- Bump `cryptography` floor in `requirements.txt` from `>=49.0.0` to
  `>=50.0.1`, resolving `CVE-2026-69247` (Dependabot #32).
- Bump `idna` floor in `requirements.txt` from `>=3.18` to `>=3.19`
  (Dependabot #30).
- Bump `setuptools` floor in `requirements.txt` from `>=82.0.1` to
  `>=84.0.0`, resolving `CVE-2026-59890` (Dependabot #28).
- Upgrade supercronic builder image from `golang:1.26.5-alpine` to
  `golang:1.27.0-alpine`, resolving `CVE-2026-32280`, `CVE-2026-32282`,
  `CVE-2026-33810`, `CVE-2026-33811`, `CVE-2026-33814`, `CVE-2026-39820`,
  `CVE-2026-39836`, and `CVE-2026-42499` (Dependabot #31).
- Bump `SUPERCRONIC_VERSION` from `v0.2.45` to `v0.2.49`, dropping the
  vulnerable `golang.org/x/sys@0.43.0` transitive dependency
  (`CVE-2026-39824`).
- Raise the system-Python `pip` floor from `>=26.0` to `>=26.2.0`,
  resolving `CVE-2026-13346`.
- Resolve `openssl` (`CVE-2026-63073`, `CVE-2026-75803`,
  `CVE-2026-63076`, `CVE-2026-63075`, `CVE-2026-63072`,
  `CVE-2026-54874`, `CVE-2026-18798`, `CVE-2026-14457`,
  `CVE-2026-14456`, `CVE-2026-63074`), `jq` (`CVE-2026-32316`), and
  `sqlite` (`CVE-2026-11822`, `CVE-2026-11824`) by rebuilding against
  Alpine 3.23's current package feed; removed the now-stale
  `.trivyignore` entries for these CVEs.
- Restore reviewed `.trivyignore` exceptions for `GHSA-6v7p-g79w-8964`
  (`msgpack`) and `CVE-2025-47273` (`setuptools`), both vendored inside
  pip's own bundled dependency copy and not independently upgradable
  from this Dockerfile.
- Refresh `SECURITY.md` scanner reconciliation, unfixable-findings
  table, and remediation history.

### Changed

- Repin `1121citrus/shared-github-workflows/.github/workflows/pipeline.yml`
  to a newer reviewed commit SHA (Dependabot #27).
- Repin `actions/checkout` from `4.3.1` to `7.0.1` across CI workflows
  (Dependabot #25); correct a stale `v4` version comment that had caused
  Dependabot to reopen the same bump.
- Resync `include/logging.md` from the generator's managed-include
  source to pick up a table-formatting fix, and regenerate `build` to
  always mount `.trivyignore`.

## [1.1.20] - 2026-07-14

### Changed

- Add repository-local `.github/workflows/pipeline.yml` so the reusable CI
  pipeline definition is tracked directly in this repo.

## [1.1.19] - 2026-07-12

### Changed

- Make `build` honor repository `.trivyignore` entries during the gating
  Trivy scan.
- Make `test/staging` default to repository `.trivyignore` for Trivy scan
  exceptions.
- Stabilize `test/07-source-coverage.bats` healthcheck negative-path
  assertions by checking non-zero exit status only.

### Security

- Add `.trivyignore` with reviewed temporary exceptions for
  `CVE-2026-32316` (`jq`) and `CVE-2026-11822`/`CVE-2026-11824`
  (`sqlite`) until patched Alpine packages are available.
- Upgrade supercronic builder image from `golang:1.26.4-alpine` to
  `golang:1.26.5-alpine` to resolve `CVE-2026-39822` in embedded Go
  stdlib.
- Refresh `SECURITY.md` scanner reconciliation and Trivy gate notes.

## [1.1.18] - 2026-07-12

### Changed

- Regenerate `test/run-all` under generator control and update CI caller
  workflow wiring to `shared-github-workflows/.github/workflows/pipeline.yml@v1`.
- Canonicalize shared shell helpers under `include/common-functions` and
  keep `src/include/common-functions` as a compatibility shim.
- Update container packaging to copy `include/common-functions` into
  `/usr/local/include/common-functions`.

### Security

- Bump `cryptography` floor in `requirements.txt` from `>=48.0.1` to
  `>=49.0.0`.
- Bump `actions/checkout` in gitleaks CI workflow from `v6.0.3` to
  `v7.0.0`.

### Fixed

- Grant `permissions.contents: write` in `.github/workflows/ci.yml` so
  reusable shared pipeline validation does not fail with GitHub Actions
  `startup_failure`.

## [1.1.17] - 2026-06-10

### Security

- Raise `cryptography` minimum to `>=48.0.1` (Dependabot PR #19)
- Rebuild image to pick up `openssl 3.5.7-r0` from Alpine 3.23, resolving
  CVE-2026-34182 (CRITICAL) and seven HIGH openssl CVEs reported by Docker Scout

## [1.1.16] - 2026-06-09

### Changed

- Bump base image to `python:3.14-alpine3.23` and replace `gojq` with native
  Alpine `jq`
- Correct `PYTHON_VERSION` export to `3.14` in the runtime image
- Add retry handling for transient S3 upload propagation in staging E2E fixture
  setup
- Refresh security documentation with current scanner reconciliation and
  unfixable findings
- Regenerate the build script to align with current staging and scanner flow

## [1.1.15] - 2026-05-23

### Changed

- Raise minimum constraints to `idna>=3.16` and `zipp>=4.1.0`
- Remove invalid `pip` labels from Dependabot configuration

## [1.1.14] - 2026-05-14

### Added

- Add advisory stages for metrics, security, and churn (`5f`, `5g`, `5h`)

### Changed

- Bump runtime/tooling minimums: `cryptography>=48.0.0`, `idna>=3.15`,
  `urllib3>=2.7.0`, and Go `1.26.3`
- Regenerate `build` to remove the invalid `env ... run ./test/run-all`
  wrapper
- Refresh `doc/known-vulnerabilities.md` with open and remediated findings

### Fixed

- Write the healthcheck success marker after CLI-mode rotation completes
- Use `stat -c %Y` for mtime checks instead of BSD-only `stat -f %m`

## [1.1.13] - 2026-05-04

### Added

- Add `gitleaks` CI workflow for secret scanning
- Regenerate `build` and `test/staging` scripts with gitleaks advisement support and dive output filter

## [1.1.12] - 2026-05-01

### Changed

- Bump base image from `python:3.13-alpine3.23` to `python:3.14-alpine3.22`
- Fix SC2140 (unescaped quotes in echo) in `test/staging`

## [1.1.11] - 2026-04-27

### Fixed

- Add `pipes` compatibility shim for Python 3.13: the `executor` package
  (transitive dependency of `rotate-backups`) imports the `pipes` module
  which was removed in Python 3.13. Installs a one-line stub in
  site-packages that re-exports `shlex.quote` as `pipes.quote`
- Correct AWS CLI entrypoint path in staging `_aws()` helper

### Changed

- Bump pip minimum constraints: `cryptography>=47.0.0`, `idna>=3.13`,
  `setuptools>=82.0.1`, `zipp>=3.23.1`
- Switch Dependabot schedule from weekly to daily; update Docker ecosystem
  comment to reflect current `python:3.13-alpine3.23` base

### Added

- Staging test: add `--advise` and `--cache` options

## [1.1.10] - 2026-04-26

### Changed

- Security refresh for the runtime image:
  Dockerfile now uses `python:3.13-alpine3.23`, replaces Alpine `jq`
  with `gojq`, and installs AWS CLI via `pip` to clear High and Critical
  CVEs from the local build pipeline

## [1.1.9] - 2026-04-25

### Changed

- Maintenance release

## [1.1.7] - 2026-04-25

### Fixed

- Dockerfile: remove `/var/spool/cron/crontabs` Alpine symlink before
  `install -d` so the directory is owned by the service user, not root

### Added

- `test/staging`: credential-free `test_staging_cron_startup` test that
  starts the scheduler in service mode and verifies the crontab file is
  written — catches crontabs permission regressions that CLI-mode tests miss

## [1.1.4] - 2025-03-25

### Added

- Initial release

[Unreleased]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.26...HEAD
[1.1.26]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.25...v1.1.26
[1.1.25]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.24...v1.1.25
[1.1.24]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.23...v1.1.24
[1.1.23]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.22...v1.1.23
[1.1.22]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.21...v1.1.22
[1.1.19]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.18...v1.1.19
[1.1.18]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.17...v1.1.18
[1.1.17]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.16...v1.1.17
[1.1.16]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.15...v1.1.16
[1.1.15]: https://github.com/1121citrus/rotate-aws-backups/compare/d365a23...8bdce26
[1.1.14]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.13...v1.1.14
[1.1.13]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.12...v1.1.13
[1.1.12]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.11...v1.1.12
[1.1.11]: https://github.com/1121citrus/rotate-aws-backups/compare/v1.1.10...v1.1.11
[1.1.10]: https://github.com/1121citrus/rotate-aws-backups/releases/tag/v1.1.10
[1.1.9]: https://github.com/1121citrus/rotate-aws-backups/releases/tag/v1.1.9
[1.1.7]: https://github.com/1121citrus/rotate-aws-backups/releases/tag/v1.1.7
[1.1.4]: https://github.com/1121citrus/rotate-aws-backups/releases/tag/v1.1.4
