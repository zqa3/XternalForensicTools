# Xternal Tools
**Investigate. Understand. Verify.**

A modular Windows forensic investigation toolkit for authorized checks. Eight independently runnable modules, a shared logger and finding schema, and a dark purple desktop interface with a report viewer.

Xternal Tools is an independent project and is not an official ScreenShare product.

It reports what it finds. It never issues a verdict: OBSERVED, INCONCLUSIVE, UNAVAILABLE and NOT FOUND are observations, not guilt or innocence.

## Requirements
- Windows 11 or Windows 10. PowerShell 7 is recommended, but Windows PowerShell 5.1 (built into Windows 10) works; the tool switches to **compatibility mode** by itself (see `docs\COMPATIBILITY.md`).
- Administrator rights for BAM / DAM, Prefetch, the USN journal and the Security log.
- No other dependencies. To avoid installing anything on the machine being checked, unzip the portable PowerShell 7 into `tools\pwsh` and the `.cmd` launcher will use it.
- Internet only if you switch on the optional online mod check.

## Start
1. Unzip. If Windows marked the files as downloaded, run once: `Get-ChildItem -Recurse | Unblock-File`
2. Open PowerShell **as administrator**, run `powershell -ExecutionPolicy Bypass -File "<full path>\Start-XternalTools.ps1"` (drag the file into the window to get the path), or right-click `Start-XternalTools.cmd` > **Run as administrator**.
3. Read and acknowledge the scope screen, then run modules. Reports are saved in `reports\`.

## Without the interface
```
.\Start-XternalTools.ps1 -List
.\Start-XternalTools.ps1 -RunModule SystemInformation -AcknowledgeScope -Examiner "Name"
.\modules\Prefetch\Invoke-Prefetch.ps1                      # any module runs on its own
.\modules\UsnJournal\Invoke-UsnJournal.ps1 -DaysBack 3
.\modules\MinecraftInspector\Invoke-MinecraftInspector.ps1 -OnlineLookup -CurseForgeApiKey <key>
.\Start-XternalTools.ps1 -OpenReports                       # report viewer only
```

## Modules
| # | Module | Admin | What it does |
|---|---|---|---|
| 1 | System Information | no | Windows build and family, boot time, drives, key services |
| 2 | Profile Discovery | no | User profiles, SIDs, missing vs inaccessible |
| 3 | BAM / DAM | yes | Last execution times per user (layout expectations follow the Windows build) |
| 4 | Prefetch | yes | Prefetch settings and file inventory with SHA-256 |
| 5 | Event Logs | partly | Log clearing, startup/shutdown, time changes, service installs |
| 6 | Process Inspector | partly | Running processes with path, signature, hash |
| 7 | Minecraft Inspector | partly | Versions, mods (hashed), logs metadata, Java; optional check of mods against Modrinth / CurseForge |
| 8 | USN Journal | yes | NTFS change journal: recent creates, deletes and renames of program-like files, and journal coverage |

Each module folder has its own `README.md`. See also `docs\INVESTIGATION_HANDBOOK.md`, `docs\COMPATIBILITY.md`, `docs\FINDING_SCHEMA.md`, `docs\KNOWN_LIMITATIONS.md`, `docs\DEVELOPMENT.md`.

## Online mod check (optional, off by default)
Matches each mod jar against Modrinth (no key) and CurseForge (your own free API key) **by file hash only**. Nothing but hashes (and, for unmatched files, the mod id the file declares) leaves the computer; file names, paths and contents are never sent. A match shows the published project and version. No match is shown as NOT FOUND and is not treated as suspicious. Details: `modules\MinecraftInspector\README.md`.

## Status
Version 0.2.0, development build. Core, reports, USN parsing, fingerprinting and online-lookup logic are tested (with mocked web responses); the Windows collection paths, the live web calls, Windows 10 / PowerShell 5.1 behaviour and the interface still need their first run on Windows (checklist in `docs\DEVELOPMENT.md`).

## Theme
All colours live in `config\settings.json` (`theme`). The window reads them at start-up; nothing is hard-coded.
