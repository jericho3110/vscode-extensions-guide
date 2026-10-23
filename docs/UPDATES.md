# Checking for updates: VS Code, extensions, and the rest of the PC

How to see what's out of date **without changing anything**, then update on
purpose. Read-only first, so you can look at the list before anything installs.

## Contents
1. [VS Code itself](#1-vs-code-itself)
2. [Extensions](#2-extensions)
3. [Everything else: winget](#3-everything-else-winget)
4. [What to update first](#4-what-to-update-first)
5. [Log](#5-log)
6. [Exercises](#6-exercises)
- [References](#references)

## 1. VS Code itself

```bash
code --version
curl -s https://update.code.visualstudio.com/api/releases/stable
```

| Command | What it does |
| --- | --- |
| `code --version` | prints three lines: the version, the commit it was built from, and the CPU architecture |
| `curl -s <url>` | fetches a URL; `-s` (silent) hides the progress bar |
| `.../api/releases/stable` | the update server's list of stable versions, newest first (`["1.143.1","1.143.0",...]`) |

If the first item matches your version, you're current. In the editor:
**Help > Check for Updates**. VS Code updates itself by default (`update.mode`).

## 2. Extensions

**In the editor:** type `@updates` in the Extensions view search box. It shows
only the extensions that have a newer version.

**From the terminal:**

```bash
python main.py list            # what you have: id@version
code --update-extensions       # update them all now (this changes things)
code --install-extension <id> --force   # update just one
```

`code` itself has no command that only *lists* outdated extensions. To compare
without updating, a script can ask the Marketplace for each id's latest
version, the same query the editor sends. That API
(`marketplace.visualstudio.com/_apis/public/gallery/extensionquery`) is
**not officially documented**, so this tool doesn't depend on it. The check
in the [log](#5-log) used it once by hand, skipping pre-release versions and
builds for other platforms.

Things that won't show up as updates:

- **VSIX installs** such as Teto Buddy aren't on the Marketplace, so nothing
  can find a newer version. Rebuild and reinstall them yourself.
- VS Code updates extensions on its own, but only after
  `extensions.autoUpdateDelay` passes ([INSTALLING.md](INSTALLING.md#8-updating-and-removing)),
  so a release a few hours old is normal to see as "behind".

## 3. Everything else: winget

[winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/) is
Windows' own package manager. Listing upgrades is read-only:

```powershell
winget upgrade --include-unknown --accept-source-agreements
```

| Part | Meaning |
| --- | --- |
| `winget upgrade` (no id) | **lists** packages with a newer version; it installs nothing |
| `--include-unknown` | also lists apps whose installed version winget can't read (shown as `Unknown`) |
| `--accept-source-agreements` | accepts the package source's terms so the command doesn't stop to ask |
| `winget upgrade --id <Id>` | upgrades one package (this changes things) |
| `winget upgrade --all` | upgrades everything; avoid it unless you've read the list |
| `winget pin add --id <Id>` | holds a package at its version so `--all` skips it |

winget only knows about apps it can match to its catalogue. Apps with their
own updater (browsers, Steam, games) may update themselves anyway.

## 4. What to update first

| Priority | Kind | Why |
| --- | --- | --- |
| 1 | browsers, Git, SSH/GPG tools, anything that opens files or links from the internet | security fixes matter most where untrusted data comes in |
| 2 | patch releases of language runtimes (Python 3.14.0 → 3.14.x, Node LTS) | bug and security fixes, no breaking changes by design |
| 3 | dev tools (gh, uv, LLVM, .NET SDK patch) | low risk; check the changelog for minor bumps |
| careful | **major** versions of tools your scripts drive (e.g. 7.x → 8.x) | APIs and UIs change; update when you have time to re-test the automation |

Close VS Code before upgrading Git, Python or Node, so nothing has the old
files open, and reopen terminals afterwards so `PATH` picks up the new versions.

## 5. Log

Each check, newest first. Only VS Code and extensions are recorded here. This
repo is public, and a full list of installed programs would show what this
machine runs, so only the counts are written down.

### 2026-10-23

- **VS Code** 1.143.1: current.
- **Extensions:** 37 installed, 34 current, 2 with updates, 1 not on the Marketplace:

  | Extension | Installed | Latest |
  | --- | --- | --- |
  | `anthropic.claude-code` | 2.1.308 | 2.1.309 |
  | `charliermarsh.ruff` | 2026.88.0 | 2026.90.0 |
  | `jericho3110.teto-buddy` | 0.1.1 | VSIX, not on the Marketplace |

- **winget:** 28 programs with upgrades. Most were patch or minor releases.
  Three were major: an automation tool (7.x → 8.x), a messaging app and a
  Windows game-input component.
- **Applied:** both extensions (`code --install-extension <id> --force`) and
  25 winget upgrades one id at a time (`--exact --silent
  --accept-package-agreements --disable-interactivity`). What didn't go
  through, and what each winget message means:

  | Message | Cause | What to do |
  | --- | --- | --- |
  | "The installer will request to run as administrator ... You cancelled the installation." | needs a UAC prompt, and nobody was there to click Yes (3 packages) | run `winget upgrade --id <Id>` while at the PC |
  | "the install technology is different from the current version installed" | installed as e.g. MSI, the new release is EXE/MSIX (2 packages) | uninstall, then `winget install`; a browser can just update itself from its About page |
  | "No available upgrade found" on the retry | the first run had already finished it | nothing |

  Skipped on purpose: the three major upgrades. A tool that scripts drive
  should be upgraded while someone can re-test those scripts.

## 6. Exercises

1. Run `winget upgrade` and sort the list using the table in section 4. Which
   rows are *major* version jumps?
2. Type `@updates` in the Extensions view. Does it match `python main.py list`
   compared with each Marketplace page?
3. Pin one package with `winget pin add`, run `winget upgrade`, then
   `winget pin remove` it. What changed in the list?

**Self-check:** why is `winget upgrade` with no id safe to run, but
`winget upgrade --all` not?

## References

### 1. VS Code itself
- VS Code: [Updates](https://code.visualstudio.com/docs/supporting/faq#_how-do-i-opt-out-of-vs-code-auto-updates) ✔ (`update.mode`), [Command line interface](https://code.visualstudio.com/docs/configure/command-line) ✔ (`--version`)
- [curl man page](https://curl.se/docs/manpage.html) (`-s`)

### 2. Extensions
- VS Code: [Extension Marketplace](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace) ✔ (`@updates`, auto-update, `--update-extensions`)
- `code --help`, VS Code 1.143, run locally ✔ (`--update-extensions`, `--install-extension --force`)

### 3. Everything else: winget
- Microsoft Learn: [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/), [upgrade command](https://learn.microsoft.com/en-us/windows/package-manager/winget/upgrade) ✔, [pin command](https://learn.microsoft.com/en-us/windows/package-manager/winget/pinning)

### 4. What to update first
- [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) (what major / minor / patch promise)
- [OWASP Top 10: Vulnerable and Outdated Components](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/)
- Python: [Status of Python versions](https://devguide.python.org/versions/) (bugfix releases)

### Further learning
- [winget-pkgs](https://github.com/microsoft/winget-pkgs): the catalogue winget reads, as plain YAML manifests
