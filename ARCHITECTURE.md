<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
# Universal CMS Vulnerability Scanner (cms_scanner) — architecture

**Folder:** `Security/VAPT/WA-SCAN/cms_scanner/`

**Authors:** INFRA AI OU (main author), with the help of Haxor AI OU and Yameveo.

`cms_scanner` is the WA-SCAN component behind the public command `cmsscan`
(compatibility alias `cmscan`). It normalizes an authorized web target,
detects the content management system, runs the applicable upstream CMS
scanners one after another and writes one consolidated text report with
per-tool evidence. It integrates 16 bundled or installed upstream projects
as 17 selectable entrypoints, plus Clusterd as an auxiliary tool. It is its
own git repository (with its own `AGENTS.md`), nested in the VAPT suite.

## Role in VANTAGE

- Suite installer component `wa.cms`, installed by the WA-SCAN combined
  installer (`sudo ./installer.sh --only WA-SCAN` from the VAPT root) before
  the Directory Crawler and Webscan.
- In the VAPT container release (platform installer module `vapt`) it is
  installed natively in the `vapt-cmsscan` image, whose agent listens on
  `127.0.0.1:8115`; the host worker is then a container wrapper.
- `webscan --full` runs it on every discovered HTTP(S) endpoint through the
  private worker, so it also runs inside `vaptscan` full web assessments.
- Version: the `cmsscan` entry of `Security/VAPT/VERSION`
  (`10.<release>.<timestamp>`, see `Security/VAPT/VERSIONING.md`).

## Technology

- Bash: the runner `run_cms_scanner.sh`, the installer, the launchers and
  the worker wrapper.
- Python 3 in a CMS-scoped environment
  (`/home/aiuser/.local/share/vantage/cms_scanner/venv`): CMSmap, CMSeeK,
  Droopescan, Drupwn, CMSScan, VulnX, WPSeku, WPForce, AutoWPScan, aem-hacker,
  Clusterd.
- Ruby with user gems and Bundler: WPScan, WPXF, joomlavs, Fingerprinter.
- Perl: OWASP JoomScan and OWASP VBScan.
- Flask application served by Gunicorn for the optional CMSScan browser
  interface (`127.0.0.1:5000` by default), with SQLite storage.
- Nmap for the 443/80 probe of bare targets; Tor SOCKS at `127.0.0.1:9050`
  for `--tor`.
- `shc` and encrypted 7-Zip with a SHA-256 manifest for the private runtime.

## Contents

| File | Role |
| --- | --- |
| `installer.sh` | Component installer: system dependencies, the CMS Python environment as `aiuser`, the 17 registered tool installers, scanner database updates, post-install verification and smoke tests, then the encrypted bundle and the compiled worker. Options include `--no-update`, `--force`, `--full-data-refresh`, `--strict` and `--system-deps` |
| `run_cms_scanner.sh` | The runner inside the encrypted payload: normalize the target and resolve scheme and port, detect the probable CMS, run the compatible scanners in sequence, write `<target>.cms.txt` and per-tool logs, publish progress |
| `README.md` | Authoritative component guide |
| `AGENTS.md` | Agent rules of this repository (copyright notice, mandatory SAST check) |
| `LICENSE.md`, `COPYRIGHT` | Proprietary licence of the project's own code; bundled tools keep their own licences |
| `.gitignore` | Keeps secrets and local databases out of git |

## Subfolders

