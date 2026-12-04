<a id="page-top"></a>

# Keep evaluation data safe

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

Thistlewarden keeps evaluation data on your computer, but it is not a private collaboration service or a substitute for your organization's security controls. Use it only from a browser on your trusted computer. Do not expose it to a LAN, the internet, a shared workstation, or untrusted users.

Before regular use, confirm:

- you opened the application through `localhost`, `127.0.0.1`, or `::1`;
- each model or Judge provider is approved to receive selected test material;
- provider credentials are dedicated and least-privilege;
- test material is synthetic, redacted, or approved for that provider; and
- you know where database files, backups, and exports are stored and who can read them.

## Keep credentials out of test material

Enter provider credentials only in endpoint secret fields. Thistlewarden does not show saved secret values again, and configuration exports omit them.

Never put credentials in URLs, model IDs, display names, descriptions, prompts, expected answers, tags, evaluator configuration, Judge instructions, notes, exports, screenshots, tickets, or source control. This includes API keys, OAuth client secrets, access tokens, passwords, and private keys.

For external providers, use HTTPS. Plain HTTP is allowed in the application only for loopback endpoints because it can expose credentials, prompts, and answers in transit.

If you suspect a credential was exposed, revoke or rotate it with its provider before continuing work.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

## Choose test data deliberately

Prompts, system prompts, expected answers, model answers, Judge instructions, evaluator configuration, and run notes can be sensitive. They are stored locally and can appear in result detail and exports. Target providers receive content needed for configured target calls. Judge providers can also receive candidate answers, expected answers, and evaluation context.

Use these practices:

- Prefer synthetic or redacted cases.
- Do not include passwords, access tokens, private keys, production secrets, or unapproved personal data.
- Send material only to providers approved under your organization's data-handling terms.
- Use deterministic evaluators when they meet requirement and avoid sending material to an additional Judge model.
- Review endpoint and Judge selection before starting a run, because calls may send data and incur cost.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

## Protect local files and exports

Your database, `.env` file, backups, browser profile, and exports need same care as evaluation data. Restrict access to your computer and storage locations. Store exports only in approved protected locations, share them only with approved recipients, and delete temporary downloads when no longer needed.

Golden-set exports include test material. Run exports can include prompts, expected answers, candidate answers, evaluation details, metrics, and costs. Configuration exports omit secret values, but can still include endpoint URLs, OAuth client IDs and scopes, model settings, and test material. Inspect and redact any export before sharing it.

Backups require same or stronger protection as live data. Follow [Import, export, and back up](import-export.md#import-export-and-backup) for routine backup and recovery work.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

## Get safe help

When asking for support, provide displayed error code, application request ID, approximate UTC time, and non-sensitive action attempted. Do not attach or paste credentials, cookies, secret headers, prompts, answers, provider responses, databases, backups, or unredacted exports.

For a suspected security vulnerability, do not open a public issue. Use repository **Security → Report a vulnerability** or another private channel described in the [security policy](../../SECURITY.md#reporting-a-vulnerability).

## Technical deployment details

Application security controls, supported deployment boundary, encryption-key recovery, logging guarantees, and residual risks are operator topics. Read [security policy](../../SECURITY.md) before installation or any deployment, storage, backup, or network change.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)
