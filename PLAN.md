# HPC COP — High Performance Computing Compute Observability Platform
## Architecture & Implementation Plan

---

## 1. Overview

HPC COP is a one-stop observability dashboard for HPC environments. It collects compute,
storage, and license usage data, stores it in a relational database, and exposes it through
both a web GUI and a command-line interface. Everything is written in Perl.

**Key constraints and decisions:**

| Concern | Decision |
|---|---|
| Language | Perl (entirely) |
| Schedulers | LSF and Slurm (both supported, auto-detected per cluster) |
| Database | SQLite (dev/small) or MySQL (production) — switchable via config |
| License manager | FlexLM / FlexNet (`lmstat`) |
| Storage scanning | `du`-based directory walks |
| Web framework | Mojolicious |
| Scheduling | Cron + standalone scanner scripts |
| Authentication | LDAP / Active Directory |
| Multi-cluster | Yes — all data is tagged with a named cluster |
| Alerting | Email (SMTP) and Slack (incoming webhook) |
| Retention | 90 days raw, 1 year rolled-up aggregates |

---

## 2. High-Level Component Map

```
┌─────────────────────────────────────────────────────────┐
│                    HPC Environment                       │
│  LSF / Slurm   FlexLM servers   Filesystems (/scratch)  │
└──────┬──────────────┬─────────────────┬─────────────────┘
       │              │                 │
┌──────▼──────┐ ┌─────▼──────┐ ┌───────▼──────┐
│ hpc-scan-   │ │ hpc-scan-  │ │ hpc-scan-    │   (cron-driven)
│ compute.pl  │ │ licenses.pl│ │ storage.pl   │
└──────┬──────┘ └─────┬──────┘ └───────┬──────┘
       └──────────────┴─────────────────┘
                       │
              ┌────────▼────────┐
              │  HpcCop::DB     │  SQLite or MySQL
              │  (DBI wrapper)  │
              └────────┬────────┘
                       │
          ┌────────────┴────────────┐
          │                         │
   ┌──────▼──────┐         ┌────────▼────────┐
   │  Web GUI    │         │   hpc-cop CLI   │
   │ Mojolicious │         │  (bin/hpc-cop)  │
   │  + LDAP auth│         └─────────────────┘
   └─────────────┘
```

---

## 3. Directory Structure

```
hpc-cop/
├── bin/
│   ├── hpc-cop                    # CLI entry point
│   ├── hpc-scan-compute.pl        # Compute scanner (LSF or Slurm)
│   ├── hpc-scan-storage.pl        # du-based storage scanner
│   ├── hpc-scan-licenses.pl       # FlexLM license scanner
│   └── hpc-maintenance.pl         # Data rollup + purge
├── lib/
│   └── HpcCop/
│       ├── Config.pm              # INI-style config parser + accessor
│       ├── DB.pm                  # Factory: returns SQLite or MySQL handle
│       ├── DB/
│       │   ├── SQLite.pm          # SQLite-specific DBI setup
│       │   └── MySQL.pm           # MySQL-specific DBI setup
│       ├── Scanner/
│       │   ├── Base.pm            # Common scanner logic (lock, log, alert check)
│       │   ├── Compute/
│       │   │   ├── LSF.pm         # bjobs / bacct parsing
│       │   │   └── Slurm.pm       # squeue / sacct parsing
│       │   ├── Storage/
│       │   │   └── Du.pm          # du -sb per-user/group directory walk
│       │   └── License/
│       │       └── FlexLM.pm      # lmstat -a parsing
│       ├── Auth/
│       │   └── LDAP.pm            # Net::LDAP bind + group membership
│       ├── Alert/
│       │   ├── Base.pm            # Rule evaluation engine
│       │   ├── Email.pm           # MIME::Lite SMTP sender
│       │   └── Slack.pm           # HTTP::Tiny webhook POST
│       └── Web/
│           └── App.pm             # Mojolicious::Lite routes
├── script/
│   └── hpc-cop-web                # Mojolicious startup script (hypnotoad/morbo)
├── web/
│   ├── templates/
│   │   ├── layouts/
│   │   │   └── main.html.ep       # Nav, sidebar, auth wrapper
│   │   ├── dashboard/
│   │   │   └── index.html.ep
│   │   ├── compute/
│   │   │   ├── index.html.ep      # Usage summary + trend charts
│   │   │   └── jobs.html.ep       # Job history table with filters
│   │   ├── storage/
│   │   │   └── index.html.ep
│   │   ├── licenses/
│   │   │   ├── index.html.ep      # Live + historical
│   │   │   └── detail.html.ep     # Per-feature breakdown
│   │   └── admin/
│   │       ├── alerts.html.ep
│   │       └── scanners.html.ep
│   └── public/
│       ├── css/
│       │   └── hpc-cop.css
│       └── js/
│           └── charts.js          # Chart.js wrappers
├── etc/
│   └── hpc-cop.conf               # Main config (see §5)
├── sql/
│   ├── schema-sqlite.sql
│   └── schema-mysql.sql
├── t/
│   └── *.t
└── PLAN.md
```

