<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
# CMS scanner tests — architecture

**Folder:** `Security/VAPT/WA-SCAN/cms_scanner/tests/`

**Authors:** INFRA AI OU (main author), with the help of Haxor AI OU and Yameveo.

Regression tests of the CMS scanner's installer helpers, update and
compatibility policy, runtime identity, bounded patches, consolidated
reporting and progress contract. Most use mocks, private temporary copies and
local fixture services; the CMSScan production-launcher check also performs
CMSScan's ordinary WPScan metadata update, so it is not fully offline. They
run as `aiuser` with the CMS environment.

## Technology

- Bash harnesses that source the installer and replace external operations
  with local stubs.
- Python `unittest` modules that exercise the installed compatibility code,
  some with temporary local HTTP fixtures.

## Contents

| File | Role |
| --- | --- |
| `test_installer_helpers.sh` | Installer helper functions, ownership repair and refusal of foreign ownership and external hardlinks |
| `test_installer_update_policy.sh`, `test_installer_version_skip.sh`, `test_update_failure_propagation.py` | Update policy, version-aware skips and propagation of required update failures |
| `test_installer_fingerprinter_health.sh` | Fingerprinter locked-runtime health checks |
| `test_standalone_component_runtime.sh` | The component runtime binding of `../scripts/cms_component_runtime.sh` |
| `test_progress_contract.sh` | The 32-cell renderer and the private `.cmsscan.*` progress and log pair |
| `test_target_scheme_port_contract.sh` | An explicit scheme or port is kept; only bare targets are probed |
| `test_patch_vulnx_detector.py` | The bounded VulnX detector patch |
| `test_drupwn_banner_repair.py`, `test_wpseku_json_repair.py`, `test_aem_detector_adapter.py`, `test_clusterd_runtime_repair.py`, `test_autowpscan_environment_repair.py`, `test_humanfriendly_cli_repair.py` | Compatibility repairs of individual bundled tools against their actual code |
| `test_cmsscan_production_launcher.py` | Gunicorn start-up, CMSScan HTTP routes, SQLite and shutdown |
| `test_runner_logger_repair.py` | Runner log writer flushing and failure status with real CMSeeK reports |
| `.sast-suppressions` | Reviewed SAST false positives of the test suite |
| `README.md` | Coverage table and how to run the tests as `aiuser` |

## Related documents

- [README](README.md): coverage and run commands.
- [CMS scanner architecture](../ARCHITECTURE.md): the component under test.
<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
