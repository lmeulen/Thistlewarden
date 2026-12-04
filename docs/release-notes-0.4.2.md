# Thistlewarden 0.4.2 release notes

## [0.4.2] - 2026-12-04

Patch release.

### Highlights

- Keep first-time endpoint setup focused on required connection details. Advanced headers, retry behavior, and rate limits are collapsed until needed and reopen automatically for saved non-default settings.
- Keep model profiles focused on core inference settings. Advanced request fields and optional cost pricing are collapsed until configured, and reopen automatically for saved non-default values.
- Keep new-run setup focused on name, golden set, model selection, preview, and start action. Optional Judge overrides and run-specific quality-gate replacements are collapsed until needed; reruns reopen them for review.
- Show inherited Judge resolution and golden-set quality gates in the new-run preview before a run starts.
- Open in-application manual links in a separate browser tab or window, leaving the application page available.
- Rewrite manual privacy guidance for daily user decisions: local data, credentials, provider calls, exports, backups, and safe support reporting.

### Compatibility

No database migration or configuration-schema change. Existing endpoint, model, golden-set, Judge, quality-gate, run, and historical snapshot semantics remain compatible. Existing saved non-default settings remain visible through automatically expanded advanced sections.

### Upgrade notes

Install or build version 0.4.2 and restart the single application process. No special upgrade action is required. Keep normal database backups and retain version 0.4.1 for rollback if needed.

### Supported boundary

Thistlewarden 0.4.2 supports one trusted user on one host. Keep application bound to loopback. It does not provide user authentication, tenant isolation, or supported LAN/internet deployment. Provider calls remain server-side. SQLite, temporary exports, and backups require a local filesystem.

[0.4.2]: https://github.com/lmeulen/Thistlewarden/releases/tag/v0.4.2
[0.4.1]: https://github.com/lmeulen/Thistlewarden/releases/tag/v0.4.1
