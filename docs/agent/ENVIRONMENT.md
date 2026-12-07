Read when: you need credentials by name, local tooling paths, hooks, or scheduled jobs. Names only, never values.
Verified: 2026-12-07 @ d8acb38
Covers: api/secrets.example.php,api/alert-email.php,scripts/deploy.sh,.claude/settings.json,.claude/hooks/*

# Environment

## Deploy (shell env or CI secrets)
| Name | Used by |
|---|---|
| `FTP_HOST`, `FTP_USER`, `FTP_PASS` | `scripts/deploy.sh` (aborts if unset). Remote docroot recorded in root `README.md` |

## Server constants (`api/secrets.php`, git-ignored, upload by hand; template `api/secrets.example.php`)
`EZEE_HOTEL_CODE`, `EZEE_API_KEY`, `EZEE_AUTH_CODE`, `EZEE_PAYMENT_ID`, `EZEE_CURRENCY_ID`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`; optional overrides `EZEE_BASE_URL` (tests only), `ALERT_EMAIL` (default in committed `api/alert-email.php`).
- Test vs live = which `RAZORPAY_KEY_ID` (`rzp_test_*`/`rzp_live_*`) is present. No code flag.
- Webhook: Razorpay Dashboard -> Webhooks -> URL `/api/razorpay-webhook.php`, event `payment.captured`; its secret goes in `RAZORPAY_WEBHOOK_SECRET`.
- Pending orders: `../../ezee-pending-orders` relative to the docroot parent (`config.php:40`); must be writable by PHP.
- Cron: `php api/reconcile-pending.php` every 5 min on Hostinger (earlier notes; the hPanel entry itself was not verified).

## SEO tooling (`~/.config/mosaic-seo/env`, mode 600; `source` it in the same command, never print)
Names present: `SITE_URL`, `GCP_PROJECT_ID`, `GOOGLE_API_KEY`, `GSC_PROPERTY`, `GA4_PROPERTY_ID`, `BING_WEBMASTER_API_KEY`, `CLARITY_API_TOKEN`, `INDEXNOW_KEY`, `INDEXNOW_KEY_LOCATION`, `HOSTINGER_API_TOKEN`, `HOSTINGER_USERNAME`.
Venv `~/.config/mosaic-seo/venv/bin/python3` is per machine: on the Ubuntu PC it was missing until 2026-12-07, when it was rebuilt from the claude-seo plugin's `requirements.txt`. `~/.config/claude-seo/google-api.json` (points Google tools at `~/.config/mosaic-seo/gcp-sa.json`) and the `~/.cache/claude-seo/drift` symlink are also per machine; without the JSON, GSC Search Analytics falls back to gcloud ADC and gets "Permission denied". Unlighthouse is a global npm install (`npm install -g unlighthouse`). `setup-platforms.sh` writes all of these, but its gcloud steps and macOS `sed -i ''` make running only its local steps safer on Linux. The claude-seo plugin runtime is separate: `python3 <plugin>/scripts/runtime.py setup` builds `~/.local/share/claude-seo/.venv` plus its Chromium. `PYTHONPATH` (global `~/.claude/settings.json`) loads `~/.config/mosaic-seo/pyhook`, which forces Playwright onto system Google Chrome; since 2026-12-07 it does so only where Chrome is installed (the Mac), so the Ubuntu PC uses Playwright's Chromium. Ubuntu 26.04 blocks Chromium's own sandbox (`kernel.apparmor_restrict_unprivileged_userns=1`): claude-seo falls back to no sandbox with a warning, and Unlighthouse's Chrome crashes unless it gets `--no-sandbox`. The project `.claude/settings.local.json` lets sandboxed Bash write `~/.cache/claude-seo` and `~/.local/share/mosaic-seo`.
IndexNow key file is public by design: `140ef5ae933ea27ef5ec39a4c06690e1.txt` at the site root.

## Local tools
| Tool | Need |
|---|---|
| `php` CLI | selftest, E2E, deploy of PHP (8.5.12 here) |
| `lftp` | `deploy.sh` |
| `jq` | the repo guard scripts in `.claude/hooks/` |

## Scheduled job

## Hooks (guardrails)
| Hook | Where | Effect |
|---|---|---|
| `block-creds-edit` | `.claude/hooks/block-creds-edit` | Blocks edits to any path ending `api/secrets.php`. Script present but not wired in `settings.json`; `project_sync.py pre` enforces the same rule. |
| `block-diagnostic-file-deploy` | `.claude/hooks/block-diagnostic-file-deploy` | Blocks `deploy.sh` with diag/debug/test in the command. Script present but not wired in `settings.json`; `project_sync.py pre` enforces the same rule. |
| `project_sync.py pre` | `.claude/settings.json` (Claude) | Project-sync reminder from `~/.claude/hooks/project_sync.py` |
| `project_sync.py pre/post` | `/etc/codex/hooks.json` (managed machine-wide for Codex) | `~/.codex/hooks/project_sync.py` runs the guard on Bash, apply_patch, Edit, Write, MultiEdit and NotebookEdit and the post-edit hook on apply_patch, Edit and Write. The script selects rules by repo name, so behavior is unchanged |

On this machine, the sandbox enforces `deny_read` from `/etc/codex/requirements.toml` for `api/secrets.php`, blocking Codex from reading or writing it.

## MCP
`razorpay`: official local server (github.com/razorpay/razorpay-mcp-server @ `7950d51d118c`, built with Go into `~/.local/share/mosaic-seo/razorpay-mcp/`), started read-only by `~/.config/mosaic-seo/mcp/razorpay.sh` for Claude and Codex. Keys: `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` in `~/.config/mosaic-seo/razorpay.env` (mode 600, never in the repo). The hosted `mcp.razorpay.com` OAuth sign-in returns 406 for local callbacks, so it is not used.
