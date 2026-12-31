# Changelog

## [2.0.0](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/compare/v1.3.2...v2.0.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* **deps:** requires rafalmasiarek/dashboard-kit ^7.0 and PHP ^8.3.

### Bug Fixes

* rename includes to footer_includes in README.yml ([#22](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/issues/22)) ([54168a4](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/54168a45f63baed79f78353dffe9e7c81531a0f3))


### Miscellaneous Chores

* sync shared config ([#18](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/issues/18)) ([a02d131](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/a02d1319dc92ec4463b9c2a2fa9721de5db95a56))


### Build System

* **deps:** require dashboard-kit 7 and PHP 8.3 ([9966657](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/9966657d618c5eac0059f71b880ba5bd2de97693))

## [1.3.2](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/compare/v1.3.1...v1.3.2) (2026-11-01)


### Miscellaneous Chores

* **deps:** accept any dashboard-kit &gt;=5.0, not just the current major ([#19](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/issues/19)) ([8644c18](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/8644c18ed0247fbd9d84f1f94c22f5e2c072f42d))

## [1.3.1](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/compare/v1.3.0...v1.3.1) (2026-10-05)


### Bug Fixes

* **deps:** require dashboard-kit ^5.0 ([#16](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/issues/16)) ([858aeaa](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/858aeaa55056ed9780402f8b9882fffd4c85fa78))

## [1.3.0](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/compare/v1.2.0...v1.3.0) (2026-10-05)


### Features

* **clock:** use Model::getClock() instead of raw date()/time() ([#14](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/issues/14)) ([774b8ed](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/774b8ed8ea5bbe7815aa60206dc4c3d57bd0aa9c))

## [1.2.0](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/compare/v1.1.1...v1.2.0) (2026-10-05)


### Features

* **model:** migrate to dashboard-kit's Model CRUD (requires ^4.3) ([#12](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/issues/12)) ([6b82e4c](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/6b82e4cb808a52313c0c6616f351b339b4e56ccf))

## [1.1.1](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/compare/v1.1.0...v1.1.1) (2026-09-15)


### Bug Fixes

* include dashboard prefix in post-login redirect target ([47b1d49](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/47b1d49f8ca55846d16d45e5c8696b42ed6078cd))
* include dashboard prefix in post-login redirect target ([969f0a0](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/969f0a07f9c273dccef63785f2a605a3e6378f40))

## [1.1.0](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/compare/v1.0.2...v1.1.0) (2026-09-13)


### Features

* sync config-declared OAuth2 clients on every boot ([7875baa](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/7875baa36339ae0ea8789383ad2f2df7ee635725))
* sync config-declared OAuth2 clients on every boot ([051bf24](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/051bf24e5bdb53d7e757aa9203d7da6406ba1609))

## [1.0.2](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/compare/v1.0.1...v1.0.2) (2026-09-13)


### Bug Fixes

* **deps:** bump firebase/php-jwt to ^7.0 ([f242e57](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/f242e5778a382ff80a550df9f7a977746ea9cd60))
* **deps:** bump firebase/php-jwt to ^7.0 (CVE-2025-45769) ([2faef77](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/2faef7785d7af4f3a2817347f52f7266df4c4ae9))

## [1.0.1](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/compare/v1.0.0...v1.0.1) (2026-09-13)


### Miscellaneous Chores

* bootstrap release-please manifest ([841a68d](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/841a68dcbb7965872c5784cbbe30e8feeabdc8df))
* **deps:** update firebase/php-jwt requirement || ^7.0 ([#2](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/issues/2)) ([3e9b46f](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/3e9b46f9afb398c9c29ecab6bb20659754ded414))
* set Change License to BUSL-1.1 (perpetual, no MIT conversion) ([9c0b6a1](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/9c0b6a181bedcb059438c33c4afcab8f0f445867))
* set release-please manifest to 1.0.0 ([72b8e30](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/72b8e30ec814542968404f813eb22571f52b7bbf))
* sync shared config ([#1](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/issues/1)) ([4749142](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/4749142a4ada1fc1cd342278f6068efed634f0ec))
* sync shared config ([#3](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/issues/3)) ([ee97211](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/ee972113a3842752ebf8ae4b428ed23878e58f65))
* sync shared config ([#5](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/issues/5)) ([500338b](https://github.com/rafalmasiarek/php-dashboard-kit-addon-sso/commit/500338b0d8bfde6c716102d378c1efa806a03062))
