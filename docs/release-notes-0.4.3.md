# Thistlewarden 0.4.3 release notes

## [0.4.3] - 2026-12-11

Patch release.

### Highlights

- Simplify Judge profile setup: standard installations use the built-in OpenAI-compatible implementation automatically, while trusted local Judge extensions retain implementation controls. Inference overrides and output-token limits now appear in a collapsed Advanced section.
- Make New Run selection practical for large local configurations. Golden sets use a filterable pulldown listing all active suites. Model profiles use a filterable multi-select pulldown with checkboxes and a visible selected-model list.
- Keep Run preview immediately before Start run, without changing run creation or preview calculations.

### Compatibility

No database migration or configuration-schema change. Existing Judge profiles, extension configurations, model profiles, golden sets, runs, imports, exports, and historical snapshots remain compatible. The server continues to validate active golden-set and model selections before creating a run.

### Upgrade notes

Install or build version 0.4.3 and restart the single application process. No special upgrade action is required. Keep normal database backups and retain version 0.4.2 for rollback if needed.

### Supported boundary

Thistlewarden 0.4.3 supports one trusted user on one host. Keep application bound to loopback. It does not provide user authentication, tenant isolation, or supported LAN/internet deployment. Provider calls remain server-side. SQLite, temporary exports, and backups require a local filesystem.

[0.4.3]: https://github.com/lmeulen/Thistlewarden/releases/tag/v0.4.3
[0.4.2]: https://github.com/lmeulen/Thistlewarden/releases/tag/v0.4.2
