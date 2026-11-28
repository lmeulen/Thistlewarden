<a id="page-top"></a>

# Import, export, and backup

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

Choose artifact by goal:

| Goal | Use | Does not include |
|---|---|---|
| Move/edit one test suite | Golden-set JSON or CSV | Provider/model configuration, secrets, runs |
| Move application configuration | Configuration bundle | Secret values, run history |
| Archive/analyze one run | Run JSON, CSV, or HTML | Live application state |
| Recover installation | SQLite backup plus protected deployment secrets | — |

Every export may contain sensitive operational or evaluation data. Review destination and access before download.

### Importing golden sets

Import reusable test material from **Golden sets** by selecting **Import JSON/CSV**. Choose **JSON** or **CSV**, choose file, and select **Validate and preview** before committing.

JSON can carry golden-set metadata and test cases. CSV imports test cases and requires **Name for CSV** to create the destination golden set. Imported cases are validated using the same rules as manually created cases, including evaluator method and configuration validation.

After successful validation, select file again and choose **Complete import**. Import creates a new golden set with new internal identifiers; it does not update an existing set. Open created set to review metadata, case order, evaluator configuration, activation, judge override, and quality gates before using it in a run.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

### Previewing import changes

Golden-set preview validates file without writing data. It reports name, version, and number of test cases. Use it to catch malformed JSON or CSV, missing required values, invalid evaluator configurations, duplicate case IDs, and size-limit issues before import.

Preview is not a reservation or staged upload. It does not retain file content. Select the file again to complete import, and expect current validation and name-conflict checks to run again at commit time.

For full application configuration, **Configuration exchange** preview additionally reports mode, new-object count, records to archive, UUID conflicts/remaps, and endpoints missing secrets. Review all counts and warnings before committing.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

### Exporting golden sets

Open a saved golden set. In **Testcases**, select **JSON** or **CSV** to download it.

- **JSON** exports golden-set metadata and test cases. Choose it for a portable suite with name, version, description, tags, activation state, and evaluator definitions.
- **CSV** exports flat test-case data. Choose it for spreadsheet review or bulk editing. Provide a destination set name when importing CSV later.

Golden-set JSON exports use schema version `2.0`. Each test case stores its ordered turns in `user_prompts`, an array of strings. Keep the array order when editing: each entry is one user turn and only the response to its final entry is evaluated.

Golden-set CSV uses a `user_prompts` column containing a JSON array of strings, for example `["First request","Follow-up request"]`. Spreadsheet software can alter quoting or cell contents; preserve valid JSON in this column and validate the edited file before completing import. Do not flatten multi-turn cases into separate CSV rows because each row is a separate test case.

Legacy JSON files without a schema version and legacy CSV files with a single `prompt` column remain importable. Thistlewarden treats each legacy prompt as a one-turn `user_prompts` array. New exports always use schema version `2.0` and `user_prompts`.

Exports contain test material, including prompts, expected answers, evaluator configurations, and potentially sensitive content. Store them only in approved locations, restrict access, and review changes before importing edited files. A golden-set export is not a complete application backup: it does not include endpoints, model profiles, judges, run history, or secret values.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

### Exporting run results

Open run detail and select **Export**. Select one format, acknowledge sensitive-content warning, then select **Download**.

| Format | Use |
|---|---|
| Complete JSON | Machine-readable full run record and results. Best for archival or downstream processing. |
| Flat CSV results | Tabular per-result data for spreadsheet analysis. |
| Offline HTML report | Portable human-readable report for review without application access. |

Run exports may contain prompts, system prompts, expected answers, candidate model answers, evaluator output, performance measurements, and costs. Confirmation is required because files can expose sensitive evaluation data. Encrypt or access-control exported files according to policy; do not attach them to public tickets or commit them to source control.

Export before permanently deleting a run. An export is a point-in-time copy and does not update after future configuration changes.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

### Exporting and importing application configuration

Open **Backup and restore** to download or import a JSON configuration bundle. **Download complete backup** preserves the version `1.0` full-backup workflow. Selective backups use version `1.1`.

