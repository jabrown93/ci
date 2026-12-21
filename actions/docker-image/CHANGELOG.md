# Changelog

## [1.0.9](https://github.com/jabrown93/ci/compare/docker-image-v1.0.8...docker-image-v1.0.9) (2026-12-21)


### Bug Fixes

* **dev-deps:** update dependency sigstore/cosign to v3.1.7 ([f0c95f3](https://github.com/jabrown93/ci/commit/f0c95f329f17e3dbfd690a1dee49f01f246ea607))

## [1.0.8](https://github.com/jabrown93/ci/compare/docker-image-v1.0.7...docker-image-v1.0.8) (2026-11-30)


### Bug Fixes

* **dev-deps:** update sigstore/cosign-installer action to v4.1.4 ([ac1afbd](https://github.com/jabrown93/ci/commit/ac1afbd2673d68dbf863570bd17fcbc81831c70c))

## [1.0.7](https://github.com/jabrown93/ci/compare/docker-image-v1.0.6...docker-image-v1.0.7) (2026-11-30)


### Bug Fixes

* **dev-deps:** update anchore/sbom-action action to v0.24.4 ([6a7cba4](https://github.com/jabrown93/ci/commit/6a7cba4b8c953a815990c245e2f935ccfbacfbad))
* **dev-deps:** update dependency sigstore/cosign to v3.1.6 ([5ca6f2f](https://github.com/jabrown93/ci/commit/5ca6f2f7c672f09706ff3390ff7cd343c7dff675))

## [1.0.6](https://github.com/jabrown93/ci/compare/docker-image-v1.0.5...docker-image-v1.0.6) (2026-11-09)


### Bug Fixes

* **dev-deps:** update docker/login-action action to v4.8.0 ([311b22e](https://github.com/jabrown93/ci/commit/311b22e11b0cc629141ac8008efa7f0e249065ad))

## [1.0.5](https://github.com/jabrown93/ci/compare/docker-image-v1.0.4...docker-image-v1.0.5) (2026-11-09)


### Bug Fixes

* **dev-deps:** update sigstore/cosign-installer action to v4.1.3 ([3a5bd0d](https://github.com/jabrown93/ci/commit/3a5bd0d2b0d76dbb1fa896777b8e716ab75acfe5))

## [1.0.4](https://github.com/jabrown93/ci/compare/docker-image-v1.0.3...docker-image-v1.0.4) (2026-10-26)


### Bug Fixes

* **dev-deps:** update docker/login-action action to v4.7.0 ([96ab422](https://github.com/jabrown93/ci/commit/96ab422968b531aad9e63470dc6bb8b2faa3e7a3))

## [1.0.3](https://github.com/jabrown93/ci/compare/docker-image-v1.0.2...docker-image-v1.0.3) (2026-10-22)


### Bug Fixes

* **dev-deps:** update dependency sigstore/cosign to v3.1.4 ([#176](https://github.com/jabrown93/ci/issues/176)) ([36a1493](https://github.com/jabrown93/ci/commit/36a1493bb39e05cf063fd036c534d9aed8b725d2))

## [1.0.2](https://github.com/jabrown93/ci/compare/docker-image-v1.0.1...docker-image-v1.0.2) (2026-10-13)


### Bug Fixes

* limit routine Actions artifacts to seven days ([#148](https://github.com/jabrown93/ci/issues/148)) ([c424523](https://github.com/jabrown93/ci/commit/c4245236227107596abd00bcba17ae9c85f4b918))

## [1.0.1](https://github.com/jabrown93/ci/compare/docker-image-v1.0.0...docker-image-v1.0.1) (2026-10-08)


### Bug Fixes

* **dev-deps:** update anchore/sbom-action action to v0.24.3 ([#132](https://github.com/jabrown93/ci/issues/132)) ([5a7b0f7](https://github.com/jabrown93/ci/commit/5a7b0f77417ff43e12f660fbb69af5758be2360c))

## 1.0.0 (2026-09-26)


### ⚠ BREAKING CHANGES

* **docker-image:** docker-release.yml's workflow_call no longer accepts `image`, `dockerfile`, `context`, `platforms`, or `build-args` inputs, and no longer builds/pushes/signs anything itself. Every caller must add a job that runs `jabrown93/ci/actions/docker-image` (gated on `needs.release.outputs.published`, granting contents:read/packages:write/id-token:write) to its own workflow file. See the README's `docker-release.yml` and `docker-image` sections for the full caller-side job.

### Features

* **docker-image:** move image build/push/sign into a composite action for correct cosign identity ([#118](https://github.com/jabrown93/ci/issues/118)) ([e3d08f2](https://github.com/jabrown93/ci/commit/e3d08f29f0363729d9458a26cb746cf34d35d2fd))
