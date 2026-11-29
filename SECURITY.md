# Security Policy

## Credential & Privacy Model

- **Zero Hardcoded Credentials:** T-Switch does not bundle any SIP accounts, passwords, or phone numbers in source code or prebuilt binaries. All configuration is stored locally on the user's device.
- **Authorized Remote Commands (`CommandAuthorization`):** Inbound `!ara`, `!sms`, terminal, and `$ <shell>` commands received over cloud SIP are strictly verified against both the paired Receiver SIP username and allowed SIP domain(s). Unauthorized senders are rejected with `403 Forbidden`.
- **Encrypted Transport:** Cloud mode uses **SIP over TLS (5061)**; Custom SIP Server mode supports **TLS + SDES SRTP (RFC 3711)**.

## Reporting a Vulnerability

If you discover a security issue (for example in `CommandAuthorization`, SIP message parsing, or root shell handling):

1. Please **do not** open a public issue with exploit details.
2. Open a private security advisory on GitHub (**Security → Advisories → Report a vulnerability**) or contact the maintainer (`@OmerCmkerten0`) directly.