Configuration backup supports endpoints, model profiles, immutable Judge definitions/versions, Judge execution profiles, golden sets, golden-set test cases, and terminal runs. For a selective backup, include an entire category or expand it to choose individual records. Selecting a golden set includes all its test cases. Selecting one test case includes its parent golden set without including its siblings.

A selected run includes its immutable case, model, Judge, and quality-gate snapshots together with jobs, provider attempts, durable turn checkpoints, results, and quality-gate outcomes. Only completed, completed-with-errors, failed, or cancelled runs are selectable; active runs are excluded to avoid restoring executable work. Restored runs retain their historical IDs. Restore rejects a run whose ID already exists rather than merging or reinterpreting its evidence.

Required dependencies are included automatically: model profiles include their endpoints, Judge execution profiles include their models and endpoints, and golden sets include configured Judge profiles and Judge definitions referenced by their test cases. The version `1.1` manifest lists included and automatically included records, gives only a count of omitted records for each category, and contains SHA-256 integrity metadata. Omitted record identifiers and names are not written to the backup.

Backups exclude secret values. API keys and secret additional-header values are represented as missing rather than exported. Configuration backup is not a run-history export.

To import:

1. Select a JSON configuration file.
2. Choose **Merge**, **Replace selected categories**, or **Archive all current configuration, then import backup**.
3. Select **Preview** and inspect counts, conflicts/remaps, archives, and missing secrets.
4. For either archive mode, explicitly confirm archiving.
5. Select **Import preview** to commit.
6. Add required API keys, OAuth client secrets, and secret headers through endpoint management before provider calls.

Import commits atomically: valid configuration changes are applied together, or no partial bundle is written. Selective-backup manifests and integrity metadata are validated before preview or restore; altered or incomplete manifests are rejected. In replace mode, a selective backup archives records only in explicitly selected categories, not omitted categories or dependencies included automatically. Archive-all mode archives every active endpoint, model profile, Judge execution profile, and golden set before importing the backup, including categories omitted from a selective backup. Immutable Judge definitions and historical runs are retained; identity conflicts remain blocking errors. Imported endpoints with missing secrets cannot make provider calls until secrets are entered locally.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

### Conflict handling

Golden-set import creates a new set, so destination golden-set name must be unique. If name conflicts, rename source set or use another CSV destination name, validate again, and retry. Import validation also rejects duplicate case IDs within imported file without regard to letter case.

Configuration **Merge** adds imported objects. When incoming internal UUID already exists locally, Thistlewarden remaps incoming UUID and references to new UUIDs, shown in preview as conflicts/remaps. This avoids overwriting existing objects by identifier. Name or other database uniqueness conflicts can still prevent commit; resolve them in source or local configuration and retry.

Configuration **Replace** modes do not delete active existing endpoints, model profiles, Judge profiles, or golden sets. They archive applicable records by deactivating and renaming them, then import the bundle. This protects historical references while removing archived records from normal selection. Selective replace limits archiving to represented categories; archive-all applies to all four archivable categories. Both require explicit confirmation because they change active operational configuration.

Always preview current file against target environment immediately before committing. Treat cross-environment imports as change-controlled operations, especially where names, active state, provider URLs, or pricing differ.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

### Backing up application data

**Operator task:** use your organization-approved backup procedure. See also [configuration guide](../configuration.md) for data paths and retention settings.

Use exports for portable sharing, but use database backup for recoverable application state. Complete recovery needs both consistent SQLite backup and matching protected deployment secrets—especially `ENCRYPTION_KEY`. Keep them separately protected and access-controlled; database contains encrypted provider credentials plus plaintext prompts, answers, and results.

Recommended process:

1. Wait for active runs to finish, then stop application; or use supported SQLite backup command for consistent snapshot.
2. Back up local database/persistent volume to approved protected storage.
3. Back up `.env` or deployment secrets separately with stronger access controls.
4. Record application version, backup time, and source database path.
5. Test restoration to new path in isolated local environment.
6. Supply matching encryption key, start/migrate restored database, and verify records plus provider access.

Never overwrite live database during restore. Supported CLI restore rejects existing target path.

Do not rely on configuration export alone: it intentionally omits secret values and run history. Do not rely on run or golden-set exports alone: each contains only a subset of data. Define retention, encryption, access, and restore-testing practices that meet your organization's requirements.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)
