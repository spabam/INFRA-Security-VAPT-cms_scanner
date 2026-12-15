<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
# Bundled CMS tools — architecture

**Folder:** `Security/VAPT/WA-SCAN/cms_scanner/tools/`

**Authors:** INFRA AI OU (main author), with the help of Haxor AI OU and Yameveo.

This folder holds the third-party open-source CMS scanners that the CMS
scanner runs, bundled so they run from one place. They were written by their
own authors; the copies here may be modified (mostly an added copyright
comment, plus small integration changes) and keep their upstream licence files
unchanged. The installer refers to each tool folder by name; nothing iterates
over this folder.

## Contents

| File | Role |
| --- | --- |
| `THIRD_PARTY.md` | For each tool: upstream repository, base commit, licence, number of files that differ from upstream, the files changed beyond comments, and licence notes (Fingerprinter is CC BY-NC 4.0, non-commercial only) |
| `.sast-suppressions` | Reviewed SAST findings in the bundled upstream code, one line per tool and rule; they are reported, not fixed, because the code is third-party |

## Subfolders

| Folder | Summary |
| --- | --- |
| `AutoWPScan/`, `CMSScan/`, `CMSeeK/`, `CMSmap/`, `WPForce/`, `WPSeku/`, `aem-hacker/`, `clusterd/`, `drupwn/`, `vulnx/` | Python CMS scanners (Apache-2.0, GPL-3.0, BSD-2-Clause or MIT). No ARCHITECTURE.md: third-party code kept as published upstream. |
| `fingerprinter/`, `joomlavs/` | Ruby scanners with their Gemfiles (CC BY-NC 4.0 and GPL-3.0). No ARCHITECTURE.md: third-party code kept as published upstream. |
| `joomscan/`, `vbscan/` | OWASP Perl scanners for Joomla and vBulletin (GPL-3.0). No ARCHITECTURE.md: third-party code kept as published upstream. |
| `.compat/` | Pristine upstream snapshots (`upstream/`) that the installer compares against, and the derived runtime copies (`*-src/`, `wpforce.py`) for tools that need compatibility changes. No ARCHITECTURE.md: third-party sources. |

## Related documents

- [THIRD_PARTY](THIRD_PARTY.md): provenance and licences of every tool.
- [CMS scanner architecture](../ARCHITECTURE.md): how the tools are installed
  and selected.
<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