---

## 4. Database Schema

All tables include a `created_at` / `scanned_at` timestamp. All foreign keys use integer IDs.

### Reference Tables

```sql
clusters        (id, name, description, scheduler_type, active)
users           (id, username, full_name, email, department)
groups          (id, name, description)
projects        (id, name, description, organization)
user_groups     (user_id, group_id)          -- many-to-many
user_projects   (user_id, project_id)
```

### Compute

```sql
-- Raw job records (written by scanner)
compute_jobs (
    id, cluster_id, scheduler_job_id,
    user_id, group_id, project_id,
    queue, submit_time, start_time, end_time,
    cpu_cores, cpu_hours, memory_gb_hours,
    exit_status, scanned_at
)

-- Rolled-up aggregates (written by hpc-maintenance.pl)
compute_usage (
    id, cluster_id, user_id, group_id, project_id,
    period_type  ENUM('hour','day','month'),
    period_start,
    cpu_hours, memory_gb_hours, job_count
)
```

### Storage

```sql
-- Raw du scan snapshots
storage_scans (
    id, filesystem, scan_path,
    user_id, group_id,
    size_bytes, file_count, scanned_at
)

-- Rolled-up aggregates
storage_usage (
    id, filesystem,
    user_id, group_id,
    period_type, period_start,
    size_bytes, file_count
)
```

### Licenses

```sql
-- Raw lmstat snapshots (one row per feature per scan)
license_scans (
    id, server, vendor_daemon, feature,
    total_licenses, in_use,
    users_json,     -- JSON blob: [{user, host, count, checkout_time}, ...]
    scanned_at
)

-- Rolled-up per-user license-hours
license_usage (
    id, server, feature, user_id,
    period_type, period_start,
    license_hours, peak_concurrent
)
```

### Alerting

```sql
alert_rules (
    id, name, enabled,
    metric_type  ENUM('cpu_hours','storage_bytes','license_count'),
    entity_type  ENUM('user','group','project','cluster'),
    entity_id,
    operator     ENUM('>','>=','<','<='),
    threshold,
    window_hours,
    channel      ENUM('email','slack','both'),
    channel_target  -- email address or webhook URL override
)

alerts_sent (
    id, rule_id, fired_at,
    current_value, message
)
```

### Housekeeping

```sql
scanner_runs (
    id, scanner_type, cluster_id,
    started_at, finished_at, status, rows_inserted, error_message
)
```

---

## 5. Configuration File (`etc/hpc-cop.conf`)

INI-style, parsed by `HpcCop::Config`. Supports multiple `[cluster]`, `[storage]`,
and `[license]` stanzas.

```ini
# -- Database --
db_type = mysql          # sqlite | mysql
db_file = /var/lib/hpc-cop/hpc-cop.db   # sqlite only
db_host = db.example.com
db_port = 3306
db_name = hpc_cop
db_user = hpc_cop
db_pass = secret

# -- Web --
web_listen  = http://0.0.0.0:8080
session_key = changeme_random_string
web_title   = HPC COP

# -- LDAP --
ldap_host     = ldap.example.com
ldap_port     = 389
ldap_base     = dc=example,dc=com
ldap_bind_dn  = cn=hpc-cop,dc=example,dc=com
ldap_bind_pass = secret
ldap_user_filter = (uid=%s)
ldap_admin_group = cn=hpc-admins,ou=groups,dc=example,dc=com

# -- Alerting --
alert_email_from   = hpc-cop@example.com
alert_email_smtp   = smtp.example.com
alert_email_port   = 25
alert_slack_webhook = https://hooks.slack.com/services/XXX/YYY/ZZZ

# -- Retention --
retention_raw_days    = 90
retention_rollup_days = 365

# -- Cluster: mycluster --
[cluster "mycluster"]
scheduler     = lsf           # lsf | slurm
lsf_bindir    = /opt/lsf/bin
slurm_bindir  = /usr/bin
description   = Primary HPC cluster

# -- Storage filesystems --
[storage "scratch"]
path          = /scratch
scan_by_user  = 1
scan_by_group = 1
cluster       = mycluster

[storage "home"]
path          = /home
scan_by_user  = 1
scan_by_group = 0

# -- License servers --
[license "matlab"]
server        = 27000@license1.example.com
lmstat_bin    = /opt/flexlm/bin/lmstat
features      = MATLAB,Signal_Toolbox,Statistics_Toolbox

[license "ansys"]
server        = 1055@license2.example.com
features      = ANSYS,CFX
```

