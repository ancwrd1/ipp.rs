# Changelog

## 9.0.0
- Updated `jiff` dependency to 1.x: the conversions and `IppAttrWithName` now target `jiff::ZonedDateTime` instead of `jiff::Zoned`
- Removed `chrono` feature and dependency due to its deprecation
- Security: limited the nesting depth of collections to 32 when parsing; a crafted message could overflow the stack and abort the process

## 8.0.0
- Added the missing delimiter tags to `DelimiterTag`, so responses carrying subscription, event notification, resource, document or system groups can be parsed
- Added the remaining RFC 8011 and IPP 2.x operations: `Set-Printer-Attributes`, `Set-Job-Attributes`, `Get-Printer-Supported-Values`, `Cancel-Jobs`, `Cancel-My-Jobs`, `Resubmit-Job`, `Close-Job` and `Identify-Printer`, each with an `IppOperation` implementation and a builder
- Added the `identify-actions` attribute name from PWG 5100.13
- Added `async-client-rustls-no-provider` and `client-rustls-no-provider` features, which enable rustls without selecting a cryptography provider so the caller can choose one
- Added `BoundedStrLiteral`, a static version of `BoundedString` that allows compile-time check of string size.
- Add constants in `IppAttributeName` that add compile time checks to the constants in `IppAttribute`

## 7.0.0
- Refactored attribute storage to use an ordered list instead of a `HashMap`, preserving attribute order ([#54](https://github.com/ancwrd1/ipp.rs/issues/54))
- Added `IppAttributes::set_or_replace`
- Switched to lossless UTF-8 conversion for IPP string values ([#56](https://github.com/ancwrd1/ipp.rs/issues/56))
- Added `new_*` methods for constructing `IppValue` without knowing the underlying string representation ([#57](https://github.com/ancwrd1/ipp.rs/issues/57))
- Added `IppDateTime` struct and an optional `chrono` feature to convert it to/from chrono `DateTime<Tz>`
- Added an optional `jiff` feature to convert `IppDateTime` to/from jiff `Zoned`
- Added `IppAttrWithName` helper trait
- Changed `operation_or_status` and `request_id` fields to be signed integers as mandated by RFC 8010 (#55)
- Added helper functions for creating enums and groups
- Security: fixed a panic in the parser when invalid value length is encountered
- Added `Display` implementation for IppVersion
- Added special attribute group constants defined in 4.2.5 and 4.3.4 of RFC 8011
- Removed non-RFC attribute names and added missing names for compliance with RFC 8011
- Added `log` feature and made logging optional
- Added BoundedString::new_truncated() constructor

## 6.0.1
- Fixed BoundedString serialization ([#49](https://github.com/ancwrd1/ipp.rs/issues/49))
- Removed unused Sync trait bound from Reader and Parser structs ([#50](https://github.com/ancwrd1/ipp.rs/issues/50))
- Added `IppParser::get_or_parse_header` ([#51](https://github.com/ancwrd1/ipp.rs/issues/51))

## 6.0.0
- Allow both TLS backends via the client builder method.
- Added bounds checking for all IPP string values using a const generic string wrapper `BoundedString<MAX>`
- Switched `IppAttribute` type to use `IppName` aka `BoundedString<255>`.
- Refactored IppOperation construction to return a result ensuring `Uri` values used don't exceed the maximum allowed byte length for IPP URI values.
- Switched `IppAttributeGroup` to use `IppName` in attribute methods to enforce string length contstraints.

## 5.4.0
- Added missing media-col attribute constants
- Updated reqwest dependency to version 0.13
- Make rustls a default backend

## 5.3.2
- Updated to Rust 2024 edition
- Declare IppVersion::vX_X() as const functions

## 5.3.1
- Compilation fix when TLS features are disabled

## 5.3.0
- Added document_format builder function
- Upgraded ureq dependency to version 3
- Added TLS backend selection features to the util project

## 5.2.0
- Added additional attribute constants
- Updated 'thiserror' dependency to version 2

## 5.1.0
- Added `rustls` backend support via two new feature flags: `client-rustls` and `async-client-rustls`
- Only `async-client-tls` feature is enabled by default

## 5.0.5
- Added IPP attributes required by Windows Print Protection mode

## 5.0.4
- Added IppParser::parse_parts function to only read and parse IPP headers without payload
- Added missing `serde` feature to the manifest file
- Added IppRader::into_inner function

## 5.0.3
- Added Eq and Hash derivation for IppValue
- Added into_xx methods for attribute models
- Fixed a bug with unsupported attributes not being sent

## 5.0.2
- Re-added support for `ipp://` scheme in the IPP url

## 5.0.1
- Fixed #22: placing of attribute into incorrect group
- Added missing text-with-language and name-with-language value support

## 5.0.0
- Breaking change: IppValue::Collection now uses BTreeMap instead of Vec
- Added support for custom CA certs in the IPP client builder
- Async print example now uses async IPP payload
- Added more operations to ipputil utility: Purge-Jobs, Cancel-Job, Get-Jobs, Get-Job

## 4.0.0
- Breaking changes in several APIs
- Added blocking client based on `ureq` crate, called `IppClient`
- Renamed asynchronous client to `AsyncIppClient`
- Added basic auth support in the client builder
- Refactored utility functions
- Moved `IppError` into separate module

## 3.0.2

- Added `http_header` method to the client builder which allows to specify a custom HTTP header
- Added `tls` feature

## 3.0.1

- Added IppRequestResponse::into_payload
- Fixed improper ordering of 'printer-uri' attribute

## 3.0.0

- Upgraded tokio dependency to 1.x.
- Added synchronous API (parser and payload) to be used with synchronous HTTP clients.
- Added `async` feature to enable or disable async operations (enabled by default).
- `reqwest` is now the only client  behind the `client` feature.
- Refactored and simplified internal project structure.

## 2.0.0

- Added initial multiclient support, selected via `client-isahc` or `client-reqwest` feature. The default client is `isahc`.
- Use `http::Uri` instead of strings in the APIs. `IppValue::Uri` is still a string though because of parsing and format issues from some
IPP implementations.
- Added `util` module with several high-level utility functions.
- Refactored `IppClientBuilder::new` into `IppClient::builder`.
- Removed `uri` parameter from `IppOperation::into_ipp_request` method.
- Added `From<T: IppOperation>` default implementation for `IppRequestResponse` struct.
- Refactored `IppVersion` enum into a struct.
- Introduced `IppReader` struct for IPP-specific read operations.
- Moved examples into a separate subcrate.
- Several internal fixes and cleanups
- Documentation fixes
