# HPC COP — High Performance Computing Compute Observability Platform

A one-stop observability dashboard for HPC environments. HPC COP collects compute, storage,
and software license usage data and presents it through a web GUI and command-line interface.
Everything is written in Perl.

## Features

- **Compute monitoring** — track CPU hours, memory, and job history per user, group, project,
  and queue across LSF and Slurm clusters
- **Storage monitoring** — du-based filesystem usage tracking per user and group
- **License monitoring** — real-time and historical FlexLM / FlexNet license checkout tracking
- **Multi-cluster** — all data is tagged by named cluster; dashboards show one or all clusters
- **Web GUI** — Mojolicious-based dashboard with LDAP authentication and Chart.js trend charts
- **CLI** — `hpc-cop` command for reporting and alert management directly from the terminal
- **Alerting** — configurable threshold alerts delivered via email and/or Slack webhook
- **Flexible storage** — SQLite for development and small deployments; MySQL for production

## Architecture

Scanners and the web application are developed independently and share only the database and
configuration layers.

```
LSF / Slurm / FlexLM / Filesystems
          |
  Standalone scanner scripts  (cron-scheduled)
    hpc-scan-compute.pl
    hpc-scan-storage.pl
    hpc-scan-licenses.pl
    hpc-maintenance.pl        (daily rollup + purge)
          |
      HpcCop::DB              (SQLite or MySQL via DBI)
          |
    ┌─────┴─────┐
  Web GUI      CLI
 Mojolicious  bin/hpc-cop
 + LDAP auth
```

## Requirements

- Perl 5.20+
- CPAN modules: `Mojolicious`, `DBI`, `DBD::SQLite` or `DBD::mysql`, `Net::LDAP`,
  `MIME::Lite`, `HTTP::Tiny` (core)
- LSF (`bacct`, `bjobs`) or Slurm (`sacct`, `squeue`) in `$PATH` for compute scanning
- `lmstat` in `$PATH` for license scanning

## Quick Start

```bash
# Install dependencies (cpanm)
cpanm --installdeps .

# Initialize the database
bin/hpc-cop-install --config etc/hpc-cop.conf --init-db

# Start the web server (development)
morbo script/hpc-cop-web

# Start the web server (production)
hypnotoad script/hpc-cop-web
```

## Scanner Cron Example

```cron
*/30 * * * *  hpc_cop  /opt/hpc-cop/bin/hpc-scan-compute.pl --cluster mycluster
*/10 * * * *  hpc_cop  /opt/hpc-cop/bin/hpc-scan-licenses.pl
0    1 * * *  hpc_cop  /opt/hpc-cop/bin/hpc-scan-storage.pl
0    2 * * *  hpc_cop  /opt/hpc-cop/bin/hpc-maintenance.pl
```

## CLI Usage

```bash
hpc-cop compute top --by user --days 30
hpc-cop compute report --user jsmith --days 7 --format csv
hpc-cop storage top --filesystem scratch --limit 20
hpc-cop license status --feature MATLAB
hpc-cop alert add --metric cpu_hours --entity-type user --entity jsmith \
                  --operator '>' --threshold 5000 --channel email
```

## Configuration

Copy `etc/hpc-cop.conf` and edit for your site. Key sections:

| Section | Purpose |
|---|---|
| `db_*` | Database connection (type, host, credentials) |
| `[cluster "name"]` | Scheduler type and binary paths per cluster |
| `[storage "name"]` | Filesystem paths to scan |
| `[license "name"]` | FlexLM server address and feature list |
| `ldap_*` | LDAP host, base DN, bind credentials |
| `alert_*` | SMTP and Slack webhook settings |
| `retention_*` | Raw and rollup data retention in days |

See `PLAN.md` for full architecture documentation and the implementation roadmap.

## Version

Current version: see `VERSION` file. This project uses [Semantic Versioning](https://semver.org).