| Folder | Summary |
| --- | --- |
| [`bin/`](bin/ARCHITECTURE.md) | Installer-managed launchers that give each bundled tool a stable private command with the prepared Python, Ruby or Perl paths; each refuses to run outside a dispatched `aiuser` CMS scan. `cmsscan-server` serves the optional CMSScan interface through Gunicorn. |
| [`scripts/`](scripts/ARCHITECTURE.md) | The `shc`-compiled private worker `cmsscan.wrapper`, the component runtime binding used by bundled tools, the VulnX detector patch, the Fingerprinter lockfile and the data-driven installer registry with one adapter per tool. |
| [`tests/`](tests/ARCHITECTURE.md) | Regression tests of installer helpers, update policy, runtime identity, tool compatibility repairs, the target contract and the progress contract, run as `aiuser`. |
| [`tools/`](tools/ARCHITECTURE.md) | The bundled third-party CMS scanners (possibly modified, upstream licences unchanged) with their provenance table `THIRD_PARTY.md` and reviewed SAST findings. |
| `reports/` | Output folder for consolidated reports; holds a README on the report format. No ARCHITECTURE.md: runtime output folder. |
| `logs/` | Installer and run logs with a README on log handling. No ARCHITECTURE.md: runtime logs. |

## How it works

1. `/usr/bin/cmsscan` and `/usr/bin/cmscan` enter the VAPT frontend
   `/usr/bin/infra-scan-main`. The dispatcher validates the request, prepares
   a protected run spool, cleans the environment and changes to `aiuser`
   once, then runs the private worker `/opt/infrascan/bin/cmsscan`.
2. The worker decrypts `/opt/infrascan/lib/0139684769` into a private
   temporary directory, starts `run_cms_scanner.sh` with the public progress
   paths and returns the requested report.
3. The runner keeps an explicit scheme or port as part of the authorized
   scope and probes 443, then 80, only when both are omitted (in Tor mode it
   uses proxied HTTP checks instead of Nmap). It detects the CMS, selects the
   scanners (`--scanner all` by default; one named scanner otherwise) and
   records CMS-specific stages that do not match as not applicable.
4. Each scanner runs through its launcher in `bin/` with a timeout. The runner
   writes the consolidated report (input, detected CMS, target resolution
   evidence, each tool's command, result and output, skip reasons and final
   counts) and per-tool logs.
5. Progress is one `.cmsscan.<uid>.<UTC timestamp>` pair whose denominator is
   the selected scanner activities; 96-99 are reserved for report assembly and
   100 is published only after a non-empty report and summary are verified.

The `.cms.txt` report is not in the dispatcher's caller-directory export
list: an explicit absolute output path keeps it. A shell status of zero does
not prove that every upstream scanner succeeded; the per-tool summary does.

## Security model

- Every scan runs as the fixed account `aiuser` after one dispatcher
  crossing; nested runs from `webscan --full` call the private worker directly
  and stay in the parent's run spool.
- Launchers, the runner and the bundled-tool runtime binding refuse to run
  outside a dispatched `aiuser` context.
- The installer keeps root only for packages, `/opt` and `/usr/bin`; every
  pip, gem and Git operation runs as `aiuser`. It rejects unsafe ownership,
  symlinks and new `pip check` conflicts in the CMS environment.
- Some scanners enumerate users or test credentials (WPForce can run with
  small generated lists); select scanners explicitly when the authorization
  does not cover the full workflow.
- Reports and logs can contain target data and must be treated as assessment
  evidence.

## Build, install and update

The installer validates and stages compatibility copies of incompatible
upstream tools under the protected runtime and keeps the previous working
runtime when a staged replacement fails. Reruns update or validate managed
snapshots, refresh bounded scanner data (each refresh prints elapsed-time
status every 15 seconds), republish the encrypted bundle and smoke-test the
entrypoints. A failed required phase prevents the success banner. The WA-SCAN
combined installer validates every configured child installer before it
starts any of them.

## Related documents

- [README](README.md): supported tools, usage, scanner selection, target
  resolution, Tor, reports, progress, update policy.
- [THIRD_PARTY](tools/THIRD_PARTY.md): provenance, base commits and licences
  of the bundled tools.
- [AGENTS](AGENTS.md): rules for changes in this repository.
<!-- Copyrights to Andrea Bodei 2026-2036 www.andreabodei.com -->
