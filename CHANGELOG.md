# Changelog

## [1.0.1](https://github.com/meysam81/kratos-allowlist/compare/v1.0.0...v1.0.1) (2026-12-12)


### Bug Fixes

* **ci:** let lychee accept 2xx again ([#25](https://github.com/meysam81/kratos-allowlist/issues/25)) ([61a1e19](https://github.com/meysam81/kratos-allowlist/commit/61a1e190b10d67940770a26dc215eb3bfe8f9392))
* **deps-security:** update module github.com/go-chi/chi/v5 to v5.4.0 [security] ([#20](https://github.com/meysam81/kratos-allowlist/issues/20)) ([dae3d0a](https://github.com/meysam81/kratos-allowlist/commit/dae3d0a5d3646ef184d184c9bebf8b4a9f404812))
* **deps-security:** update module github.com/go-viper/mapstructure/v2 to v2.4.0 [security] ([#21](https://github.com/meysam81/kratos-allowlist/issues/21)) ([4c587cf](https://github.com/meysam81/kratos-allowlist/commit/4c587cf28f91486667a5af1a180b1d4c762f3f62))


### Build & Dependencies

* **deps:** update actions/cache action to v6 ([#16](https://github.com/meysam81/kratos-allowlist/issues/16)) ([a3769ee](https://github.com/meysam81/kratos-allowlist/commit/a3769ee71f3457a6fe8eaa194e061abd585d80a4))
* **deps:** update actions/checkout action to v7 ([#15](https://github.com/meysam81/kratos-allowlist/issues/15)) ([1e25136](https://github.com/meysam81/kratos-allowlist/commit/1e25136c8d031c5a3b351e6b8d1e4e1c3fb0dc8c))
* **deps:** update actions/setup-go action to v7 ([#17](https://github.com/meysam81/kratos-allowlist/issues/17)) ([9616f45](https://github.com/meysam81/kratos-allowlist/commit/9616f4592832b349b1776ee07f7a7df2eb7844d2))
* **deps:** update dependency golangci/golangci-lint to v2.15 ([#12](https://github.com/meysam81/kratos-allowlist/issues/12)) ([74e6b8d](https://github.com/meysam81/kratos-allowlist/commit/74e6b8d026e882cc5a1d92d895551b9e72bc07b2))
* **deps:** update go module directive ([5b48b18](https://github.com/meysam81/kratos-allowlist/commit/5b48b184919fa69d06367d44ee5a55ab6425cefe))
* **deps:** update golang docker tag to v1.25 ([#7](https://github.com/meysam81/kratos-allowlist/issues/7)) ([0b14d90](https://github.com/meysam81/kratos-allowlist/commit/0b14d905bb0d7a7750bc6ab0634f05ab08549b75))
* **deps:** update golangci/golangci-lint-action action to v9 ([#9](https://github.com/meysam81/kratos-allowlist/issues/9)) ([979f255](https://github.com/meysam81/kratos-allowlist/commit/979f2554c75b93570ae2c6071e325812c4b2d2b8))
* **deps:** update module github.com/goccy/go-json to v0.12.0 ([#13](https://github.com/meysam81/kratos-allowlist/issues/13)) ([acc3638](https://github.com/meysam81/kratos-allowlist/commit/acc36384a79bd342bc4ca371d7ff907f13ac3e3a))
* **release:** publish a brew cask and a nix package ([#28](https://github.com/meysam81/kratos-allowlist/issues/28)) ([ce323b0](https://github.com/meysam81/kratos-allowlist/commit/ce323b0d93b4f04ad2960b149c71784ee3d93639))


### CI

* pin actions to commit SHAs, renovate on the shared preset, release-please manifest config ([#18](https://github.com/meysam81/kratos-allowlist/issues/18)) ([80c310e](https://github.com/meysam81/kratos-allowlist/commit/80c310e03cb28650ab5aee30d0c496ac8577cfac))


### Documentation

* rewrite the README from the code and add SECURITY.md ([#26](https://github.com/meysam81/kratos-allowlist/issues/26)) ([6df5cbd](https://github.com/meysam81/kratos-allowlist/commit/6df5cbdd242889096fb7a123e206b43245336172))

## 1.0.0 (2025-08-06)


### Features

* **docs:** add README ([0a30df3](https://github.com/meysam81/kratos-allowlist/commit/0a30df3c6a3b3463ce642df04a4a7f612e459e02))
* restrict email domains ([822d565](https://github.com/meysam81/kratos-allowlist/commit/822d56501940a46a2f7e01a82e1decd8a1be889e))


### Bug Fixes

* **build:** modify source copy ([9ea66d9](https://github.com/meysam81/kratos-allowlist/commit/9ea66d91f2dcce8b1b977154b56dbe96b07a76dc))
* **CI:** build for both platforms ([b608d31](https://github.com/meysam81/kratos-allowlist/commit/b608d31aca4d149e2bb1eb0caafae82641156197))
* **CI:** get rid of dockerhub ([1bca0af](https://github.com/meysam81/kratos-allowlist/commit/1bca0afaaf9b897174d5d6b75928c987b680b293))
* **docs:** run against localhost ([d190011](https://github.com/meysam81/kratos-allowlist/commit/d190011ded9d8fd6e98277318d38be69936a3759))
* expose health and metrics to internal ([d2dca3b](https://github.com/meysam81/kratos-allowlist/commit/d2dca3b05050705ff4ad3cfb2cabaecc0d72c4a8))
* perform email verification too ([60c2755](https://github.com/meysam81/kratos-allowlist/commit/60c275582f834bee0603ec2140dfa5727350cf29))
* rename the entrypoint for clarity ([dbcad0a](https://github.com/meysam81/kratos-allowlist/commit/dbcad0af398f7aa8fee42c239c32fefc8de45ec0))
* respond with modified metadata admin ([bfb2513](https://github.com/meysam81/kratos-allowlist/commit/bfb2513dc85abace48be6c027d7a4c624cafeec1))
* respond with request body ([ddd39fb](https://github.com/meysam81/kratos-allowlist/commit/ddd39fb0df49de9d43e091bf5d19172d7647ec42))
* set the json header in respond function ([7d1f6ac](https://github.com/meysam81/kratos-allowlist/commit/7d1f6ac43f66481f31f605d0daed647898a2c5ae))
* validate mx record as well ([abef6bf](https://github.com/meysam81/kratos-allowlist/commit/abef6bfb3783ae7314e8ad0486af12b98c32e584))
