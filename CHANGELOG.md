# Changelog

## [0.2.2](https://github.com/unfunco/powerslog/compare/v0.2.1...v0.2.2) (2027-01-01)


### ⚙️ Continuous integration

* Label PRs on pull_request instead of pull_request_target ([#26](https://github.com/unfunco/powerslog/issues/26)) ([12025fe](https://github.com/unfunco/powerslog/commit/12025fecf537b5ee84a1a8376e7e6b8a7e9d5d44))
* Standardise Dependabot configuration ([#28](https://github.com/unfunco/powerslog/issues/28)) ([11e5baa](https://github.com/unfunco/powerslog/commit/11e5baa0b56e213501af1dbb6dcc5b9ebf346f85))


### 🧹 Miscellaneous

* Standardise changelog emoji sections ([#24](https://github.com/unfunco/powerslog/issues/24)) ([1456f06](https://github.com/unfunco/powerslog/commit/1456f068adc0e84186ea489e1651ae79a5ccdfb8))
* Upgrade unfunco/meta workflows to v0.4.2 ([#27](https://github.com/unfunco/powerslog/issues/27)) ([7649bd1](https://github.com/unfunco/powerslog/commit/7649bd18ef2929111c69cd2d942c9d172c4c23d5))

## [0.2.1](https://github.com/unfunco/powerslog/compare/v0.2.0...v0.2.1) (2026-11-10)


### Bug fixes

* Correct cold start, attribute renaming and level names ([#23](https://github.com/unfunco/powerslog/issues/23)) ([1b1fb10](https://github.com/unfunco/powerslog/commit/1b1fb10c8aa035e9237605d6c2343bd90fe239ef))


### Miscellaneous

* Adopt Meta v0.4.1 workflows ([#22](https://github.com/unfunco/powerslog/issues/22)) ([fe76e08](https://github.com/unfunco/powerslog/commit/fe76e08d4c02d2432f8bee6f49800466007d2cc1))
* Lock GitHub Actions workflow dependencies ([#19](https://github.com/unfunco/powerslog/issues/19)) ([fa00db2](https://github.com/unfunco/powerslog/commit/fa00db2ace95d450d47548e9687a9bb7f8e2da26))

## [0.2.0](https://github.com/unfunco/powerslog/compare/v0.1.0...v0.2.0) (2026-10-06)


### New features

* Add debug log sampling ([#17](https://github.com/unfunco/powerslog/issues/17)) ([224791a](https://github.com/unfunco/powerslog/commit/224791a51a56b4499f121fd428c364bb06aa0dc8))
* Add the Lambda context fields to log records ([#15](https://github.com/unfunco/powerslog/issues/15)) ([c5e74e7](https://github.com/unfunco/powerslog/commit/c5e74e78bcd2f011ec9b6777984528cc40e82b08))
* Configure the handler with Options ([#13](https://github.com/unfunco/powerslog/issues/13)) ([dcfaeb2](https://github.com/unfunco/powerslog/commit/dcfaeb2f34b528bb72ff848a809983af2cc9ad4c))
* Read the log level from the environment ([#16](https://github.com/unfunco/powerslog/issues/16)) ([76d1ea5](https://github.com/unfunco/powerslog/commit/76d1ea5c4467e99a8aa9ad281e98c3236a7eaba2))
* Use the Powertools field names ([#14](https://github.com/unfunco/powerslog/issues/14)) ([53f6511](https://github.com/unfunco/powerslog/commit/53f6511c7a452b0610b5928f20bf2421e7ba45ff))


### Bug fixes

* Stop logging the full event in the example function ([#11](https://github.com/unfunco/powerslog/issues/11)) ([fb81ddf](https://github.com/unfunco/powerslog/commit/fb81ddfcd670817c998262b1e2ab42158a685c6e))


### Miscellaneous

* Add a lambda function to help with testing ([#4](https://github.com/unfunco/powerslog/issues/4)) ([b8c003a](https://github.com/unfunco/powerslog/commit/b8c003aae20a58f040c346e6e2c02ad55ef61438))
* Add handler conformance and unit tests ([#12](https://github.com/unfunco/powerslog/issues/12)) ([0467227](https://github.com/unfunco/powerslog/commit/0467227ea8f70950363fbcb865f8948bb27aadd6))
* Adopt Meta v0.2.0 workflows ([#8](https://github.com/unfunco/powerslog/issues/8)) ([4372119](https://github.com/unfunco/powerslog/commit/437211978b8ca312a60a1aaf145884772fc0f1ec))
* Adopt Meta v0.3.0 workflows ([#9](https://github.com/unfunco/powerslog/issues/9)) ([f652060](https://github.com/unfunco/powerslog/commit/f6520605f1f3030da468443d21df4ae3c8d7f11b))
* Adopt shared Go verification workflow ([#7](https://github.com/unfunco/powerslog/issues/7)) ([e3082a1](https://github.com/unfunco/powerslog/commit/e3082a133b0333f5af4fea3d70474809f81da457))
* Upgrade to Go 1.27 and aws-lambda-go v1.55.1 ([#10](https://github.com/unfunco/powerslog/issues/10)) ([1f08142](https://github.com/unfunco/powerslog/commit/1f08142e3ee72114b1fd7f3f0b0cddec5c4499bf))

## 0.1.0 (2024-04-28)


### New features

* Add the initial working implementation ([#1](https://github.com/unfunco/powerslog/issues/1)) ([2cfbd87](https://github.com/unfunco/powerslog/commit/2cfbd874b71fe6d04d8833e1307fec563d76435d))


### Miscellaneous

* Configure a release job in the CI workflow ([#2](https://github.com/unfunco/powerslog/issues/2)) ([5bf4352](https://github.com/unfunco/powerslog/commit/5bf435207e7c98949654c28405210c955f12a91f))
* Initialise the repository ([918912a](https://github.com/unfunco/powerslog/commit/918912a2a468da2bea4cb85cbdb1c74ebc55aacb))
