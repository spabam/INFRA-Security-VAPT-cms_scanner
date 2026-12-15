<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
# CMS installer tool adapters — architecture

**Folder:** `Security/VAPT/WA-SCAN/cms_scanner/scripts/install/tools/`

**Authors:** INFRA AI OU (main author), with the help of Haxor AI OU and Yameveo.

One installer adapter per CMS tool. Sourcing an adapter only declares its
`install_<id>` function; it performs no work. `../registry.sh` loads exactly
the modules named in `../tools.tsv` (17 rows, each `<id>.sh` with hook
`install_<id>`), so a file that is not registered is never sourced.

## Technology

- Bash functions run by `../../../installer.sh` with its helpers (`BIN_DIR`,
  environment, download and verification functions) in scope.
- Ruby (WPScan, WPXF, joomlavs, Fingerprinter), Perl (JoomScan, VBScan) and
  the CMS Python environment for the other tools.

## Contents

| File | Role |
| --- | --- |
| `wpscan.sh`, `wpxf.sh`, `joomlavs.sh`, `fingerprinter.sh` | Ruby tool installation, wrappers and data policy (Fingerprinter clones its canonical upstream origin) |
| `joomscan.sh`, `vbscan.sh` | Perl tool installation |
| `cmsmap.sh`, `cmseek.sh`, `droopescan.sh`, `drupwn.sh`, `cmsscan.sh`, `vulnx.sh`, `wpseku.sh`, `wpforce.sh` | Python tool installation into the CMS environment, including compatibility repairs |
| `autowpscan.sh` | AutoWPScan installation from its canonical upstream origin and environment repair |
| `aem_detector.sh` | The AEM Detector and AEM Discoverer entrypoints of `aem-hacker` |
| `clusterd.sh` | Clusterd, an auxiliary tool installed and verified but not selected by the runner |

## Related documents

- [Installer helpers](../ARCHITECTURE.md): the registry that loads these
  adapters.
- [CMS scanner architecture](../../../ARCHITECTURE.md): the installation
  phases.
<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
