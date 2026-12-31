# Changelog

## [0.4.5](https://github.com/seuros/window_machines/compare/window_machines/v0.4.4...window_machines/v0.4.5) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([78c3d83](https://github.com/seuros/window_machines/commit/78c3d83750632b5e26a2f608abeebacd7bc55c27))

## [0.4.4](https://github.com/seuros/window_machines/compare/window_machines/v0.4.3...window_machines/v0.4.4) (2026-11-16)


### Bug Fixes

* fix wrapped classes at load so building a value runs no Ruby ([1a7cbe5](https://github.com/seuros/window_machines/commit/1a7cbe5d4341935857f7c32a16b8cde42b37f091))

## [0.4.3](https://github.com/seuros/window_machines/compare/window_machines/v0.4.2...window_machines/v0.4.3) (2026-11-16)


### Bug Fixes

* drop slice indexing from the window core ([7f03bb9](https://github.com/seuros/window_machines/commit/7f03bb90791d681a37d24d69f0d8a574dcb1a438))

## [0.4.2](https://github.com/seuros/window_machines/compare/window_machines/v0.4.1...window_machines/v0.4.2) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.4 ([e21f59f](https://github.com/seuros/window_machines/commit/e21f59f8f81d42b58a04b8e867644f2124c4e6d3))

## [0.4.1](https://github.com/seuros/window_machines/compare/window_machines/v0.4.0...window_machines/v0.4.1) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.3 with symbols! tables for refusals and advancing ([055ad4d](https://github.com/seuros/window_machines/commit/055ad4d22456e4ab3dd940ed92cf5dc57941612d))

## [0.4.0](https://github.com/seuros/window_machines/compare/window_machines/v0.3.0...window_machines/v0.4.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona-machines 0.2 (exact_fields, frozen-first, missing_docs)

### Features

* adopt matryona-machines 0.2 (exact_fields, frozen-first, missing_docs) ([9ac31a3](https://github.com/seuros/window_machines/commit/9ac31a39d0a1138ea78fadb8a5ff3e65d33dda19))

## [0.3.0](https://github.com/seuros/window_machines/compare/window_machines/v0.2.0...window_machines/v0.3.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* seal window values, check exact classes natively, re-check frozen before keeping

### Features

* seal window values, check exact classes natively, re-check frozen before keeping ([9a891df](https://github.com/seuros/window_machines/commit/9a891dfdb502048734b2a4db99823e800ff11e81))

## [0.2.0](https://github.com/seuros/window_machines/compare/window_machines/v0.1.4...window_machines/v0.2.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* converted to the fleet conventions. One exhaustive Refusal per crate, Result from every operation that can refuse, a refusal changes nothing, provable idempotent repeats are honoured, Ruby mirrors the core. No compatibility aliases. A late event inside a still-held session is Covered; Ruby refusals are symbols and no longer raise.

### Features

* answer refusals as Result&lt;_, Refusal&gt;, honour repeats, write sliding windows into a caller buffer ([520e126](https://github.com/seuros/window_machines/commit/520e126842a5065411eae7dafed05151da2919ff))

## [0.1.4](https://github.com/seuros/window_machines/compare/window_machines/v0.1.3...window_machines/v0.1.4) (2026-11-06)


### Bug Fixes

* crates.io keywords and categories for the core ([b8098d7](https://github.com/seuros/window_machines/commit/b8098d7d280dfd4e48ba7ade3a72b7f891853ec4))

## [0.1.3](https://github.com/seuros/window_machines/compare/window_machines/v0.1.2...window_machines/v0.1.3) (2026-11-06)


### Bug Fixes

* keep test sources out of the packaged gem and crate ([db7ff81](https://github.com/seuros/window_machines/commit/db7ff817e11a2448c17640631c2f8a6a254447a3))

## [0.1.2](https://github.com/seuros/window_machines/compare/window_machines/v0.1.1...window_machines/v0.1.2) (2026-11-06)


### Bug Fixes

* cross builds no longer compile for the host ([ca5ad94](https://github.com/seuros/window_machines/commit/ca5ad94ba196793f6366a9a5025903bd5bd22c51))

## [0.1.1](https://github.com/seuros/window_machines/compare/window_machines-v0.1.0...window_machines/v0.1.1) (2026-11-06)


### Features

* initial extraction ([3bd753e](https://github.com/seuros/window_machines/commit/3bd753ec5ae5890e4e54272e5df4523c9d685d4b))
