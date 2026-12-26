# Security Policy

`ipp` parses IPP messages that may come from untrusted printers, servers and clients, and its HTTP client handles
credentials and TLS connections. Security reports are welcome.

## Supported versions

Only the latest release receives security fixes.

## Reporting a vulnerability

**Please do not open a public issue, discussion or pull request for a security vulnerability.**

Report it privately in one of these ways:

1. Preferred: [GitHub private vulnerability reporting](https://github.com/ancwrd1/ipp.rs/security/advisories/new).
2. Email: dmitry@pankratov.net, with `[ipp.rs security]` in the subject line.

Please include the affected version, the enabled features, steps to reproduce or the affected code, and the impact you
believe it has. A small IPP message that shows the problem helps, but remove passwords, user names, addresses and
document contents first.

## What to expect

The library is maintained by a single volunteer, so these are best effort:

* acknowledgement of the report within 7 days;
* an initial assessment within 14 days;
* a fix released as soon as practical, depending on severity and complexity.

Fixed vulnerabilities are disclosed through a GitHub security advisory and noted in the [changelog](CHANGELOG.md).
Reporters are credited unless they ask not to be. Please keep the details private until the fix is released or 90 days
have passed, whichever comes first; the deadline can be extended by agreement.

## Scope

The policy covers the `ipp` library and the `ipputil` command line utility.

Examples of issues that are in scope:

* panics, memory-safety bugs or excessive use of time or memory caused by a crafted IPP message;
* a server accepted without the certificate validation that the caller asked for;
* passwords or authorization headers in logs, error messages or `Debug` output;
* attribute names or values that let an attacker inject other attributes into a serialized message.

Out of scope:

* the consequences of turning certificate validation off with `ignore_tls_errors`;
* the lack of encryption when `ipp://` or `http://` addresses are used;
* the size and contents of the document payload, which is passed to the caller as a stream;
* vulnerabilities in printers and print servers, or in the IPP protocol itself;
* vulnerabilities in dependencies that do not affect this library.
