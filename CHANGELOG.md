## [1.5.2](https://github.com/happyproto/actions/compare/v1.5.1...v1.5.2) (2026-12-03)


### Bug Fixes

* **release-publish:** give channel records the lexicon's required name ([cadfb14](https://github.com/happyproto/actions/commit/cadfb1460ebc8260e88fd41c17b96b2621d8b311))

## [1.5.1](https://github.com/happyproto/actions/compare/v1.5.0...v1.5.1) (2026-11-22)


### Bug Fixes

* **release-publish:** read RecordNotFound as absent whatever its HTTP status ([a6ea1fb](https://github.com/happyproto/actions/commit/a6ea1fbc8886be48ffa0589b4266c198932451dd))

# [1.5.0](https://github.com/happyproto/actions/compare/v1.4.0...v1.5.0) (2026-11-19)


### Features

* **setup-hpy:** install hpy from npm, and on Alpine add libstdc++ ([456dc51](https://github.com/happyproto/actions/commit/456dc512e9538d9c52af3736ab21973fe0b2700b))

# [1.4.0](https://github.com/happyproto/actions/compare/v1.3.0...v1.4.0) (2026-11-12)


### Bug Fixes

* fail when a channel points at an unreadable version in release-publish ([2b24ba1](https://github.com/happyproto/actions/commit/2b24ba164f76e4119d5e0ee724fe55cdde523742))
* require the publisher DID in release-publish ([34d1a4d](https://github.com/happyproto/actions/commit/34d1a4d65a155c0937cd7485c02eb9c09d4f6f24))


### Features

* add release-publish to publish software.release records ([a109fd2](https://github.com/happyproto/actions/commit/a109fd2d5361b7dd3571613533f3c95a5fac0f54))
* publish a batch of releases from a JSON file in release-publish ([aff99d7](https://github.com/happyproto/actions/commit/aff99d7217ac8b5abe28aeae411fc4bd1e1d8273))

# [1.3.0](https://github.com/happyproto/actions/compare/v1.2.0...v1.3.0) (2026-10-29)


### Features

* let lexicon-publish include or exclude nsid prefixes ([9fada87](https://github.com/happyproto/actions/commit/9fada8792a0e1159b33468b9c58252aac75f2ea4))

# [1.2.0](https://github.com/happyproto/actions/compare/v1.1.0...v1.2.0) (2026-10-27)


### Features

* publish to the software.release registry with a track ([16722ef](https://github.com/happyproto/actions/commit/16722ef23b5cf92f4e9950123dab7bf8e3168513))

# [1.1.0](https://github.com/happyproto/actions/compare/v1.0.0...v1.1.0) (2026-10-19)


### Features

* lexicon-publish publishes lexicons once their DNS names the account ([200a7ef](https://github.com/happyproto/actions/commit/200a7ef92c834f0e43b72f58ec78b1bea3b9ca28))

# 1.0.0 (2026-10-13)


### Bug Fixes

* check the actions installed hpy before failing on the credential ([499325c](https://github.com/happyproto/actions/commit/499325c4cd914f3f42e51ff94a7f537a1e030c06))


### Features

* plugin-publish publishes a plugin release to the registry ([f895243](https://github.com/happyproto/actions/commit/f89524384f13d779f4ca73d51f31baec7aa07f20))
* release the actions with semantic-release ([6f37b72](https://github.com/happyproto/actions/commit/6f37b7225467cca22ba0a64a9c4b7dfb96275d80))
* resolve which hpy to install ([a015675](https://github.com/happyproto/actions/commit/a015675974782f2c0da2456ce7ccc30d9e3a64a5))
* setup-hpy installs hpy and checks a credential ([d98868b](https://github.com/happyproto/actions/commit/d98868b5795bc4ddc630835d9d56e9b2f5abad92))
