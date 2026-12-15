<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
# CMS installer helpers — architecture

**Folder:** `Security/VAPT/WA-SCAN/cms_scanner/scripts/install/`

**Authors:** INFRA AI OU (main author), with the help of Haxor AI OU and Yameveo.

The data-driven part of the CMS installer: a registry of the 17 tool
installers, a source-safe loader for it and a read-only preparation gate. The
registry is data, never evaluated as code; only registered first-party
adapters next to it are sourced.

## Technology

- Bash libraries sourced by `../../installer.sh`.
- Tab-separated registry (`tools.tsv`).

## Contents

| File | Role |
| --- | --- |
| `tools.tsv` | Registry: `id`, adapter module, install hook, environment (`ruby`, `perl` or `cms-python`), role (`required` or `auxiliary-required`) and data policy (`none`, `bounded-required`, `opt-in-required`) |
| `registry.sh` | Validates every registry row (name pattern, module `<id>.sh`, hook `install_<id>`, allowed values, no duplicates), sources the adapters and runs each hook with per-tool installer events and outcomes |
| `prepare.sh` | Read-only gate (`--check-sources`): syntax-checks the installer, the loader and every adapter, requires exactly 17 registered tools and rejects retired upstream origins |

## Subfolders

| Folder | Summary |
| --- | --- |
| [`tools/`](tools/ARCHITECTURE.md) | One `install_<id>` adapter per CMS tool (Ruby, Perl and CMS-Python installations, launchers, data policy and compatibility repairs), loaded only through the registry. |

## Related documents

- [CMS scanner architecture](../../ARCHITECTURE.md): the installation
  phases that use this registry.
<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
