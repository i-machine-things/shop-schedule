# Shop Schedule

Kiosk display for a machine shop floor — runs on a Linux Single Board Computer or a Windows PC (see [Setup](#setup)). Every 15 minutes (cron on Linux, Task Scheduler on Windows) during the shop's active hours, pulls the current Foreman's Report data and serves an auto-scrolling HTML schedule on a wall-mounted screen.

> Two ways to get data in: **query JobBoss directly** over the network (preferred — see [JobBoss DB source](#jobboss-db-source)), or drop/upload the Foreman's Report PDF export (see [PDF source](#pdf-source) — drop a PDF directly into the `incoming/` folder, or upload it via [options.html](#uploading-files)). If `JOBBOSS_DB_HOST` is set in `.env`, the DB path is used and the PDF settings are ignored.

## Screenshots

| Landing page | Options | Schedule |
|---|---|---|
| ![Landing page — live clock and navigation](screenshots/index.png) | ![Options page — rotation config, upload, and department colors](screenshots/options.png) | ![Schedule — dark-theme table grouped by work centre](screenshots/schedule.png) |

## How it works

1. `run_update.sh` (Linux, via cron) or `run_update.ps1` (Windows, via Task Scheduler) runs every 15 minutes, around the clock
2. It loads credentials from `.env` and runs `update_schedule.py`, which immediately no-ops outside `SCHEDULE_ACTIVE_START_HOUR`/`SCHEDULE_ACTIVE_END_HOUR` (`.env`, default 5am-5pm local time) — nothing changes in JobBoss while the shop's closed, so there's nothing to pull. A manual PDF drop/upload (`process_drop.py`) always bypasses this via `update_schedule.py --force`, so it takes effect immediately rather than waiting for the next active-hours cycle
3. If `JOBBOSS_DB_HOST` is set, it queries JobBoss directly for the entire open, released schedule; otherwise it parses whatever PDF is sitting at `PDF_PATH`, dropped into `incoming/` or uploaded via `options.html` (see [PDF source](#pdf-source))
4. `schedule.html` is regenerated and picked up live by Chromium in kiosk mode

## JobBoss DB source

Queries `Job`, `Job_Operation`, and `Work_Center` directly — no export/email step needed. Only the columns needed for display are selected (no pricing, cost, or margin fields).

Pulls the entire open, released schedule — no day-ahead cutoff. How much of it any one viewer actually sees is a local, per-browser choice (see [Schedule window](#schedule-window) below), not something configured here. On a shop with a large number of open job-operations, note that the per-row current-work-center/remaining-hours lookup now runs across the whole backlog on every refresh, not just a near-term slice.

**Use a dedicated read-only login**, not an existing admin/user account — if this device or its `.env` is ever compromised, a read-only login scoped to four tables is a much smaller exposure than whatever broader access an existing login has. Run as a JobBoss DB admin:

```sql
CREATE LOGIN shop_schedule_ro WITH PASSWORD = 'choose-a-strong-password';
USE <your_jobboss_database>;
CREATE USER shop_schedule_ro FOR LOGIN shop_schedule_ro;
GRANT SELECT ON dbo.Job TO shop_schedule_ro;
GRANT SELECT ON dbo.Job_Operation TO shop_schedule_ro;
GRANT SELECT ON dbo.Work_Center TO shop_schedule_ro;
GRANT SELECT ON dbo.Delivery TO shop_schedule_ro;
```

**Upgrading an existing install:** the Delivery grant is new (Ship Qty/Promised Date columns). Run just that one line, as a JobBoss DB admin, against an existing `shop_schedule_ro` login:

```sql
USE <your_jobboss_database>;
GRANT SELECT ON dbo.Delivery TO shop_schedule_ro;
```

Then set in `.env`:

```dotenv
JOBBOSS_DB_HOST='SMI-APP02\JBSQL'
JOBBOSS_DB_PORT=
JOBBOSS_DB_NAME=<your_jobboss_database>
JOBBOSS_DB_USER=shop_schedule_ro
JOBBOSS_DB_PASS=<the-password-from-above>
```

Use the exact `Server` value from your SQL Server ODBC DSN (Windows: ODBC Data Sources → System DSN → your DSN → Configure) for `JOBBOSS_DB_HOST` — for a named instance like `SMI-APP02\JBSQL`, leave `JOBBOSS_DB_PORT` blank and it resolves the real port automatically via the SQL Browser service, the same way the ODBC driver does it for Excel/Power Query. Only set `JOBBOSS_DB_PORT` if that resolution isn't available (e.g. the browser service/UDP 1434 is firewalled) and a DBA has given you a static port instead.

**Quote the host value if it contains a backslash** — `run_update.sh` sources `.env` with bash, which silently strips an unquoted backslash. `JOBBOSS_DB_HOST='SMI-APP02\JBSQL'`, not `JOBBOSS_DB_HOST=SMI-APP02\JBSQL`. The same quoting works unchanged in `run_update.ps1` on Windows — its `.env` parser matches bash's single-quote handling for exactly this reason, so one `.env` file is portable between both installers.

The device needs network access to the SQL Server (same LAN as the shop floor is normally sufficient — both the resolved TCP port and UDP 1434 if using instance-name resolution). Uses [`python-tds`](https://pypi.org/project/python-tds/) — pure Python, no native ODBC driver to install, which matters on ARM boards where Microsoft's ODBC driver support is inconsistent.

> **Known gap, partially resolved:** `Promised` now comes from `Delivery.Promised_Date` (the soonest still-open delivery for the job, same selection logic as the sibling `jobdocs` project's Job Report), so overdue-date highlighting is active in this mode. `Ship Qty` is sourced too (`Delivery.Promised_Quantity`), but that specific column is an **unverified best guess**, not yet confirmed against live data — see `jobboss_db.py`'s comment on the `Delivery` lookup for the exact query to check it with. Everything else (job, customer, part, work center, schedule dates, remaining hours) matches the real Foreman's Report, verified against production data.

> **Known limitation — unencrypted transport by default:** `pytds` doesn't encrypt the connection unless given a CA certificate file. By default `JOBBOSS_DB_CAFILE` is unset, so credentials and job/customer data travel in plaintext between the device and the SQL Server. This matches the existing trust model for this server — the reference ODBC DSN itself is configured with `Data Encryption: No` — so leaving it unset doesn't introduce a new exposure beyond what Excel/Power Query access already has. To close the gap, set `JOBBOSS_DB_CAFILE` to a PEM/Base-64-encoded copy of the SQL Server's TLS certificate (SQL Server auto-generates a self-signed one by default even when unused — a DBA can find which one is active in **SQL Server Configuration Manager → SQL Server Network Configuration → Protocols for `JBSQL` → Certificate tab**, then export its public certificate only, no private key, via `certlm.msc` → Personal → Certificates → right-click → All Tasks → Export → Base-64 encoded X.509). Requires `pyOpenSSL` on the device (installed by `install.sh`). Worth doing whenever someone with DBA access on `SMI-APP02\JBSQL` is available.

## PDF source

Used as a fallback when `JOBBOSS_DB_HOST` is unset — for installs that can't reach the JobBoss SQL Server over the network yet.

```dotenv
PDF_COMPANY_NAME="Your Company Name"   # Optional — skips this line during PDF parsing
PDF_FILENAME=foremans_report.pdf        # Optional — avoids accidentally parsing a stray PDF
```

Leave `JOBBOSS_DB_HOST` unset to use this path: `update_schedule.py` parses whichever PDF is sitting at `PDF_PATH`, gotten there by dropping it into `incoming/` or uploading it via `options.html` (see [Uploading files](#uploading-files) below) — both go through `process_drop.py`.

## Requirements

**Linux:**
- Single Board Computer (tested on BananaPi M4 zero) running Armbian v26.2.1
- Python 3 with `pdfplumber` and `python-tds` (`pip3 install pdfplumber python-tds`)
- Chromium browser
- Either: network access to the JobBoss SQL Server (see above), or a PDF dropped into `incoming/`/uploaded via `options.html` (see [PDF source](#pdf-source))

**Windows:**
- Windows 10/11, Python 3 ([python.org](https://www.python.org/downloads/) — check "Add python.exe to PATH" during install)
- Chrome or Edge (Edge is already present on any current Windows install)
- Network access to the JobBoss SQL Server (see above), or a PDF dropped into `incoming/`/uploaded via `options.html` — works the same as Linux.

## Setup

Released for both Linux and Windows — pick whichever matches your hardware. Both read the same `.env` format and serve the same pages on port 8080.

### Linux

```bash
# Clone on the Pi
git clone https://github.com/i-machine-things/shop-schedule.git ~/shop-schedule
cd ~/shop-schedule

# Run the installer (installs deps, sets up cron, starts kiosk service)
bash install.sh
```

The installer creates `.env` from the example — edit it with your credentials before the first run. At minimum:

```dotenv
SHOP_NAME="Your Shop Name"   # Shown in the page header and browser title
```

Then fill in the `JOBBOSS_DB_*` block (preferred — see [JobBoss DB source](#jobboss-db-source) below). If DB access isn't available yet, drop a PDF into `incoming/` or upload one via `options.html` instead (see [PDF source](#pdf-source)).

### Windows

```powershell
# Clone it somewhere permanent -- the installer wires absolute paths from here
git clone https://github.com/i-machine-things/shop-schedule.git C:\shop-schedule
cd C:\shop-schedule

# Run as Administrator (right-click PowerShell -> Run as Administrator) --
# scheduled tasks need it
.\install.ps1
```

Sets up the same `.env`, a venv, a Task Scheduler job every 15 minutes (`ShopScheduleUpdate`), the HTTP server at boot (`ShopScheduleServer`), a daily release check (`ShopScheduleAutoUpdate`, see [Updating](#updating) below), and a local kiosk display at logon (`ShopScheduleKiosk`, Chrome if present else Edge). The installer only prompts for `SHOP_NAME` — fill in `JOBBOSS_DB_HOST`/`NAME`/`USER`/`PASS` in `.env` yourself afterward (see [JobBoss DB source](#jobboss-db-source) below).

#### Securing the DB password (Windows)

`JOBBOSS_DB_PASS` sits in `.env` as plaintext by default, like every other value here — fine on Linux where `install.sh` locks the file to `600`, but Windows has a better option. Excel/Power Query avoids storing a SQL password at all by defaulting to Windows Integrated Authentication (your logged-in identity, not a password); when it does remember one, it encrypts it via **DPAPI**, the same mechanism behind Windows Credential Manager.

```powershell
# After JOBBOSS_DB_PASS is set in .env:
.\protect-db-password.ps1
```

Rewrites `JOBBOSS_DB_PASS` in `.env` as a DPAPI-encrypted blob (`dpapi:...`); `jobboss_db.py` decrypts it transparently at connect time. Re-run it any time after changing the password — it's a no-op if already encrypted.

Uses `LocalMachine` scope, not `CurrentUser`: the `ShopScheduleServer`/`ShopScheduleUpdate` scheduled tasks run as `SYSTEM`, not the account that ran this script, and `CurrentUser`-scoped DPAPI blobs only decrypt for the exact account that created them. `LocalMachine` scope means any local account on that PC *could* decrypt it, not only `SYSTEM` — still meaningfully better than the plaintext file it replaces (decryption needs local code execution on that specific machine, not just read access to `.env`), but it isn't full account-level secrecy. Windows Integrated Authentication (no stored password at all) would be stronger still, but needs the JobBoss SQL Server to allow Windows logins and a DBA-provisioned service account — out of scope here, left as a possible future option.

### Updating

**Off by default.** `install.sh`/`install.ps1` always set up the daily check, but `auto_update.py` does nothing unless `AUTO_UPDATE_ENABLED=1` is set in `.env` — updating a production kiosk's running code unattended, with no one necessarily watching, is opt-in on purpose. Set it once you're comfortable trusting the pipeline.

Once enabled: checks GitHub once a day for the latest tagged release — never `master` directly, only a version someone deliberately tagged (see `.claude/CLAUDE.md`'s release process) — and if it's newer than what's currently checked out, pulls it (`git fetch --tags` + `git checkout <tag>`) and restarts the HTTP server so the new code takes effect. `update_schedule.py` needs no restart: the 15-minute cron/Task Scheduler cycle already re-invokes it fresh every time, so it always runs whatever's on disk.

Fails safe: a failed git update leaves the existing checkout running untouched; a failed restart leaves the new code checked out but logs that the server needs a manual restart. Either way, check `auto_update.log` (next to `update_schedule.py`) if the device doesn't seem to have picked up a release you expected it to.

Restarting the server needs a privilege neither platform's day-to-day update cron normally has: `install.sh` provisions a narrow, passwordless `sudo` rule scoped to exactly `systemctl restart foreman-server` (nothing broader) so the unattended cron job can do it without a password prompt it could never answer; on Windows, `ShopScheduleAutoUpdate` simply runs as `SYSTEM` like the other scheduled tasks, which can already freely stop/start `ShopScheduleServer`.

To turn it back off: set `AUTO_UPDATE_ENABLED=` (blank) in `.env` — no need to touch cron/Task Scheduler. The device will then only ever update when you manually pull a new tag yourself.

## Remote access

Once the installer runs, the kiosk and schedule are served over HTTP on port 8080:

```text
http://<pi-ip>:8080/              ← landing page
http://<pi-ip>:8080/kiosk.html    ← kiosk display with page rotation
http://<pi-ip>:8080/schedule.html ← raw schedule table (no rotation)
http://<pi-ip>:8080/options.html  ← rotation config, uploads, and department colors
http://<pi-ip>:8080/schedule.json ← same data as JSON, for non-browser clients
```

The schedule polls for updates every 60 seconds and swaps in new content without reloading.

## Non-browser clients

`schedule.json` carries the same `{report_date, thru_date, sections}` data used internally to render the HTML pages — regenerated on every `update_schedule.py` run, served as a static file (no extra endpoint). Useful for any display that can't run a browser, e.g. the [**Roku client**](#roku-client) in this repo, a native Roku kiosk channel that polls this and renders the table natively (Roku's public SDK has no web-view component to show `kiosk.html` directly).

## Client kiosks

Any number of display-only screens can be set up as clients pointing at the server. On a fresh Armbian/Debian machine on the same network:

```bash
curl http://<server-ip>:8080/install | bash
```

Or navigate to `http://<server-ip>:8080/install.html` for a copyable one-liner with management commands. The script installs a minimal X11 + Chromium session and a systemd service (`shop-kiosk.service`) that polls the server on boot until it is reachable before opening the browser — so the display recovers automatically after power outages regardless of which device boots first.

> **Note:** `curl | bash` over plain HTTP is only safe on a trusted local network. To verify the script before running it, download it first (`curl -O http://<server-ip>:8080/install`), inspect it, then execute it manually.

## Uploading files

Navigate to `http://<pi-ip>:8080/options.html` from any device on the same network (Upload section).

- **Foreman's Report** — drop the PDF exported from JobBoss. The schedule regenerates automatically within a few seconds (same as dropping it in `incoming/`).
- **Display PDFs** — drop any PDF to add it to the kiosk rotation. It appears immediately in the list and will show as a slide the next time the kiosk loops. Remove it from the list to delete it from the rotation.

Uploaded display PDFs are stored in `public/raw/` and their entries are managed automatically in `public/pages.json`.

## Work center filter

The schedule page has a fixed sidebar listing every work center in the current report. Tapping a WC solos it (first tap); subsequent taps toggle additional WCs in or out. Tapping the sole active WC resets to showing all. The **All** button at the top also resets to the full view. Next to it, a **Dept** dropdown is a quick-filter shortcut: picking a department narrows the selection straight to that department's work centers in one step, same as tapping each of its WCs individually.

## Schedule window

Below the work center filter, two independent controls narrow what's displayed — both are local, per-browser display preferences, stored in `localStorage` like the theme toggle, with no effect on the server, `schedule.json`, or any other kiosk/browser viewing the same schedule.

**Schedule Window** (Today / 3 Days / 1 Week / 2 Weeks / All) limits the view to jobs starting within that many days. A section's header hides too once none of its jobs are visible. **All** shows everything the server sent — what "everything" means depends on the data source: with [JobBoss DB source](#jobboss-db-source), the server always queries and sends the entire open schedule, no day cap; with [PDF source](#pdf-source), "everything" is whatever job rows the Foreman's Report PDF itself contained — the server has no way to pull more than the PDF supplied.

**Schedule Mode** (Standard / WC Dispatch) is a separate toggle, not another day count. In **WC Dispatch**, within each work center's own section, only jobs whose *current* operation (JobBoss's `Curr_WC`) is actually sitting at that work center right now are shown — i.e. `wc == curr_wc` — rather than every job scheduled to eventually pass through it. It combines with whatever Schedule Window is selected rather than replacing it (e.g. "1 Week" + WC Dispatch shows only ready-to-run jobs due within a week). Useful for an operator who wants "what can I pick up at my station right now" instead of "what's in my station's future queue."

## Print report

Below Schedule Mode, **Print Report** prints a physical copy of what's currently on screen — a run list to hand to a station rather than something read off the screen.

What prints mirrors what's currently on screen: the Work Center filter, Schedule Window, and Schedule Mode all still apply, so narrowing to a department up in the Work Center filter and printing afterward prints only that department's work centers, and printing "1 Week" + WC Dispatch prints only the jobs that filter leaves visible. **Print** opens the browser's print dialog, and is disabled whenever the Work Center filter has nothing active. By default, work centers flow continuously and a page break occurs only where content overflows. Enable **One page per workcenter** (saved per browser) to start each selected work center on its own page. In that mode, the report header repeats on every work center's first page.

Always prints Letter landscape — the print dialog's own Orientation control won't offer Portrait, because the page-number pagination (below) has to assume one fixed page size to stay accurate, and nothing in JS can read back whatever orientation the print dialog actually ends up using.

The header also names the active Schedule Window (e.g. "1 Week (thru 11/18/26)", or just "All" with no date) so a printed page says what it covers without anyone needing to check the screen it came from — computed fresh at print time, not baked into the page on load, so it's always the window that was actually selected when **Print** was clicked. Every page also gets a "Page X of Y" at its top right — computed and placed by ordinary JavaScript (measuring each section/row's real height and inserting a forced page break plus a label), not CSS Paged Media's `@page` margin boxes (`@top-right` etc.). Firefox has never implemented those margin boxes at all — only Chromium has — so this report needed to work without them to print correctly outside Chromium/Edge. A side effect: a work center whose own job list is too long for one page is automatically split across multiple pages, each repeating the column headers, rather than just overflowing uncontrolled.

Each job row also prints a Code128 barcode under the job number, and another under the Oper cell — the second one encodes JobBoss's own internal Operation Key (a numeric ID, not the "OP1"-style label shown as text next to it), so scanning it identifies the exact operation row rather than an op label that isn't guaranteed unique across jobs. That number also repeats as plain text right below its barcode, since — unlike the job number, already shown as text above its own barcode — the Operation Key otherwise wouldn't appear anywhere readable on the page. DB-sourced only: a PDF-parsed report has no access to that internal key, so that barcode (and its plaintext number) is simply omitted there. Both barcodes are generated client-side (no server round-trip, no third-party JS) and render once at page load and again whenever the schedule refreshes.

## Page rotation

The kiosk can rotate through additional web pages between schedule views. After the schedule has scrolled a configurable number of times, it fades to the next page, holds it, then fades back.

Edit `public/pages.json` on the Pi to configure:

```json
{
  "scroll_cycles": 2,
  "page_duration": 60,
  "transition_ms": 800,
  "after_page": "schedule",
  "pages": [
    "https://example.com/safety-notice",
    { "url": "https://example.com/dashboard", "duration": 30 }
  ]
}
```

| Key | Default | Description |
|-----|---------|-------------|
| `scroll_cycles` | `2` | Full scrolls through the schedule before switching |
| `page_duration` | `60` | Seconds to show each page (overridable per page) |
| `transition_ms` | `800` | Crossfade duration in milliseconds |
| `after_page` | `"schedule"` | `"schedule"` — return to schedule after each page, cycling through the list one at a time; `"next"` — play all pages in sequence before returning |

The schedule scroll is paused while a page is displayed and resumes from the same position on return. Leave `pages` as an empty array to disable rotation.

## Manual test

```bash
# Regenerate schedule.html from the existing last_report.pdf:
python3 update_schedule.py

# Or drop a PDF into incoming/ and let process_drop.py handle it:
cp /path/to/report.pdf incoming/
python3 process_drop.py
```

`process_drop.py` picks the newest PDF in `incoming/`, copies it to `last_report.pdf`, moves all processed files to `incoming/processed/`, then calls `update_schedule.py` to regenerate the HTML.

## Files

| File | Purpose |
|------|---------|
| `update_schedule.py` | Picks DB vs PDF source, HTML and JSON generation |
| `jobboss_db.py` | JobBoss DB source — connects, queries, shapes data for `generate_html()`/`generate_json()` |
| `public/schedule.json` | Same schedule data as JSON, for non-browser clients (gitignored, regenerated every run) |
| `process_drop.py` | Drop-dir handler — picks up PDFs from `incoming/` and regenerates the schedule |
| `auto_update.py` | Daily release check — updates this install's git checkout to the latest tagged release and restarts `server.py`, if there is one (see [Updating](#updating)) |
| `server.py` | HTTP server — serves `public/` and handles file-upload API (`/api/upload/*`, `/api/raw/*`) |
| `run_update.sh` | Cron wrapper (Linux) — loads `.env` and calls the script |
| `install.sh` | One-time server setup (Linux): deps, cron job, kiosk and HTTP server services |
| `install-client.sh` | Client kiosk installer — served pre-filled via `GET /install`; creates `shop-kiosk.service` on the client |
| `foreman-kiosk.service` | systemd service (server) — opens Chromium in kiosk mode pointing at `kiosk.html` |
| `foreman-server.service` | systemd service — runs `server.py` on port 8080 |
| `run_update.ps1` | Scheduled-task wrapper (Windows) — loads `.env` and calls the script |
| `install.ps1` | One-time server setup (Windows): deps, Task Scheduler jobs |
| `kiosk-launch.ps1` | Waits for the HTTP server to answer, then opens the browser in kiosk mode (Windows `ShopScheduleKiosk` task) |
| `dotenv.ps1` | `.env` parser/writer shared by `install.ps1`/`run_update.ps1`/`protect-db-password.ps1` |
| `protect-db-password.ps1` | DPAPI-encrypts `JOBBOSS_DB_PASS` in `.env` at rest (Windows, optional) |
| `public/install.html` | Web UI showing the copyable client install one-liner |
| `public/options.html` | Admin UI — page rotation config, uploads, and department color pickers |
| `public/kiosk.html` | Rotation shell — wraps the schedule and fades to configured pages |
| `pages.json.example` | Template for `public/pages.json` (the page rotation config) |
| `.env.example` | Credential template (copy to `.env` and fill in) |
| `incoming/` | Drop PDFs here; run `process_drop.py` to ingest them |
| `public/raw/` | Display PDFs uploaded via the web UI (gitignored) |

## Display

The generated `schedule.html` is a full-screen table grouped by work centre. It auto-scrolls continuously and polls for new content every 15 seconds, swapping in updates without a page reload. Overdue promised dates are highlighted in red.

A **light/dark mode toggle** (☀/☾) appears in the header of the schedule, kiosk, index, and options pages. The preference is stored in `localStorage` and shared across all pages on the same origin, so flipping it once applies everywhere.

PDFs uploaded via the Options → Upload section are displayed in the kiosk page-rotation overlay using a built-in PDF viewer (`pdf-viewer.html`) that renders pages as canvases and auto-scrolls from top to bottom over the configured display duration. Requires internet access to load PDF.js from cdnjs.

## Roku client

[`roku/`](roku/) — a native Roku (BrightScript/SceneGraph) port of this kiosk, in this same repo: point a Roku device at this project's server instead of running a Banana Pi with Chromium in kiosk mode. Polls the `/schedule.json` export (see above) and renders job number, customer, description, operation (with its own description as a second line), and current work center per job, grouped by work center with this kiosk's own department color scheme. See [`roku/README.md`](roku/README.md) for Roku-specific details.

Releases together with the rest of this project — pushing a `vMAJOR.MINOR.PATCH` tag builds and attaches the Roku sideload zip to that same GitHub Release (see `.claude/CLAUDE.md` Rule 4). Formerly a separate repo (`shop-schedule-roku`, now archived) — merged in with full commit history preserved so the two release under one version number instead of drifting independently.
