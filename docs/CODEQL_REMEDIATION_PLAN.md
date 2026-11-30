# CodeQL alert remediation plan

Snapshot reviewed on 2026-11-30 from the alerts recorded in Odoo task 673 and the current
open-alert state in GitHub. The task records 42 open alerts: 33 high and 9 medium. None had
been dismissed at review time. The API inventory matched the task's per-repository counts.

This is a cross-repository plan. Implement each fix in its owning repository on a feature branch,
then use that repository's normal PR and CI process. Keep alerts open until the fix is merged and a
new analysis confirms resolution. Dismiss only after confirming a finding is a false positive or
accepted risk, with a short justification in GitHub.

## Order of work

### 1. Address security-sensitive findings

1. **TempestTrace: remove ReDoS risk (4 high).** Review the four flagged expressions in
   `src/tempesttrace/redaction.py` and `src/tempesttrace/backup.py`. Replace ambiguous nested or
   repeated regex constructs with bounded patterns or a linear parser. Add adversarial long-input
   cases for the reported prefixes/repeated characters, and verify redaction output stays correct.
2. **GaleFling and jasmeralia.com-directus: validate URL hosts by parsed hostname boundaries
   (4 high production-code alerts).** In `src/platforms/snapchat.py`, compare parsed hosts against
   `snapchat.com` or a dot-delimited subdomain and validate the expected scheme/path. In
   `site/src/lib/download-link.ts`, use exact-or-dot-suffix host checks for `itch.io`,
   `steampowered.com`, and `steamcommunity.com`. Add deceptive-host cases such as
   `evil-example.com` and `steamcommunity.com.attacker.test`.
3. **StormFuse: replace both `tempfile.mktemp` calls (2 high).** Use securely created temporary
   files/directories (`NamedTemporaryFile`/`TemporaryDirectory` or an equivalent atomic API), keep
   their lifetime scoped to the job, and pass the generated path to ffmpeg. Cover cleanup on
   success, failure, and cancellation.
4. **GaleFling: review clear-text credential export (1 high).** The alert points at exporting test
   configuration to a user-selected `.env` file. Confirm the exported values and intended workflow;
   avoid including live credentials, restrict file permissions where supported, and make the
   sensitivity explicit in the export flow. If clear-text export is an intentional, user-directed
   feature, document the rationale and resolve the alert with that context rather than silently
   suppressing it.
5. **plexscripts: harden or retire the legacy SSH example (1 high).** The finding is in
   `reference/legacy-python/ofdl_rsync.py`. Replace `AutoAddPolicy` with verified known-hosts
   checking (or a pinned host key), and fail closed on an unknown/changed key. If this reference
   script is obsolete, remove it or make its non-production status clear and still prevent unsafe
   copy-paste use.
6. **wishlist-monitor: review the SHA-1 fallback identifiers (2 high).** The hashes in
   `fetchers/throne.py` are used as item identifiers, not password storage. Confirm that they are
   not used for authentication or integrity. Prefer SHA-256 for new fallback IDs; preserve existing
   persisted IDs or provide a deliberate migration so wishlist identity does not churn.

### 2. Fix the remaining URL checks and classify test-only alerts

- **TempestTrace: Streamlabs URL checks (2 high).** Replace substring gating around the flagged
  patterns in `src/tempesttrace/redaction.py` with parsing/validation that recognizes only the
  intended Streamlabs hostname and path. Test lookalike hosts and valid token paths.
- **GaleFling: URL substring findings (16 high total across tests and one production file).** Fix
  the Snapchat production finding as above. Review the 15 flagged test locations in
  `tests/functional/webview_helpers.py`, `tests/test_webview_platform.py`,
  `tests/functional/test_twitter_post.py`, `tests/test_results_dialog.py`,
  `tests/test_meta_oauth.py`, `tests/test_meta_facebook_page_platform.py`, and
  `tests/test_logger.py`. Determine whether each is an assertion/test helper modeling a safe-host
  check or a real sanitizer used by runtime code. Correct host-boundary logic where it exercises
  production behavior; otherwise retain meaningful negative tests and document why CodeQL's
  substring rule does not represent a production vulnerability before dismissing those alerts.
- **adult-sub-monitor: URL substring finding (1 high).** Review
  `tests/sites/test_wowgirls_platform.py` as test-only first. Trace the tested code to its runtime
  host validation; fix that code if it accepts attacker-controlled lookalike domains. Dismiss only
  if the finding is limited to a test fixture/assertion and record the reason.

### 3. Restrict GitHub Actions token permissions (9 medium)

Set explicit least-privilege permissions on each flagged workflow, using `contents: read` as the
starting point. Check every step/action for required token scopes first; grant additional scopes only
to the job that needs them. The affected workflows are:

| Repository | Workflow |
| --- | --- |
| adult-sub-monitor | `.github/workflows/ci.yml` (2 alerts) |
| decky-renpy-installer | `.github/workflows/ci.yml` |
| docker-ai-cli-agents | `.github/workflows/ci.yml` |
| docker-ai-export-requester | `.github/workflows/lint.yml` |
| git-activity-monitor | `.github/workflows/ci.yml` |
| jasmeralia-agent-plugins | `.github/workflows/lint.yml` |
| rincity-tweaks | `.github/workflows/python-lint.yml` |
| trakt-watchlist-monitor | `.github/workflows/ci.yml` |

For this repository's `.github/workflows/ci.yml`, the workflow checks out source, installs tools,
runs lint/tests, and uploads coverage with a secret. The remediation is to declare
`permissions: contents: read` at the workflow level. The Codecov upload uses its configured secret;
it does not require broader `GITHUB_TOKEN` permissions. Confirm the alert clears on the next
default-branch CodeQL analysis after the change merges.

## Alert inventory

| Repository | Count | Findings |
| --- | ---: | --- |
| GaleFling | 18 | 1 clear-text sensitive data; 17 incomplete URL checks (16 test locations, 1 Snapchat runtime check) |
| TempestTrace | 6 | 4 ReDoS; 2 Streamlabs URL checks |
| adult-sub-monitor | 3 | 2 missing workflow permissions; 1 test URL check |
| jasmeralia.com-directus | 3 | 3 URL host-boundary checks |
| StormFuse | 2 | 2 insecure temporary-file calls |
| wishlist-monitor | 2 | 2 SHA-1 identifier fallbacks |
| decky-renpy-installer | 1 | Missing workflow permissions |
| docker-ai-cli-agents | 1 | Missing workflow permissions |
| docker-ai-export-requester | 1 | Missing workflow permissions |
| git-activity-monitor | 1 | Missing workflow permissions |
| jasmeralia-agent-plugins | 1 | Missing workflow permissions |
| plexscripts | 1 | Weak SSH host-key validation in legacy reference script |
| rincity-tweaks | 1 | Missing workflow permissions |
| trakt-watchlist-monitor | 1 | Missing workflow permissions |

## Completion checks

- Add focused regression tests for each behavioral security fix, including adversarial URLs and
  pathological regex inputs where applicable.
- Run each repository's documented lint/test/CI checks and inspect the fresh CodeQL analysis.
- For every remaining alert, either fix it or record a supported false-positive/accepted-risk
  rationale on the alert. Reconcile the final open-alert count against GitHub before closing Odoo
  task 673.
- Keep the seven private repositories listed in task 673 out of this remediation scope; hosted
  CodeQL scanning there remains unavailable under the current GitHub plan.
