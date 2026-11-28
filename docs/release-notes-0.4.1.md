# Thistlewarden 0.4.1 release notes

## [0.4.1] - 2026-11-28

Patch release.

### Highlights

- Document generic OAuth 2.0 client-credentials setup, secret editing, troubleshooting, and configuration import/export behavior more completely.
- Clarify that configuration exports omit OAuth client secrets and access tokens; imported OAuth endpoints need client secrets entered locally before use.
- Correct endpoint-form documentation to state that HTTP is allowed only for localhost and loopback addresses.
- Correct release maturity labels after version 0.4.0 became stable.

### Compatibility

No database migration or runtime configuration-schema change. OAuth support remains limited to client-credentials grants with form-encoded client ID and client secret. Existing endpoints and configuration bundles remain compatible.

### Upgrade notes

Install or build version 0.4.1 and restart the single application process. No special upgrade action is required. Keep normal database backups and retain version 0.4.0 for rollback if needed.

### Supported boundary

Thistlewarden 0.4.1 supports one trusted user on one host. Keep application bound to loopback. It does not provide user authentication, tenant isolation, or supported LAN/internet deployment. Provider calls remain server-side. SQLite, temporary exports, and backups require a local filesystem.

[0.4.1]: https://github.com/lmeulen/Thistlewarden/releases/tag/v0.4.1
[0.4.0]: https://github.com/lmeulen/Thistlewarden/releases/tag/v0.4.0