---

## 6. Scanner Design

Each scanner (`bin/hpc-scan-*.pl`) follows the same lifecycle via `HpcCop::Scanner::Base`:

1. Parse CLI args (`--cluster`, `--dry-run`, `--verbose`)
2. Load config, connect to DB
3. Acquire a file-based lock (prevent overlapping runs)
4. Write a `scanner_runs` start record
5. Collect data from the system
6. Insert raw rows into DB (batched `INSERT`)
7. Evaluate alert rules against new data; fire alerts if triggered
8. Update `scanner_runs` with finish status and row count
9. Release lock

### Compute Scanner (`hpc-scan-compute.pl`)

- Detects scheduler from cluster config, delegates to `HpcCop::Scanner::Compute::LSF`
  or `::Slurm`
- **LSF**: runs `bacct -l -u all` (historical) + `bjobs -u all -noheader` (running)
- **Slurm**: runs `sacct --allusers --format=...` (historical) + `squeue` (running)
- Parses output into normalized job records
- Resolves user/group names to DB IDs (inserts new users/groups on first sight)

### Storage Scanner (`hpc-scan-storage.pl`)

- For each `[storage]` stanza, iterates subdirectories under `path`
- Runs `du -sb <dir>` per entry (parallelized with `fork` or `Parallel::ForkManager`)
- Associates directory name with a username or group name
- Inserts one `storage_scans` row per user/group per filesystem per run

### License Scanner (`hpc-scan-licenses.pl`)

- For each `[license]` stanza, runs `lmstat -a -c <server>`
- Parses feature blocks: total, in-use, checkout list
- Stores raw JSON of current checkouts per feature
- Runs every 5–15 minutes (higher frequency than compute/storage)

### Maintenance Script (`hpc-maintenance.pl`)

- Run daily via cron
- **Rollup**: aggregates raw rows older than 24 hours into `*_usage` tables
  (hour → day → month buckets)
- **Purge**: deletes raw rows older than `retention_raw_days`
- **Purge rolled**: deletes rolled rows older than `retention_rollup_days`

---

## 7. Web GUI (Mojolicious)

`HpcCop::Web::App` is a `Mojolicious::Lite` application loaded by `script/hpc-cop-web`.
Production: run under `hypnotoad`. Development: `morbo`.

### Routes

```
GET  /                        → redirect to /dashboard
GET  /login                   → login form
POST /login                   → LDAP bind; set session
GET  /logout

GET  /dashboard               → summary cards + sparklines

GET  /compute                 → usage by user/group/project, date range picker
GET  /compute/jobs            → paginated job history table, filterable
GET  /compute/user/:name      → per-user deep-dive
GET  /compute/group/:name     → per-group deep-dive

GET  /storage                 → usage by filesystem, top consumers
GET  /storage/user/:name
GET  /storage/group/:name

GET  /licenses                → live + historical per feature
GET  /licenses/:feature       → per-feature detail, current checkout list

GET  /admin/alerts            → list/create/delete alert rules
POST /admin/alerts
DELETE /admin/alerts/:id

GET  /admin/scanners          → last run times, row counts, error log

GET  /api/compute             → JSON endpoint (same filters as GUI)
GET  /api/storage
GET  /api/licenses
```

### Frontend

- Server-rendered Mojolicious EP templates (no SPA framework)
- **Chart.js** for trend charts (CDN or bundled)
- Minimal custom CSS; Bootstrap 5 for layout
- All filter state passed as query parameters (deep-linkable URLs)

### Auth Middleware

`HpcCop::Auth::LDAP` is a Mojolicious helper:
- On `POST /login`: bind with supplied credentials via `Net::LDAP`
- On success: store username + admin flag in encrypted cookie session
- Mojolicious `under` hook guards all non-login routes
- Admin routes additionally check group membership against `ldap_admin_group`

---

## 8. CLI Tool (`bin/hpc-cop`)

A single dispatcher script; subcommands map to `HpcCop::CLI::*` modules.

