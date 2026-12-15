<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
# CMS scanner support scripts — architecture

**Folder:** `Security/VAPT/WA-SCAN/cms_scanner/scripts/`

**Authors:** INFRA AI OU (main author), with the help of Haxor AI OU and Yameveo.

The maintained support layer of the CMS scanner: the encrypted private worker,
the component runtime binding used by bundled tools, a pinned Ruby lockfile,
a narrow compatibility patch for VulnX and the data-driven installer helpers.
Inputs come from the workspace installer or from `/usr/bin/cmsscan`;
operators do not run these files directly.

## Technology

- Bash (worker wrapper, runtime binding) and POSIX `sh`.
- Python 3 (`ast`-based patch validator).
- Ruby Bundler lockfile for Fingerprinter.
- `shc` compiles the wrapper; the README notes that this packaging is
  obfuscation, not a security boundary.

## Contents

| File | Role |
| --- | --- |
| `cmsscan.wrapper` | Private worker run after the dispatcher crosses to `aiuser`: decrypts the installed runtime archive into a private temporary directory, starts the bundled `run_cms_scanner.sh`, returns the requested report, initializes and delegates the public `.cmsscan.*` progress and log pair and removes temporary data |
| `cms_component_runtime.sh` | Component-scoped Python runtime binding (fixed `aiuser` identity, CMS environment) sourced by bundled tool entrypoints such as CMSScan's `run.sh` and `setup.sh` and VulnX's `install.sh` |
| `patch_vulnx_detector.py` | Applies and validates the bounded HTTP hardening patch of the bundled VulnX detector |
| `fingerprinter.Gemfile.lock` | Pinned gem set for Fingerprinter's locked runtime (`FINGERPRINTER_LOCKFILE` in the installer) |
| `README.md` | Support-script inventory and progress boundary |

## Subfolders

| Folder | Summary |
| --- | --- |
| [`install/`](install/ARCHITECTURE.md) | The tool registry `tools.tsv`, its source-safe loader and the read-only source preparation gate; the `tools/` subfolder holds one `install_<id>` adapter per CMS tool. |

## Related documents

- [README](README.md): support-script inventory.
- [CMS scanner architecture](../ARCHITECTURE.md): the component and its
  runtime.
<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
