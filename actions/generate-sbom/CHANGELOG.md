# Changelog

## [1.2.9](https://github.com/jabrown93/ci/compare/generate-sbom-v1.2.8...generate-sbom-v1.2.9) (2026-12-07)


### Bug Fixes

* **dev-deps:** update actions/setup-node action to v7.2.0 ([8f4d156](https://github.com/jabrown93/ci/commit/8f4d1562d4b953bfd558e766b7b0043475049083))

## [1.2.8](https://github.com/jabrown93/ci/compare/generate-sbom-v1.2.7...generate-sbom-v1.2.8) (2026-12-01)


### Bug Fixes

* **dev-deps:** update anchore/sbom-action action to v0.24.4 ([6a7cba4](https://github.com/jabrown93/ci/commit/6a7cba4b8c953a815990c245e2f935ccfbacfbad))

## [1.2.7](https://github.com/jabrown93/ci/compare/generate-sbom-v1.2.6...generate-sbom-v1.2.7) (2026-11-23)


### Bug Fixes

* **dev-deps:** update actions/setup-java action to v6.3.0 ([256165c](https://github.com/jabrown93/ci/commit/256165cfb5e8c4201b2f8b72e0ecab5e563055cd))

## [1.2.6](https://github.com/jabrown93/ci/compare/generate-sbom-v1.2.5...generate-sbom-v1.2.6) (2026-11-09)


### Bug Fixes

* **dev-deps:** update actions/setup-java action to v6.2.0 ([74909f6](https://github.com/jabrown93/ci/commit/74909f6910f6ee60c6fcaef34b026a433207ec0b))

## [1.2.5](https://github.com/jabrown93/ci/compare/generate-sbom-v1.2.4...generate-sbom-v1.2.5) (2026-10-19)


### Bug Fixes

* **dev-deps:** update actions/setup-java action to v6.1.0 ([#164](https://github.com/jabrown93/ci/issues/164)) ([92afed5](https://github.com/jabrown93/ci/commit/92afed552af321cde866da340361f02a96b7f90d))

## [1.2.4](https://github.com/jabrown93/ci/compare/generate-sbom-v1.2.3...generate-sbom-v1.2.4) (2026-10-13)


### Bug Fixes

* limit routine Actions artifacts to seven days ([#148](https://github.com/jabrown93/ci/issues/148)) ([c424523](https://github.com/jabrown93/ci/commit/c4245236227107596abd00bcba17ae9c85f4b918))

## [1.2.3](https://github.com/jabrown93/ci/compare/generate-sbom-v1.2.2...generate-sbom-v1.2.3) (2026-10-13)


### Bug Fixes

* **dev-deps:** update actions/setup-node action to v7.1.0 ([#142](https://github.com/jabrown93/ci/issues/142)) ([89c48a7](https://github.com/jabrown93/ci/commit/89c48a7eae65b4014f71b297c36827cacb9af719))

## [1.2.2](https://github.com/jabrown93/ci/compare/generate-sbom-v1.2.1...generate-sbom-v1.2.2) (2026-10-11)


### Bug Fixes

* **dev-deps:** update actions/upload-artifact action to v7.0.2 ([#138](https://github.com/jabrown93/ci/issues/138)) ([7a1ea7b](https://github.com/jabrown93/ci/commit/7a1ea7bb5b2cfe845e842374c3f1510c45940671))

## [1.2.1](https://github.com/jabrown93/ci/compare/generate-sbom-v1.2.0...generate-sbom-v1.2.1) (2026-10-08)


### Bug Fixes

* **dev-deps:** update anchore/sbom-action action to v0.24.3 ([#132](https://github.com/jabrown93/ci/issues/132)) ([5a7b0f7](https://github.com/jabrown93/ci/commit/5a7b0f77417ff43e12f660fbb69af5758be2360c))

## [1.2.0](https://github.com/jabrown93/ci/compare/generate-sbom-v1.1.2...generate-sbom-v1.2.0) (2026-09-29)


### Features

* **generate-sbom:** add omit-dev input for production-only npm SBOMs ([#123](https://github.com/jabrown93/ci/issues/123)) ([b86ebbf](https://github.com/jabrown93/ci/commit/b86ebbfc5438c538f193c400eb90b67cb56cd62a)), closes [#86](https://github.com/jabrown93/ci/issues/86)

## [1.1.2](https://github.com/jabrown93/ci/compare/generate-sbom-v1.1.1...generate-sbom-v1.1.2) (2026-09-13)


### Bug Fixes

* **deps:** update actions/setup-java action to v6.0.1 ([#102](https://github.com/jabrown93/ci/issues/102)) ([aebc7c1](https://github.com/jabrown93/ci/commit/aebc7c198982ad0a98cb1e85f4a0f4c7c3d3303e))

## [1.1.1](https://github.com/jabrown93/ci/compare/generate-sbom-v1.1.0...generate-sbom-v1.1.1) (2026-09-02)


### Bug Fixes

* **deps:** update anchore/sbom-action action to v0.24.2 ([#94](https://github.com/jabrown93/ci/issues/94)) ([9971027](https://github.com/jabrown93/ci/commit/9971027552b5814cdd683daaed925817572a3a70))

## [1.1.0](https://github.com/jabrown93/ci/compare/generate-sbom-v1.0.2...generate-sbom-v1.1.0) (2026-08-29)


### Features

* emit an SPDX SBOM alongside CycloneDX ([d73b8cb](https://github.com/jabrown93/ci/commit/d73b8cbe2ef482ed3263086ac0716a34c5b3add0))


### Bug Fixes

* keep both SBOMs at the artifact root and stop double-scanning in fossa ([d2e8321](https://github.com/jabrown93/ci/commit/d2e83214faccfdd2c8095496a75d77b0d1b2a91f))
* reset the SBOM staging dir and document the rebase-merge requirement ([e4a89ed](https://github.com/jabrown93/ci/commit/e4a89edf3be42d41ac3e262c0944307e7e61057e))

## [1.1.0](https://github.com/jabrown93/ci/compare/generate-sbom-v1.0.2...generate-sbom-v1.1.0) (2026-08-29)


### Features

* emit an SPDX SBOM alongside CycloneDX ([d73b8cb](https://github.com/jabrown93/ci/commit/d73b8cbe2ef482ed3263086ac0716a34c5b3add0))


### Bug Fixes

* keep both SBOMs at the artifact root and stop double-scanning in fossa ([d2e8321](https://github.com/jabrown93/ci/commit/d2e83214faccfdd2c8095496a75d77b0d1b2a91f))
* reset the SBOM staging dir and document the rebase-merge requirement ([e4a89ed](https://github.com/jabrown93/ci/commit/e4a89edf3be42d41ac3e262c0944307e7e61057e))

## [1.0.2](https://github.com/jabrown93/ci/compare/generate-sbom-v1.0.1...generate-sbom-v1.0.2) (2026-08-27)


### Bug Fixes

* **deps:** update actions/setup-java action to v6 ([#75](https://github.com/jabrown93/ci/issues/75)) ([0fbdc42](https://github.com/jabrown93/ci/commit/0fbdc42a4bb3f8ebb8c1ad30ce01ebe6966c726f))

## [1.0.1](https://github.com/jabrown93/ci/compare/generate-sbom-v1.0.0...generate-sbom-v1.0.1) (2026-08-03)


### Bug Fixes

* **deps:** update actions/setup-java action to v5.7.0 ([#47](https://github.com/jabrown93/ci/issues/47)) ([6910297](https://github.com/jabrown93/ci/commit/69102974935ddea87528ecfb20eff2c162fd5987))
