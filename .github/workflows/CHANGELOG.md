# Changelog

## [3.0.12](https://github.com/jabrown93/ci/compare/workflows-v3.0.11...workflows-v3.0.12) (2026-12-28)


### Bug Fixes

* **dev-deps:** update actions/create-github-app-token action to v3.5.0 ([983315a](https://github.com/jabrown93/ci/commit/983315a8aee56625187492e68f9436a4b35c9c1f))

## [3.0.11](https://github.com/jabrown93/ci/compare/workflows-v3.0.10...workflows-v3.0.11) (2026-12-07)


### Bug Fixes

* **dev-deps:** update actions/setup-node action to v7.2.0 ([8f4d156](https://github.com/jabrown93/ci/commit/8f4d1562d4b953bfd558e766b7b0043475049083))

## [3.0.10](https://github.com/jabrown93/ci/compare/workflows-v3.0.9...workflows-v3.0.10) (2026-11-25)


### Bug Fixes

* **dev-deps:** update actions/create-github-app-token action to v3.4.0 ([cbdce8d](https://github.com/jabrown93/ci/commit/cbdce8d0c9c1bce3a3a152100e074038a7f32ce5))

## [3.0.9](https://github.com/jabrown93/ci/compare/workflows-v3.0.8...workflows-v3.0.9) (2026-11-02)


### Bug Fixes

* **dev-deps:** update cycjimmy/semantic-release-action action to v8.1.4 ([9c13c66](https://github.com/jabrown93/ci/commit/9c13c66fc3929894b804622128b55048261749b4))

## [3.0.8](https://github.com/jabrown93/ci/compare/workflows-v3.0.7...workflows-v3.0.8) (2026-10-22)


### Bug Fixes

* **dev-deps:** update cycjimmy/semantic-release-action action to v8.1.3 ([#175](https://github.com/jabrown93/ci/issues/175)) ([ca99dd5](https://github.com/jabrown93/ci/commit/ca99dd5234d27db0bcc97d113b224039167eb267))

## [3.0.7](https://github.com/jabrown93/ci/compare/workflows-v3.0.6...workflows-v3.0.7) (2026-10-21)


### Bug Fixes

* **dev-deps:** update cycjimmy/semantic-release-action action to v8.1.2 ([#168](https://github.com/jabrown93/ci/issues/168)) ([8a9d9cb](https://github.com/jabrown93/ci/commit/8a9d9cbc7cbc7a04187c93fc9997af529754eb20))

## [3.0.6](https://github.com/jabrown93/ci/compare/workflows-v3.0.5...workflows-v3.0.6) (2026-10-19)


### Bug Fixes

* **dev-deps:** update cycjimmy/semantic-release-action action to v8.1.1 ([#163](https://github.com/jabrown93/ci/issues/163)) ([028a459](https://github.com/jabrown93/ci/commit/028a4597d41ab136c98dad34fa5dd91e4a3b2016))

## [3.0.5](https://github.com/jabrown93/ci/compare/workflows-v3.0.4...workflows-v3.0.5) (2026-10-17)


### Bug Fixes

* **dev-deps:** update actions/create-github-app-token action to v3.3.0 ([#158](https://github.com/jabrown93/ci/issues/158)) ([3bddd5c](https://github.com/jabrown93/ci/commit/3bddd5c0c48557f4bb7339235a9e7835f27e2a33))

## [3.0.4](https://github.com/jabrown93/ci/compare/workflows-v3.0.3...workflows-v3.0.4) (2026-10-15)


### Bug Fixes

* **dev-deps:** update cycjimmy/semantic-release-action action to v8 ([#156](https://github.com/jabrown93/ci/issues/156)) ([a207de7](https://github.com/jabrown93/ci/commit/a207de70340d61ec8d2320a7dad841bf01f50358))

## [3.0.3](https://github.com/jabrown93/ci/compare/workflows-v3.0.2...workflows-v3.0.3) (2026-10-14)


### Bug Fixes

* **dev-deps:** update cycjimmy/semantic-release-action action to v7.1.2 ([#153](https://github.com/jabrown93/ci/issues/153)) ([5bbc265](https://github.com/jabrown93/ci/commit/5bbc265d0ac26ffea5dfd969d098b3c87544dcf2))

## [3.0.2](https://github.com/jabrown93/ci/compare/workflows-v3.0.1...workflows-v3.0.2) (2026-10-13)


### Bug Fixes

* **dev-deps:** update actions/setup-node action to v7.1.0 ([#142](https://github.com/jabrown93/ci/issues/142)) ([89c48a7](https://github.com/jabrown93/ci/commit/89c48a7eae65b4014f71b297c36827cacb9af719))
* **dev-deps:** update cycjimmy/semantic-release-action action to v7 ([#140](https://github.com/jabrown93/ci/issues/140)) ([c90ffac](https://github.com/jabrown93/ci/commit/c90ffacec72cf549cfc072e0e8443cfecd65710a))

## [3.0.1](https://github.com/jabrown93/ci/compare/workflows-v3.0.0...workflows-v3.0.1) (2026-09-29)


### Bug Fixes

* **workflows:** limit sbom-release SBOMs to production dependencies ([#125](https://github.com/jabrown93/ci/issues/125)) ([ca19b27](https://github.com/jabrown93/ci/commit/ca19b27b39a2ee13a9b893c7e5629faeefbcfc44)), closes [#86](https://github.com/jabrown93/ci/issues/86)

## [3.0.0](https://github.com/jabrown93/ci/compare/workflows-v2.1.4...workflows-v3.0.0) (2026-09-26)


### ⚠ BREAKING CHANGES

* **docker-image:** docker-release.yml's workflow_call no longer accepts `image`, `dockerfile`, `context`, `platforms`, or `build-args` inputs, and no longer builds/pushes/signs anything itself. Every caller must add a job that runs `jabrown93/ci/actions/docker-image` (gated on `needs.release.outputs.published`, granting contents:read/packages:write/id-token:write) to its own workflow file. See the README's `docker-release.yml` and `docker-image` sections for the full caller-side job.

### Features

* **docker-image:** move image build/push/sign into a composite action for correct cosign identity ([#118](https://github.com/jabrown93/ci/issues/118)) ([e3d08f2](https://github.com/jabrown93/ci/commit/e3d08f29f0363729d9458a26cb746cf34d35d2fd))

## [2.1.4](https://github.com/jabrown93/ci/compare/workflows-v2.1.3...workflows-v2.1.4) (2026-09-21)


### Bug Fixes

* **deps:** update docker/setup-buildx-action action to v4.4.1 ([#112](https://github.com/jabrown93/ci/issues/112)) ([0969900](https://github.com/jabrown93/ci/commit/09699006a6954cadcb0965336fa23a58b3dd4a21))

## [2.1.3](https://github.com/jabrown93/ci/compare/workflows-v2.1.2...workflows-v2.1.3) (2026-09-19)


### Bug Fixes

* **deps:** update docker/build-push-action action to v7.4.0 ([#109](https://github.com/jabrown93/ci/issues/109)) ([16f615b](https://github.com/jabrown93/ci/commit/16f615b474c2f2ac129ff95632761d698df89c85))
* **deps:** update docker/setup-qemu-action action to v4.4.0 ([#110](https://github.com/jabrown93/ci/issues/110)) ([b21ae2c](https://github.com/jabrown93/ci/commit/b21ae2cb99cb14ad3b27f308a70ce23696a13706))

## [2.1.2](https://github.com/jabrown93/ci/compare/workflows-v2.1.1...workflows-v2.1.2) (2026-09-05)


### Bug Fixes

* **deps:** update docker/setup-qemu-action action to v4.3.0 ([#100](https://github.com/jabrown93/ci/issues/100)) ([6046fa9](https://github.com/jabrown93/ci/commit/6046fa9496f442a83c6e3d7d7409ff23db6ec530))

## [2.1.1](https://github.com/jabrown93/ci/compare/workflows-v2.1.0...workflows-v2.1.1) (2026-09-02)


### Bug Fixes

* **deps:** update anchore/sbom-action action to v0.24.2 ([#94](https://github.com/jabrown93/ci/issues/94)) ([9971027](https://github.com/jabrown93/ci/commit/9971027552b5814cdd683daaed925817572a3a70))

## [2.1.0](https://github.com/jabrown93/ci/compare/workflows-v2.0.0...workflows-v2.1.0) (2026-08-29)


### Features

* add a sbom-release reusable workflow for npm packages ([#83](https://github.com/jabrown93/ci/issues/83)) ([53321ff](https://github.com/jabrown93/ci/commit/53321ffe51499e2f54b58880adc3bb7d6911e8ac))
* attach a CycloneDX SBOM alongside the SPDX one ([#84](https://github.com/jabrown93/ci/issues/84)) ([e4b334a](https://github.com/jabrown93/ci/commit/e4b334a6518011b5c0c433bd9a5437c9a7a06990))

## [2.0.0](https://github.com/jabrown93/ci/compare/workflows-v1.1.1...workflows-v2.0.0) (2026-08-29)


### ⚠ BREAKING CHANGES

* dt-sbom-upload.yml is gone. Consumers publish SBOMs as release assets and attestations instead.

### Features

* remove the dt-sbom-upload reusable workflow ([21461f3](https://github.com/jabrown93/ci/commit/21461f36cbc300a52cd5c4b895aad4bf91f4f5ae))

## [1.1.1](https://github.com/jabrown93/ci/compare/workflows-v1.1.0...workflows-v1.1.1) (2026-08-23)


### Bug Fixes

* **deps:** update docker/setup-buildx-action action to v4.3.0 ([#69](https://github.com/jabrown93/ci/issues/69)) ([e960c96](https://github.com/jabrown93/ci/commit/e960c960ec5c392deef7da486567cc631d8723d5))

## [1.1.0](https://github.com/jabrown93/ci/compare/workflows-v1.0.0...workflows-v1.1.0) (2026-08-19)


### Features

* **workflows:** stage the release-commit script in both release workflows ([#67](https://github.com/jabrown93/ci/issues/67)) ([34a5bd6](https://github.com/jabrown93/ci/commit/34a5bd65c7c5b8f5e85ef5e05a57af3a110c253a))


### Bug Fixes

* **deps:** update actions/checkout action to v7.0.1 ([#22](https://github.com/jabrown93/ci/issues/22)) ([6ba010c](https://github.com/jabrown93/ci/commit/6ba010c76af550c139cd19727376dabe24281a99))
* **deps:** update dependency sigstore/cosign to v3.1.2 ([#45](https://github.com/jabrown93/ci/issues/45)) ([13208c9](https://github.com/jabrown93/ci/commit/13208c92c82104b01273ea2581f9acfa494f0258))
* **deps:** update dependency sigstore/cosign to v3.1.3 ([#56](https://github.com/jabrown93/ci/issues/56)) ([b22ff14](https://github.com/jabrown93/ci/commit/b22ff14a97e299f10aec46fba2ef174316bce1c2))
* **deps:** update docker/login-action action to v4.5.1 ([#35](https://github.com/jabrown93/ci/issues/35)) ([31bfa9c](https://github.com/jabrown93/ci/commit/31bfa9c5206c736af32406f2f7951ac9e9a82278))
* **deps:** update docker/login-action action to v4.5.2 ([#38](https://github.com/jabrown93/ci/issues/38)) ([6fa001c](https://github.com/jabrown93/ci/commit/6fa001cfea909faa2df1ab27708b5d1b344908d9))
* **deps:** update docker/login-action action to v4.6.0 ([#39](https://github.com/jabrown93/ci/issues/39)) ([0605e1c](https://github.com/jabrown93/ci/commit/0605e1cc159fbe543f102b4868c2a079b619aa03))
