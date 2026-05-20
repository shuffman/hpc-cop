# HPC COP — Requirements

This file is the canonical record of all project dependencies.
**When adding a new dependency, update this file and `hpc-cop.def` together.**

---

## Runtime Environment

| Item | Requirement |
|---|---|
| Container base | Rocky Linux 9 (or any RHEL 9-compatible OS) |
| Perl | 5.36+ (ships with Rocky 9) |

---

## System Packages (RPM)

| Package | Purpose |
|---|---|
| `perl` | Perl interpreter |
| `perl-devel` | Perl headers (needed to build XS modules) |
| `perl-App-cpanminus` | `cpanm` — CPAN module installer |
| `gcc` | C compiler for XS module builds |
| `make` | Build tool |
| `openssl-devel` | TLS support for Net::LDAP (IO::Socket::SSL) |
| `sqlite` | SQLite CLI (useful for debugging) |
| `sqlite-devel` | SQLite headers for DBD::SQLite |
| `mariadb-devel` | MySQL-compatible headers for DBD::mysql |
| `openldap-devel` | LDAP headers for Net::LDAP |

---

## Perl Modules

### Core (no installation required)

| Module | Used by |
|---|---|
| `HTTP::Tiny` | Slack webhook POSTs |
| `JSON::PP` | JSON encode/decode |
| `Getopt::Long` | CLI argument parsing |
| `File::Find` | Directory walking (storage scanner) |
| `POSIX` | Time/math functions |
| `Carp` | Error reporting |
| `Scalar::Util` | Type checking utilities |
| `List::Util` | List operations |
| `File::Path` | Directory creation |
| `File::Basename` | Path manipulation |

### Non-Core (installed via cpanm)

| Module | Min Version | Purpose |
|---|---|---|
| `Mojolicious` | 9.0 | Web framework and HTTP server |
| `DBI` | 1.643 | Database interface layer |
| `DBD::SQLite` | 1.72 | SQLite database driver |
| `DBD::mysql` | 4.050 | MySQL/MariaDB database driver |
| `Net::LDAP` | 0.68 | LDAP authentication |
| `IO::Socket::SSL` | 2.081 | TLS support for LDAP |
| `MIME::Lite` | 3.031 | Email alert delivery |
| `Config::IniFiles` | 3.000004 | INI-style config file parsing |
| `Parallel::ForkManager` | 2.02 | Parallel du scans in storage scanner |

### Development / Testing Only

| Module | Min Version | Purpose |
|---|---|---|
| `Test::More` | 1.302 | Unit test framework |
| `Test::MockObject` | 1.20200122 | Mocking for unit tests |
| `Test::Exception` | 0.43 | Test exception-throwing code |

---

## External Binaries (host system, not containerized)

These are accessed from the host via bind mounts or `--bind` flags and must exist
on the HPC nodes where scanners run.

| Binary | Source | Used by |
|---|---|---|
| `bjobs`, `bacct` | LSF | Compute scanner (LSF mode) |
| `squeue`, `sacct` | Slurm | Compute scanner (Slurm mode) |
| `lmstat` | FlexLM / FlexNet | License scanner |
| `du` | GNU coreutils | Storage scanner |

---

## Optional / Future

| Item | Notes |
|---|---|
| `DBD::MariaDB` | Drop-in replacement for `DBD::mysql`; better maintained — may replace it |
| `Crypt::SSLeay` | Alternative TLS backend for Net::LDAP (IO::Socket::SSL preferred) |