```
hpc-cop compute report  [--user U] [--group G] [--project P]
                        [--cluster C] [--days N] [--format text|csv|json]
hpc-cop compute top     [--by user|group|project] [--limit N] [--days N]
hpc-cop compute jobs    [--user U] [--queue Q] [--since DATE] [--until DATE]

hpc-cop storage report  [--filesystem F] [--user U] [--group G]
hpc-cop storage top     [--filesystem F] [--limit N]

hpc-cop license status  [--server S] [--feature F]
hpc-cop license top     [--feature F] [--days N]

hpc-cop alert list
hpc-cop alert add       --metric <m> --entity-type <t> --entity <e>
                        --operator <op> --threshold <v>
                        --channel email|slack|both [--target ADDR]
hpc-cop alert delete    --id N

hpc-cop maintenance     [--dry-run]
```

The CLI connects directly to the DB (not via the web API) for simplicity.

---

## 9. Perl Module Dependencies

| Module | Purpose |
|---|---|
| `DBI` | Database interface |
| `DBD::SQLite` | SQLite driver |
| `DBD::mysql` | MySQL driver |
| `Mojolicious` | Web framework |
| `Net::LDAP` | LDAP authentication |
| `MIME::Lite` | Email alerts |
| `HTTP::Tiny` | Slack webhook POST |
| `JSON::PP` (core) | JSON encode/decode |
| `Config::IniFiles` or hand-rolled | INI config parsing |
| `Getopt::Long` (core) | CLI argument parsing |
| `File::Find` (core) | Directory walking for du |
| `POSIX` (core) | Time functions |

All non-core modules are standard CPAN packages available on any HPC system.
`Parallel::ForkManager` is optional (used by storage scanner for parallel du).

---

## 10. Implementation Phases

### Phase 1 — Foundation
- [ ] DB schema SQL files (SQLite + MySQL)
- [ ] `HpcCop::Config` — config file parser
- [ ] `HpcCop::DB` — DBI factory + common query helpers
- [ ] `HpcCop::Scanner::Base` — lock, log, alert stub
- [ ] Basic `hpc-scan-compute.pl` (LSF only)
- [ ] Minimal Mojolicious app: login + one dashboard page (read-only)

### Phase 2 — Full Scanners
- [ ] `HpcCop::Scanner::Compute::Slurm`
- [ ] `HpcCop::Scanner::Storage::Du`
- [ ] `HpcCop::Scanner::License::FlexLM`
- [ ] `hpc-maintenance.pl` (rollup + purge)

### Phase 3 — Web GUI
- [ ] LDAP auth (`HpcCop::Auth::LDAP`)
- [ ] All route handlers
- [ ] All EP templates
- [ ] Chart.js integration

### Phase 4 — CLI + Alerting
- [ ] `bin/hpc-cop` dispatcher + subcommand modules
- [ ] `HpcCop::Alert::Base` — rule evaluation
- [ ] `HpcCop::Alert::Email` and `::Slack`
- [ ] Wire alerts into scanner loop

### Phase 5 — Polish & Packaging
- [ ] Multi-cluster support validation (end-to-end)
- [ ] CSV / JSON export from web and CLI
- [ ] `hpc-cop-install.pl` — schema init + config template generator
- [ ] Cron snippet examples in `etc/`
- [ ] `t/` unit tests for parsers and DB layer
- [ ] `README.md` and operator guide

---

## 11. Cron Schedule (Example)

```cron
# Compute — every 30 minutes
*/30 * * * * hpc_cop /opt/hpc-cop/bin/hpc-scan-compute.pl --cluster mycluster

# Storage — once per day at 1 AM
0 1 * * * hpc_cop /opt/hpc-cop/bin/hpc-scan-storage.pl

# Licenses — every 10 minutes
*/10 * * * * hpc_cop /opt/hpc-cop/bin/hpc-scan-licenses.pl

# Maintenance (rollup + purge) — daily at 2 AM
0 2 * * * hpc_cop /opt/hpc-cop/bin/hpc-maintenance.pl
```

---

## 12. Design Principles

- **Scanner/web independence**: scanners never import web modules; web never imports
  scanner modules. They share only `HpcCop::DB` and `HpcCop::Config`.
- **Schema portability**: all SQL is tested against both SQLite and MySQL dialects.
  No DB-specific features (no stored procedures, no JSON column type — use TEXT for JSON blobs).
- **Idempotent scans**: scanners record `scheduler_job_id` + `cluster_id` as a unique key;
  re-running a scanner does not duplicate jobs.
- **No ORM**: plain DBI with parameterized queries throughout. Keeps the dependency list
  minimal and behavior transparent.
- **Fail-safe alerting**: alert failures (SMTP down, Slack 5xx) are logged but never
  crash the scanner.
