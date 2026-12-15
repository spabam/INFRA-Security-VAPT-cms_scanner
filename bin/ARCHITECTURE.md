<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
# CMS compatibility launchers — architecture

**Folder:** `Security/VAPT/WA-SCAN/cms_scanner/bin/`

**Authors:** INFRA AI OU (main author), with the help of Haxor AI OU and Yameveo.

Project-maintained shell launchers, generated or refreshed by
`../installer.sh`, that give each bundled CMS tool a stable private command.
Each launcher refuses to run unless it is `aiuser` inside a dispatched CMS
scan (exit 77), then points the tool at the interpreter, gem and state paths
the installer prepared. The runner puts this folder first on `PATH`; these
files are not operator interfaces.

## Technology

- Bash launchers for Python tools (CMS environment at
  `/home/aiuser/.local/share/vantage/cms_scanner/venv`), Ruby tools (user gems
  and Bundler) and Perl tools.
- Gunicorn for the optional CMSScan web interface (`cmsscan-server`).

## Contents

| File | Role |
| --- | --- |
| `wpscan`, `wpxf`, `joomlavs`, `fingerprinter` | Ruby tools |
| `joomscan`, `vbscan` | Perl tools (OWASP JoomScan, OWASP VBScan) |
| `cmsmap`, `cmseek`, `droopescan`, `drupwn`, `vulnx`, `wpseku`, `wpforce` | Python tools run with the CMS environment |
| `aem-hacker`, `aem-discoverer` | The two Adobe Experience Manager entrypoints of the `aem-hacker` project |
| `clusterd` | Auxiliary application-server fingerprinting; installed and verified but not selected by the CMS runner |
| `cmsscan-python` | The CMS component interpreter |
| `cmsscan-server` | Serves the optional CMSScan browser interface through Gunicorn on `127.0.0.1:5000` by default (`--bind` selects another local address) |
| `README.md` | Launcher contract and progress ownership |

## Related documents

- [README](README.md): launcher contract.
- [CMS scanner architecture](../ARCHITECTURE.md): how the runner uses the
  launchers.
<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
