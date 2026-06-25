# Changelog

All notable changes to the SQL DBA Toolkit are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_Nothing yet._

## [1.1.2] - 2026-06-24

### Fixed

- **"Configure Servers" button on the SQL Monitor empty state did nothing.**
  It tried to show a non-existent "settings" panel; Settings is a dialog. It
  now opens the Settings dialog.
- **Save Settings did not take effect.** The Settings dialog wrote `.env` to a
  different location than the app read from (and to a read-only path once
  installed under Program Files). Settings now reads and writes `.env` in the
  per-user data directory, matching where the app loads it. Save failures are
  now reported instead of failing silently.
- **Logs panel showed nothing.** It read the log from beside its source file
  while logging wrote to the per-user data directory; it now reads the same
  file the logger writes.
- **Other runtime paths aligned to the per-user data directory** to prevent
  the same class of issue: server/tasks `.env` readers, the monitoring log
  workbook, session-state files, R002 exclusions, generated DACPAC output, and
  the standalone connection test. Bundled resources (scripts, icons) continue
  to load from the application directory.

## [1.1.1] - 2026-06-23

### Fixed

- **Crash on startup when installed under Program Files.** Logs,
  `operator.enc`, and `.env` were written/read beside the executable, which
  is read-only for normal users once installed, causing a `PermissionError`
  on launch. These now use a per-user writable location
  (`%LOCALAPPDATA%\SQLDBAToolkit`) when running as the installed exe; running
  from source is unchanged. `.env` is loaded from the data directory first,
  then beside the exe/source for backward compatibility.

## [1.1.0] - 2026-06-23

### Added

- **First-run Job Control setup** (`first_run_setup.py`) — when no
  `operator.enc` exists, the first Run Now / Abort prompts the user to set a
  master password and choose allowed actions and jobs, then creates the
  encrypted operator file. Removes the need for a separate admin setup step
  when self-installing.
- **Windows installer** — Inno Setup script (`SQLDBAToolkit.iss`) producing a
  single `SQLDBAToolkit-Setup.exe` wizard, plus an end-user installation guide
  (`INSTALL_GUIDE.md`) and a maintainer packaging checklist
  (`PACKAGING_CHECKLIST.md`).

### Fixed

- **Job Control authorization now enforces operator scope.** `allowed_actions`
  and `allowed_jobs` from the decrypted `operator.enc` are checked before a job
  is triggered; a correct master password no longer permits actions or jobs the
  operator profile did not grant. Authorization fails closed when no verified
  config is present.

### Security

- Removed the example password from `create_dacpac_user.sql`; the setup script
  now uses a placeholder the admin must replace.

## [1.0.0] - 2026-06-09

First release of the unified toolkit.

### Added

- **Unified launcher** (`main.py`) hosting four tools behind a single window,
  with top-bar **Guide**, **SQL Setup**, **Logs**, and **Settings**.
- **SQL Monitor** — real-time DMV monitoring of CPU, memory, deadlocks, and
  blocked sessions; MDF/LDF/TempDB/disk file-health panel; multi-server
  monitoring; Excel logging; optional Claude AI analysis; and scheduled
  nightly/weekly PDF reports with disk-usage forecasting.
- **DACPAC Generator** — schema extraction to a deployable `.dacpac` with seven
  pre-flight checks (login connectivity, VIEW DEFINITION, compatibility level,
  deprecated types, orphaned users, cross-DB dependencies, invalid objects),
  using SqlPackage.exe with a built-in Python fallback.
- **SQL Review** — DDL linting (rules R001/R002/R003), the NULL-audit
  pre-deploy workflow for NOT NULL migrations, Azure DevOps pull-request
  comments, and user-extensible custom rules with import/export.
- **Job Control** — view and trigger SQL Server Agent jobs, gated behind an
  AES-256 encrypted operator login (PBKDF2-HMAC-SHA256) with attempt lockout
  and audit logging.
- **In-app user guides** — one PDF guide per tool plus a toolkit overview,
  opened in their own in-app window (via PyMuPDF) with a Download button.
- **In-app SQL Setup** — placeholder, copy-paste login-creation scripts for the
  three least-privilege logins.
- **Least-privilege security model** — a separate, scoped SQL login per tool;
  credential files kept out of source control and out of the build.
- **Packaging** — single Windows executable via PyInstaller
  (`SQLDBAToolkit.spec`, `build.bat`), bundling the guides and assets and
  excluding all credential files.
- **Documentation** — project `README.md` and a full technical document.

### Security

- Credential and runtime files (`.env`, `dacpac.env`, `dacpac_servers.json`,
  `operator.enc`, session/alert files) are excluded from version control via
  `.gitignore` and are never embedded in the executable.

[Unreleased]: https://github.com/anudeepmanchala/SQL-DBA-Tool-Kit/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/anudeepmanchala/SQL-DBA-Tool-Kit/releases/tag/v1.0.0
