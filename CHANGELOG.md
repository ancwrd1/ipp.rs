# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [9.0.0] - Unreleased

### Changed

- Updated `jiff` dependency to 1.x: the conversions and `IppAttrWithName` now target `jiff::ZonedDateTime` instead of `jiff::Zoned`

### Removed

- Removed `chrono` feature and dependency due to its deprecation

### Security

- Limited the nesting depth of collections to 32 when parsing; a crafted message could overflow the stack and abort the process

## [8.0.0] - 2026-10-25

### Added

- Added the missing delimiter tags to `DelimiterTag`, so responses carrying subscription, event notification, resource, document or system groups can be parsed
- Added the remaining RFC 8011 and IPP 2.x operations: `Set-Printer-Attributes`, `Set-Job-Attributes`, `Get-Printer-Supported-Values`, `Cancel-Jobs`, `Cancel-My-Jobs`, `Resubmit-Job`, `Close-Job` and `Identify-Printer`, each with an `IppOperation` implementation and a builder
- Added the `identify-actions` attribute name from PWG 5100.13
- Added `async-client-rustls-no-provider` and `client-rustls-no-provider` features, which enable rustls without selecting a cryptography provider so the caller can choose one
- Added `BoundedStrLiteral`, a static version of `BoundedString` that allows compile-time check of string size.
- Add constants in `IppAttributeName` that add compile time checks to the constants in `IppAttribute`

## [7.0.0] - 2026-08-12

### Added

