# 🔐 Security Model

0xTsoa treats every submitted setup as untrusted input.

| Threat | Mitigation |
| --- | --- |
| Upstream repo changed after review | `ref` must be pinned to a commit or tag |
| Install script swapped | Mandatory SHA-256 checksum |
| Tracking pixels or malicious images | Screenshot host allowlist (`raw.githubusercontent.com`, `user-images.githubusercontent.com`, `github.com/user-attachments`, `i.imgur.com`) |
| XSS through an author’s README | Markdown is rendered with Marked and cleaned with sanitize-html |
| Hidden payloads | Scripts may not use obfuscated base64, unverified binaries or silent privilege escalation |
| Data harvesting | No database, no accounts, no telemetry |

> ⚠️ **Report security issues privately to the maintainers. Do not post them in a public issue.**