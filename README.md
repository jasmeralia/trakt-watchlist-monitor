# Trakt Watchlist Monitor

[![CI](https://github.com/jasmeralia/trakt-watchlist-monitor/actions/workflows/ci.yml/badge.svg)](https://github.com/jasmeralia/trakt-watchlist-monitor/actions/workflows/ci.yml)

A self-hosted service that monitors your [Trakt](https://trakt.tv) watchlist for Amazon Prime Video
buy-price discounts and emails you when a watched item drops below your configured threshold.

## What it does

1. Fetches your Trakt watchlist (movies and TV seasons)
2. Excludes anything already in your Trakt collection
3. Looks up Amazon Prime Video buy prices via JustWatch
4. Tracks prices in a local SQLite database
5. Sends an email notification when a price drops by at least `DISCOUNT_THRESHOLD_PERCENT`

Only the highest available quality tier is tracked per item (UHD preferred over HD, HD over SD).

## Prerequisites

- A [Trakt](https://trakt.tv) account with a watchlist and collection
- Docker (for the recommended deployment method), or Python 3.12+ with
  [uv](https://docs.astral.sh/uv/) installed
- An email account with SMTP access (Gmail is supported)

## Obtaining API Keys

### Trakt

1. Log in to [trakt.tv](https://trakt.tv) and go to **Settings → Your API Apps**
   (or navigate directly to <https://trakt.tv/oauth/applications>)
2. Click **New Application**
3. Fill in a name (e.g., `watchlist-monitor`), set **Redirect URI** to `urn:ietf:wg:oauth:2.0:oob`,
   and click **Save App**
4. Note your **Client ID** and **Client Secret** — these go into `.env` as
   `TRAKT_CLIENT_ID` and `TRAKT_CLIENT_SECRET`
5. **Obtain OAuth tokens** using the helper script:

   ```bash
   uv run python scripts/authorize_trakt.py
   ```

   It opens Trakt's verification page, prints the code to enter, polls until approved,
   then saves the tokens to `.env`, or to the existing `tokens.env` beside `DB_PATH`
   when that runtime token store is present. It removes duplicate token entries from
   `.env` in that case. Keep the terminal open while you approve it. The manual flow
   below is available if needed:

   ```bash
   # Step 1 — request a device code
   curl -s -X POST https://api.trakt.tv/oauth/device/code \
     -H "Content-Type: application/json" \
     -d '{"client_id": "YOUR_CLIENT_ID"}' | python3 -m json.tool
   ```

   Open the `verification_url` shown in the response and enter the `user_code`.

   ```bash
   # Step 2 — exchange the device code for tokens (run after completing Step 1 in browser)
   curl -s -X POST https://api.trakt.tv/oauth/device/token \
     -H "Content-Type: application/json" \
     -d '{
       "code": "YOUR_DEVICE_CODE",
       "client_id": "YOUR_CLIENT_ID",
       "client_secret": "YOUR_CLIENT_SECRET"
     }' | python3 -m json.tool
   ```

   The response contains `access_token` and `refresh_token` — save both to `.env` as
   `TRAKT_ACCESS_TOKEN` and `TRAKT_REFRESH_TOKEN`.

### SMTP (Email Notifications)

#### Gmail

1. Enable **2-Step Verification** on your Google account
   (<https://myaccount.google.com/security>)
2. Go to **Security → App Passwords**
   (<https://myaccount.google.com/apppasswords>)
3. Click **Create**, choose a name, and copy the 16-character password shown
4. Set `SMTP_HOST=smtp.gmail.com`, `SMTP_PORT=587`, and use the App Password as `SMTP_PASSWORD`

#### Other providers

Use your provider's SMTP hostname and credentials directly. Most support STARTTLS on port 587.

## Configuration

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
$EDITOR .env
```

| Variable | Required | Default | Description |
|---|---|---|---|
| `TRAKT_CLIENT_ID` | Yes | — | Trakt application client ID |
| `TRAKT_CLIENT_SECRET` | Yes | — | Trakt application client secret |
| `TRAKT_ACCESS_TOKEN` | Yes | — | OAuth access token |
| `TRAKT_REFRESH_TOKEN` | Yes | — | OAuth refresh token |
| `TRAKT_USERNAME` | Yes | — | Your Trakt username |
| `SMTP_HOST` | Yes | — | SMTP server hostname |
| `SMTP_PORT` | No | `587` | SMTP server port |
| `SMTP_USERNAME` | Yes | — | SMTP login username |
| `SMTP_PASSWORD` | Yes | — | SMTP login password (App Password for Gmail) |
| `SMTP_FROM` | Yes | — | Sender email address |
| `SMTP_TO` | Yes | — | Recipient email address |
| `DISCOUNT_THRESHOLD_PERCENT` | No | `20.0` | Minimum % price drop to trigger a notification |
| `CHECK_INTERVAL_HOURS` | No | `6.0` | Hours between price checks |
| `API_REQUEST_INTERVAL_SECONDS` | No | `1.5` | Minimum delay between external API requests |
| `DB_PATH` | No | `/data/prices.db` | SQLite database path (inside container) |
| `LOG_LEVEL` | No | `INFO` | Logging verbosity: `CRITICAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG`, or `NOTSET` |
| `RUN_ONCE` | No | `false` | Run a single check cycle and exit instead of looping (also settable via `--once`) |

## Running with Docker

```bash
docker run -d \
  --name trakt-watchlist-monitor \
  --restart unless-stopped \
  -v "$(pwd)/.env:/app/.env:ro" \
  -v trakt_data:/data \
  ghcr.io/jasmeralia/trakt-watchlist-monitor:latest
```

- `.env` is mounted read-only — the container never modifies it
- `trakt_data` is a named Docker volume where price history persists between restarts
- View logs: `docker logs trakt-watchlist-monitor`

To pin a specific release:

```bash
docker pull ghcr.io/jasmeralia/trakt-watchlist-monitor:1.2.3
```

## Running Locally

```bash
cp .env.example .env
$EDITOR .env
make venv
uv run python -m trakt_watchlist_monitor
```

## Scripts

`scripts/add_trakt_collection.py` manually adds or re-tags a single movie or episode in your
Trakt collection with full metadata (media type, resolution, audio, audio channels, HDR, 3D) —
useful when Sonarr (or another tool) fails to auto-add an item with the correct tags. It reads
Trakt credentials from the same `.env` used by the rest of this project.

```bash
make venv

# preview only, nothing sent
uv run python scripts/add_trakt_collection.py \
  --url "https://app.trakt.tv/movies/nobody-2021" \
  --resolution uhd_4k --audio dolby_atmos --audio-channels 7.1 --hdr dolby_vision

# check current collection metadata, no changes
uv run python scripts/add_trakt_collection.py --url "..." --check-only

# actually write it
uv run python scripts/add_trakt_collection.py --url "..." --resolution uhd_4k --commit
```

Run `uv run python scripts/add_trakt_collection.py --help` for the full option list. Episodes
can be given as `--show-slug`/`--season`/`--episode`, including season `0` for specials; when
`--url` cannot be parsed, those flags or `--movie-slug` are used instead. A closed or empty
confirmation prompt cancels without sending anything.

For a reviewed CSV of movies, `scripts/add_trakt_collection_batch.py` verifies each Trakt ID,
checks that none are already collected, then submits and verifies the batch. The CSV must contain
`amazon_title`, `amazon_url`, `trakt_title`, `trakt_year`, `trakt_id`, and `trakt_slug`. It previews
by default; `--commit` writes the batch, and `--force` skips the confirmation prompt when used
with `--commit`. Its defaults are `digital`, `uhd_4k`, and stereo `2.0` channels. Files with more
than 100 movies are sent in requests of at most 100, and the whole collection is verified
afterward. If a request fails partway, the batches already sent stay in the collection; a re-run
then refuses those movies as already collected, so remove them from the CSV first.

```bash
# Preview a reviewed list
uv run python scripts/add_trakt_collection_batch.py --input reviewed-movies.csv

# Add it after reviewing the preview
uv run python scripts/add_trakt_collection_batch.py --input reviewed-movies.csv --commit
```

For recurring full-library audits, `scripts/audit_amazon_trakt.py` reads an Amazon export with
`Amazon title` and `Amazon URL` columns, searches Trakt, and compares candidates with your current
movie collection. It creates JSON as the editable decision source and a generated Markdown report.
Candidates are suggestions only; verify each match against the Amazon detail page before approving.
Exact title matches from the monitor's most recent watchlist snapshot are included as candidates
when Trakt search omits them; the monitor must have completed a successful cycle to populate this
cache.
The JSON supports multiple selected Trakt IDs for a multi-film bundle; `review_note` evidence is
required before confirmed entries can be exported.
Run the audit and batch scripts with `DB_PATH` pointing at the monitor's data directory. If an
OAuth token refresh is needed, the rotated token is written to `tokens.env` beside that database.
The audit opens that database read-only and never creates or migrates it; when it is missing or
has no watchlist snapshot, the audit warns and continues without cached candidates.

Each entry's `audit_status` is a review hint, never a decision. `already_collected` requires a
collected candidate whose year matches a year in the Amazon title, such as `Title (2012)`, or a
Trakt ID confirmed in a previous review. A collected title match without that evidence is
`title_match_collected_review`. An `error` status means the Trakt search for that entry failed;
its previous decision is kept and refreshed on the next audit.

`--previous` matches entries by Amazon ASIN when the URL contains one, so tracking parameters and
`/dp/` versus `/gp/video/detail/` forms keep their decisions. It warns about previous decisions
that no longer match an entry. A carried-over `add` whose selected movies are now all collected
becomes `already_collected`; one whose selection no longer appears among the candidates or is only
partly collected becomes `stale` and must be reviewed again. Export skips stale entries and
reports them.

While an audit runs, progress is saved to `<json>.partial`. The `--json` file is replaced only
after the whole audit finishes, and the `.partial` file is then deleted. When `--previous` and
`--json` name the same file, the prior complete decisions are first saved as `<json>.bak`.

```bash
# Generate an audit
uv run python scripts/audit_amazon_trakt.py \
  --input amazon-library.csv \
  --json amazon-audit.json \
  --markdown amazon-audit.md

# Re-run after a new export while preserving prior review decisions; the overwritten JSON is saved
# as .bak
uv run python scripts/audit_amazon_trakt.py \
  --input amazon-library.csv --previous amazon-audit.json \
  --json amazon-audit.json --markdown amazon-audit.md

# After reviewing the JSON, export only confirmed missing movies
uv run python scripts/audit_amazon_trakt.py \
  --export-reviewed amazon-audit.json --output reviewed-movies.csv
```

Pass the exported CSV to `add_trakt_collection_batch.py` for preview and collection updates.

## Development

```bash
make venv       # sync the uv-managed .venv, including development dependencies
make lintfix   # auto-fix formatting and import order with ruff
make lint       # ruff + mypy + pylint + shellcheck + hadolint
make test       # run pytest and write coverage.xml for Codecov
make clean      # remove .venv and all caches
```

All changes must pass `make lintfix && make lint && make test` before committing.
See [AGENTS.md](AGENTS.md) for development rules and [docs/DESIGN.md](docs/DESIGN.md) for
the architecture reference.

## CI/CD

- **Pull requests**: lint and tests run automatically as a required status check
- **Merges to master**: a new semver patch tag is created and a Docker image is built and
  pushed to GHCR as both `x.y.z` and `latest`
- **Dependabot**: weekly updates for Python packages, GitHub Actions, and the base Docker image

## License

This project is licensed under the [MIT License](LICENSE).