- Added `IppAttributes::set_or_replace`
- Added `new_*` methods for constructing `IppValue` without knowing the underlying string representation ([#57](https://github.com/ancwrd1/ipp.rs/issues/57))
- Added `IppDateTime` struct and an optional `chrono` feature to convert it to/from chrono `DateTime<Tz>`
- Added an optional `jiff` feature to convert `IppDateTime` to/from jiff `Zoned`
- Added `IppAttrWithName` helper trait
- Added helper functions for creating enums and groups
- Added `Display` implementation for IppVersion
- Added special attribute group constants defined in 4.2.5 and 4.3.4 of RFC 8011
- Added `log` feature and made logging optional
- Added BoundedString::new_truncated() constructor

### Changed

- Refactored attribute storage to use an ordered list instead of a `HashMap`, preserving attribute order ([#54](https://github.com/ancwrd1/ipp.rs/issues/54))
- Switched to lossless UTF-8 conversion for IPP string values ([#56](https://github.com/ancwrd1/ipp.rs/issues/56))
- Changed `operation_or_status` and `request_id` fields to be signed integers as mandated by RFC 8010 (#55)

### Removed

- Removed non-RFC attribute names and added missing names for compliance with RFC 8011

### Security

- Fixed a panic in the parser when invalid value length is encountered

## [6.0.1] - 2026-05-29

### Added

- Added `IppParser::get_or_parse_header` ([#51](https://github.com/ancwrd1/ipp.rs/issues/51))

### Removed

- Removed unused Sync trait bound from Reader and Parser structs ([#50](https://github.com/ancwrd1/ipp.rs/issues/50))

### Fixed

- Fixed BoundedString serialization ([#49](https://github.com/ancwrd1/ipp.rs/issues/49))

## [6.0.0] - 2026-03-28

### Added

- Allow both TLS backends via the client builder method.
- Added bounds checking for all IPP string values using a const generic string wrapper `BoundedString<MAX>`

### Changed

- Switched `IppAttribute` type to use `IppName` aka `BoundedString<255>`.
- Refactored IppOperation construction to return a result ensuring `Uri` values used don't exceed the maximum allowed byte length for IPP URI values.
- Switched `IppAttributeGroup` to use `IppName` in attribute methods to enforce string length contstraints.

## [5.4.0] - 2026-01-16

### Added

- Added missing media-col attribute constants

### Changed

- Updated reqwest dependency to version 0.13
- Make rustls a default backend

## [5.3.2] - 2025-09-19

### Changed

- Updated to Rust 2024 edition
- Declare IppVersion::vX_X() as const functions

## [5.3.1] - 2025-06-27

### Fixed

- Compilation fix when TLS features are disabled

## [5.3.0] - 2025-06-23

### Added

- Added document_format builder function
- Added TLS backend selection features to the util project

### Changed

- Upgraded ureq dependency to version 3

## [5.2.0] - 2024-12-04

### Added

- Added additional attribute constants

### Changed

- Updated 'thiserror' dependency to version 2

## [5.1.0] - 2024-11-10

### Added

- Added `rustls` backend support via two new feature flags: `client-rustls` and `async-client-rustls`

### Changed

- Only `async-client-tls` feature is enabled by default

## [5.0.5] - 2024-10-23

### Added

- Added IPP attributes required by Windows Print Protection mode

## [5.0.4] - 2024-08-24

### Added

- Added IppParser::parse_parts function to only read and parse IPP headers without payload
- Added missing `serde` feature to the manifest file
- Added IppRader::into_inner function

## [5.0.3] - 2024-02-01

### Added

- Added Eq and Hash derivation for IppValue
- Added into_xx methods for attribute models

### Fixed

- Fixed a bug with unsupported attributes not being sent

## [5.0.2] - 2023-12-16

### Added

- Re-added support for `ipp://` scheme in the IPP url

## [5.0.1] - 2023-10-14

### Added

- Added missing text-with-language and name-with-language value support

### Fixed

- Fixed #22: placing of attribute into incorrect group

## [5.0.0] - 2023-07-30

### Added

- Added support for custom CA certs in the IPP client builder
- Added more operations to ipputil utility: Purge-Jobs, Cancel-Job, Get-Jobs, Get-Job

### Changed

- Breaking change: IppValue::Collection now uses BTreeMap instead of Vec
- Async print example now uses async IPP payload

## [4.0.0] - 2023-01-20

### Added

- Added blocking client based on `ureq` crate, called `IppClient`
- Added basic auth support in the client builder

### Changed

- Breaking changes in several APIs
- Renamed asynchronous client to `AsyncIppClient`
- Refactored utility functions
- Moved `IppError` into separate module

## [3.0.2] - 2022-04-13

### Added

- Added `http_header` method to the client builder which allows to specify a custom HTTP header
- Added `tls` feature

## [3.0.1] - 2021-12-18

### Added

- Added IppRequestResponse::into_payload

### Fixed

- Fixed improper ordering of 'printer-uri' attribute

## [3.0.0] - 2021-04-19

### Added

- Added synchronous API (parser and payload) to be used with synchronous HTTP clients.
- Added `async` feature to enable or disable async operations (enabled by default).

### Changed

- Upgraded tokio dependency to 1.x.
- `reqwest` is now the only client  behind the `client` feature.
- Refactored and simplified internal project structure.

## [2.0.0] - 2020-10-07

### Added

- Added initial multiclient support, selected via `client-isahc` or `client-reqwest` feature. The default client is `isahc`.
- Added `util` module with several high-level utility functions.
- Added `From<T: IppOperation>` default implementation for `IppRequestResponse` struct.
- Introduced `IppReader` struct for IPP-specific read operations.

### Changed

- Use `http::Uri` instead of strings in the APIs. `IppValue::Uri` is still a string though because of parsing and format issues from some
  IPP implementations.
- Refactored `IppClientBuilder::new` into `IppClient::builder`.
- Refactored `IppVersion` enum into a struct.
- Moved examples into a separate subcrate.

### Removed

- Removed `uri` parameter from `IppOperation::into_ipp_request` method.

### Fixed

- Several internal fixes and cleanups
- Documentation fixes

[9.0.0]: https://github.com/ancwrd1/ipp.rs/compare/v8.0.0...HEAD
[8.0.0]: https://github.com/ancwrd1/ipp.rs/compare/v7.0.0...v8.0.0
[7.0.0]: https://github.com/ancwrd1/ipp.rs/compare/v6.0.1...v7.0.0
[6.0.1]: https://github.com/ancwrd1/ipp.rs/compare/v6.0.0...v6.0.1
[6.0.0]: https://github.com/ancwrd1/ipp.rs/compare/v5.4.0...v6.0.0
[5.4.0]: https://github.com/ancwrd1/ipp.rs/compare/v5.3.2...v5.4.0
[5.3.2]: https://github.com/ancwrd1/ipp.rs/compare/v5.3.1...v5.3.2
[5.3.1]: https://github.com/ancwrd1/ipp.rs/compare/v5.3.0...v5.3.1
[5.3.0]: https://github.com/ancwrd1/ipp.rs/compare/v5.2.0...v5.3.0
[5.2.0]: https://github.com/ancwrd1/ipp.rs/compare/v5.1.0...v5.2.0
[5.1.0]: https://github.com/ancwrd1/ipp.rs/compare/v5.0.5...v5.1.0
[5.0.5]: https://github.com/ancwrd1/ipp.rs/compare/v5.0.4...v5.0.5
[5.0.4]: https://github.com/ancwrd1/ipp.rs/compare/5.0.3...v5.0.4
[5.0.3]: https://github.com/ancwrd1/ipp.rs/compare/5.0.2...5.0.3
[5.0.2]: https://github.com/ancwrd1/ipp.rs/compare/5.0.1...5.0.2
[5.0.1]: https://github.com/ancwrd1/ipp.rs/compare/5.0.0...5.0.1
[5.0.0]: https://github.com/ancwrd1/ipp.rs/compare/4.0.0...5.0.0
[4.0.0]: https://github.com/ancwrd1/ipp.rs/compare/3.0.3...4.0.0
[3.0.2]: https://github.com/ancwrd1/ipp.rs/compare/3.0.1...3.0.2
[3.0.1]: https://github.com/ancwrd1/ipp.rs/compare/3.0.0...3.0.1
[3.0.0]: https://github.com/ancwrd1/ipp.rs/compare/2.0.0...3.0.0
[2.0.0]: https://github.com/ancwrd1/ipp.rs/compare/1.0.1...2.0.0
