## [2.0.1](https://github.com/wUFr/php-language-localizer/compare/v2.0.0...v2.0.1) (2026-12-10)


### Bug Fixes

* use compatible Node.js version for publishing ([1dd8769](https://github.com/wUFr/php-language-localizer/commit/1dd8769a1f8ef992448d855f52d209b3a3c63776))

# [2.0.0](https://github.com/wUFr/php-language-localizer/compare/v1.6.0...v2.0.0) (2026-09-28)


* feat!: safe defaults, CLDR plurals, fallbacks and locale formatting ([ba1a3b0](https://github.com/wUFr/php-language-localizer/commit/ba1a3b07b8ce3d49b53feeb216a23a1547a070d7))


### BREAKING CHANGES

* parameter values are HTML-escaped by default (wrap
trusted markup in `wUFr\Localizer\Raw` or list it in `_raw`); missing
translations return the escaped `file.key` identifier instead of red
HTML; PHP 8.1 is required; the public `$values` property was removed;
file and language names are validated; threshold plurals ignore key
order and use the lowest variant below the first threshold; the default
directory is `locales/` instead of `/locales/`. See UPGRADE.md.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01ShSPue7LLQUwL46wi2BKxo

# [1.6.0](https://github.com/wUFr/php-language-localizer/compare/v1.5.2...v1.6.0) (2025-06-02)


### Bug Fixes

* **tests:** remove redundant bootstrap tag from phpunit.xml ([b2ba3ad](https://github.com/wUFr/php-language-localizer/commit/b2ba3addb90ea069d4b5bfab2893759cf09a41b9))
* **translator:** change values property from readonly to mutable ([f1ef889](https://github.com/wUFr/php-language-localizer/commit/f1ef889927bcd4b575c160d60fc1d5e2a4195df6))


### Features

* **translator:** add gender-based and combined gender-counter translation support ([98bd8e3](https://github.com/wUFr/php-language-localizer/commit/98bd8e3a0e50d485da036577af7ae189c90692c8))
* **translator:** enhance gender-based translation support with Entity type and PHP 8.x features ([25f0eb3](https://github.com/wUFr/php-language-localizer/commit/25f0eb35d45e326657a259dbab4d226323c81a8b))

## [1.7.1](https://github.com/wUFr/php-language-localizer/compare/v1.7.0...v1.7.1) (2025-06-02)


### Code Quality

* **formatting:** improved code formatting with consistent spacing in match expressions ([commit-hash](https://github.com/wUFr/php-language-localizer/commit/commit-hash))
* **style:** standardized indentation using tabs throughout the codebase ([commit-hash](https://github.com/wUFr/php-language-localizer/commit/commit-hash))
* **readability:** removed unnecessary whitespace for better code consistency ([commit-hash](https://github.com/wUFr/php-language-localizer/commit/commit-hash))

## [1.7.0](https://github.com/wUFr/php-language-localizer/compare/v1.6.0...v1.7.0) (2025-06-01)


### Features

* **modernization:** implemented PHP 8.x features ([commit-hash](https://github.com/wUFr/php-language-localizer/commit/commit-hash))
* **enums:** added Gender enum for type-safe gender-based translations ([commit-hash](https://github.com/wUFr/php-language-localizer/commit/commit-hash))
* **entities:** added Entity gender option for objects, animals, and babies ([commit-hash](https://github.com/wUFr/php-language-localizer/commit/commit-hash))
* **refactor:** improved code structure with match expressions and readonly properties ([commit-hash](https://github.com/wUFr/php-language-localizer/commit/commit-hash))
* **organization:** consolidated gender test files for better maintainability ([commit-hash](https://github.com/wUFr/php-language-localizer/commit/commit-hash))

## [1.6.0](https://github.com/wUFr/php-language-localizer/compare/v1.5.2...v1.6.0) (2025-06-01)


### Features

* **translator:** added gender-based translation support ([commit-hash](https://github.com/wUFr/php-language-localizer/commit/commit-hash))
* **translator:** implemented combined gender and counter-based translations ([commit-hash](https://github.com/wUFr/php-language-localizer/commit/commit-hash))

## [1.5.2](https://github.com/wUFr/php-language-localizer/compare/v1.5.1...v1.5.2) (2024-12-16)


### Bug Fixes

* **readme:** incorrectly formated UL/LI list ([1440fa4](https://github.com/wUFr/php-language-localizer/commit/1440fa484b238dcdf5f9a1609373f5b74f50e5fa))

## [1.5.1](https://github.com/wUFr/php-language-localizer/compare/v1.5.0...v1.5.1) (2024-12-12)


### Bug Fixes

* **tests:** using tabs for indentation ([5c2eb90](https://github.com/wUFr/php-language-localizer/commit/5c2eb900026afbfe0461485afae8a06852e474f4))

# [1.5.0](https://github.com/wUFr/php-language-localizer/compare/v1.4.0...v1.5.0) (2024-12-11)


### Features

* **dependabot:** updated configuration ([ec643bc](https://github.com/wUFr/php-language-localizer/commit/ec643bc701246fcb562d2d7f60002fc2b92018f9))
* **npm:** packages fixed ([7bce3f0](https://github.com/wUFr/php-language-localizer/commit/7bce3f0dd3c021d2a30078a2a7ecf4b5851678a7))

# [1.4.0](https://github.com/wUFr/php-language-localizer/compare/v1.3.0...v1.4.0) (2024-12-11)


### Features

* **readme:** description updated ([00cf447](https://github.com/wUFr/php-language-localizer/commit/00cf447e34b4aa447e8ae490f26978a0f4625cfd))

# [1.3.0](https://github.com/wUFr/php-language-localizer/compare/v1.2.1...v1.3.0) (2024-12-11)


### Features

* **actions:** update packagist on release ([4750e19](https://github.com/wUFr/php-language-localizer/commit/4750e192b6cfd4f6bc95d807ec6d2e4a205b30c5))

## [1.2.1](https://github.com/wUFr/php-language-localizer/compare/v1.2.0...v1.2.1) (2024-12-11)


### Bug Fixes

* **readme:** package name fixed ([fbebd28](https://github.com/wUFr/php-language-localizer/commit/fbebd28739763635f20e193471662f057f234cd5))

# [1.2.0](https://github.com/wUFr/php-language-localizer/compare/v1.1.0...v1.2.0) (2024-12-11)


### Features

* Composer package renamed to match github repo ([9ba8cc6](https://github.com/wUFr/php-language-localizer/commit/9ba8cc635ad325273049f323a90127137eaebdc2))

# [1.1.0](https://github.com/wUFr/php-language-localizer/compare/v1.0.1...v1.1.0) (2024-12-11)


### Features

* **readme:** restructured ([0a3a54b](https://github.com/wUFr/php-language-localizer/commit/0a3a54b779fa6c38c249fe55ba6eeb413eac16ee))

## [1.0.1](https://github.com/wUFr/php-language-localizer/compare/v1.0.0...v1.0.1) (2024-12-11)


### Bug Fixes

* License year updated ([41ff58e](https://github.com/wUFr/php-language-localizer/commit/41ff58e16fb08863924bbf33e38eced60462b95f))

# 1.0.0 (2024-12-11)


### Features

* **code:** cleanup; BREAKING CHANGE: 2.0 release ([4aa9883](https://github.com/wUFr/php-language-localizer/commit/4aa98838645366a70a0c49aaff7491871e7b5770))
