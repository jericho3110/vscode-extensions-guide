# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions: [SemVer](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- `python main.py check` printed SKIPPED and still passed when a tool (`ruff`, `devtools`) was not on PATH, so the security scan and link check could be left out without notice (found 2026-11-24). A missing tool is now a failing step. `devtools` runs as a module on the python beside it, because Windows application control blocks `devtools.exe` on this laptop.

## 2026-10-26

### Added
- INSTALLED_BY_CLAUDE §4: Serial Monitor (Microsoft) for the ESP32 project, why ESP-IDF waits, and that every extension was already current.

## [0.4.0] - 2026-10-23

### Added
- `docs/UPDATES.md`: read-only update checks for VS Code (`code --version` + the update server), extensions (`@updates`, `code --update-extensions`) and other programs (`winget upgrade`, every flag explained), what to update first, and a dated log. The first check found 2 extension updates (Claude Code, Ruff) and 28 winget upgrades. The program list itself is kept out of this public repo.

### Changed
- TOP_EXTENSIONS: installed versions refreshed for 13 extensions (e.g. YAML 1.25.0 → 2.0.0, Claude Code 2.1.296 → 2.1.308).

## [0.3.0] - 2026-10-11

### Added
- TOP_EXTENSIONS: PowerShell `ms-vscode.powershell` (by language, and under installed); Teto Buddy `jericho3110.teto-buddy`, the workspace's own extension, installed from a `.vsix`. Installed count now 37.

### Changed
- Installed versions refreshed from `code --list-extensions --show-versions`: Claude Code 2.1.296, YAML 1.25.0.

## [0.2.0] - 2026-10-10

### Added
- `docs/INSTALLED_BY_CLAUDE.md`: each extension Claude Code installed, with version, publisher, reason and the project that needs it; plus the anime and fun additions (Doki Theme, VS Code Pets, Material Icon Theme), their safety notes and how to turn them on.

### Fixed
- TOP_EXTENSIONS said 33 extensions were installed; it was 32 (a miscount). Now 35.

## [0.1.0] - 2026-10-10

### Added
- Guide: the top 10 extensions for a multi-language workspace, picks by language and by job, the 33 installed on this machine, and ones to skip. Each links to its Marketplace page and its source or docs.
- How extensions work (manifest, activation, extension host, LSP, DAP, disk layout) and every way to install them (editor, CLI flags, Python, PowerShell, bash, Node, recommendations, profiles, VSIX).
- `extensions.py` + `main.py`: list, export, and install from a `.txt` or `.vscode/extensions.json` list, with a plan and a [y/N] prompt. 11 tests.

### Security
- On Windows, `code` is a `.cmd` batch file, so `cmd.exe` would act on `&` or `|` in an id. Every id is checked against a strict `publisher.name[@version]` pattern first. Pinned by `test_rejects_anything_cmd_exe_could_interpret`.
