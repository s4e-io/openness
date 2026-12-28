<h1 align="center">
  <img src="static/openness-logo.svg" alt="openness" width="300px">
  <br>
</h1>

<h4 align="center">Credentialed vulnerability scanning with evidence for every finding. An open source alternative to Nessus.</h4>

<p align="center">
  <a href="https://getopenness.com"><b>getopenness.com</b></a>
  &nbsp;·&nbsp;
  <a href="https://getopenness.com/openness/releases/latest"><b>Download openness Desktop</b></a>
  &nbsp;·&nbsp;
  <a href="https://getopenness.com/openness/documentation">Documentation</a>
  &nbsp;·&nbsp;
  <a href="whitepaper/openness-whitepaper.pdf">Whitepaper (PDF)</a>
</p>

<p align="center">
<a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-1f5fbf"></a>
<a href="https://github.com/s4e-io/openness-collector/releases"><img src="https://img.shields.io/github/v/release/s4e-io/openness-collector?label=collector"></a>
<a href="https://github.com/s4e-io/openness-resolver/releases"><img src="https://img.shields.io/github/v/release/s4e-io/openness-resolver?label=resolver"></a>
<a href="https://github.com/s4e-io/openness-app-mapper/releases"><img src="https://img.shields.io/github/v/release/s4e-io/openness-app-mapper?label=app-mapper"></a>
<a href="#-contributing"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen"></a>
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-install">Install</a> •
  <a href="#-usage">Usage</a> •
  <a href="#-projects">Projects</a> •
  <a href="#-evidence-first">Evidence first</a> •
  <a href="#-severity-vendor-rating-or-cvss">Severity</a> •
  <a href="#-contributing">Contributing</a>
</p>

**openness** is an agentless, credentialed vulnerability scanner for Linux and Windows servers. It finds vulnerabilities by reading what is really installed, matching it against each vendor's own security data and comparing versions the way the vendor's package manager does. Every finding says what is affected, which rule applies, which version fixes it and which evidence it is based on.

> [!IMPORTANT]
> **Beta.** Interfaces, file formats and coverage may still change.

<p align="center">
  <img src="static/openness-updates.png" alt="openness Desktop: two updates to install, each with its command, the installed and fixed version and the CVEs it closes" width="800">
  <br>
  <sub>openness Desktop: what to update, the command, and the CVEs it closes.</sub>
</p>

---

## ✨ Features

- **Credentialed and agentless.** The collector is copied to the host over SSH or WinRM, collects, and is removed. Nothing stays installed.
- **Vendor data, native comparators.** Ubuntu OVAL and USN, the Debian Security Tracker, Alpine secdb, Red Hat, Rocky, AlmaLinux, Amazon Linux, openSUSE, Microsoft MSRC, OSV for PyPI, with dpkg, rpm, apk and PEP 440 version rules.
- **Windows applications.** The [application catalog](https://github.com/s4e-io/openness-app-mapper) maps installed programs to NVD products, rebuilt from NVD every day.
- **Containers and network devices.** Packages inside running containers, and network devices over SNMPv3.
- **Severity the vendor gives, CVSS next to it.** Findings are rated by the operating system vendor's own rating for that release; the NVD CVSS score is shown on every finding and can be used for counting instead. [How severity works](#-severity-vendor-rating-or-cvss)
- **No false all-clear.** A host whose packages could not be read, or whose distribution has no data, is reported as a coverage gap, never as clean.
- **Machine-readable findings.** JSON with the reasons and evidence of every result, for people, pipelines and AI agents.
- **Works offline.** Vulnerability data and licenses can be loaded from files on air-gapped networks.

## 🔓 What is open source

| Part | License | Source |
|---|---|---|
| Collector: reads the host | Apache 2.0 | [openness-collector](https://github.com/s4e-io/openness-collector) |
| Resolver: decides what is vulnerable | Apache 2.0 | [openness-resolver](https://github.com/s4e-io/openness-resolver) |
| openness Desktop: the app with the web UI | Proprietary, free for up to 20 servers | Not public |

The two command line tools do a complete scan on their own, without the app, an account or an API key. The app runs the same two tools and adds the list of servers, the fixes and the reports.

## 📥 Install

### openness Desktop (recommended)

The app with a web UI. It adds your servers, runs the scans and shows the findings and the fixes. The collector and the resolver are built in. Free for up to 20 servers.

**[Download for Windows, macOS and Linux](https://getopenness.com/openness/releases/latest)** · [install guide](https://getopenness.com/openness/documentation) · [plans](https://getopenness.com/pricing)

### Command line tools

The collector and the resolver on their own, for automation and CI:

```sh
# Linux / macOS
curl -fsSL https://raw.githubusercontent.com/s4e-io/openness/dev/install.sh | sh
```

```powershell
# Windows (PowerShell)
irm https://raw.githubusercontent.com/s4e-io/openness/dev/install.ps1 | iex
```

The installer verifies every binary against its release's `SHA256SUMS` and installs `openness-collector` and `openness-resolver` into `~/.local/bin` (Windows: `%LOCALAPPDATA%\Openness`). No root or Administrator rights are needed. `OPENNESS_COMPONENTS=collector` (or `resolver`) installs one, `OPENNESS_COLLECTOR_VERSION` / `OPENNESS_RESOLVER_VERSION` pin a release, `OPENNESS_INSTALL_DIR` picks the directory and `OPENNESS_DRY_RUN=1` shows the plan.

## 🚀 Usage

```sh
sudo openness-collector collect --output host.openness                      # on the host to assess
openness-resolver feed sync --for host.openness --data-dir ./openness-data   # the vendor data this host needs
openness-resolver resolve --input host.openness --output findings.json --data-dir ./openness-data
```

A finding in `findings.json`:

```json
{
  "cve_id": "CVE-2025-0411",
  "state": "vulnerable",
  "installed_version": "19.00",
  "fixed_version": "24.09",
  "confidence": "high",
  "reasons": ["7-Zip 19.00 is in an affected range of NVD cpe 7-zip:7-zip"]
}
```

Remote servers over SSH, Windows, containers, air-gapped networks and keeping the data fresh are covered in the [collector](https://github.com/s4e-io/openness-collector#usage) and [resolver](https://github.com/s4e-io/openness-resolver#usage) READMEs.

---

## 📦 Projects

```text
openness-collector  ──▶  evidence  ──▶  openness-resolver  ──▶  findings  ──▶  people, pipelines, AI agents
```

| Project | What it does |
|---|---|
| 🖥️ **openness Desktop** | The app: targets, scans, findings, reports, offline use. [Download](https://getopenness.com/openness/releases/latest) |
| 🔎 **[openness-collector](https://github.com/s4e-io/openness-collector)** | Collects evidence on Linux and Windows hosts: OS, packages, kernel, processes, libraries, containers, applications, updates, configuration. |
| 🧠 **[openness-resolver](https://github.com/s4e-io/openness-resolver)** | Turns evidence into findings with vendor advisories and native version comparison. Downloads the vendor data itself: no account, no API key. [Data sources](https://github.com/s4e-io/openness-resolver#data-sources) |
| 🗂️ **[openness-app-mapper](https://github.com/s4e-io/openness-app-mapper)** | The application catalog: Windows applications mapped to NVD products, with their CVEs. |

## 🔍 Evidence first

A scanner that says only

```text
CVE-XXXX-YYYY → HIGH → VULNERABLE
```

leaves you to guess why. openness answers, for every finding: **what is affected, where, why the rule applies, which vendor rule, which version fixes it, and which evidence shows it.**

```text
System evidence → exact package → vendor rule → fixed version → native comparison → finding
```

The design and its evaluation are described in the whitepaper, [*Never Clean Without Evidence: Design and Evaluation of the openness Credentialed Vulnerability Scanner*](whitepaper/openness-whitepaper.pdf) (PDF).

We prefer correct support for fewer platforms over broad coverage built on package-name guessing. What works today is listed in the [collector](https://github.com/s4e-io/openness-collector) and [resolver](https://github.com/s4e-io/openness-resolver) READMEs.

## 🎯 Severity: vendor rating or CVSS

A CVE has two severities, and they often disagree:

| | NVD CVSS score | Vendor rating |
|---|---|---|
| Who rates | NVD, once for every product | Canonical, Debian, Red Hat, SUSE, Microsoft and others, for their own release |
| What it says | How serious the flaw is in general | How serious it is as built and shipped on that system |
| Used by | Most scanners, Nessus included | openness, by default |

openness counts by the vendor's rating for the same reason it uses vendor data everywhere else: the vendor knows its own build. A flaw that is critical in general can be low on a release where the feature is disabled or hardened, and the other way round.

What that means in a result:

- **The CVSS score is always shown**, with its CVSS version (4.0, 3.1, 3.0 or 2.0: the newest one NVD has published for that CVE).
- **A CVE the vendor has not rated** takes the band of its CVSS score, and the finding says so. A finding is never given a severity that no source states.
- **Windows applications and network devices** have no distribution vendor, so they carry the NVD severity and score.
- **You can switch.** In openness Desktop the severity source is a setting, `vendor` or `cvss`, and a finished scan can be scored again without touching a server. Under `cvss` the bands are 9.0 and above critical, 7.0 high, 4.0 medium, below that low, and every finding keeps the vendor's rating in its reasons.

Comparing counts with another scanner? Switch the scan to `cvss` first: the severity counts differ between the two sources, the findings, fixed versions and updates do not. The details are in Section 7.3 of the [whitepaper](whitepaper/openness-whitepaper.pdf).

---

## 🤝 Contributing

Bug reports, test environments, wrong or missed findings, new platforms and new data sources are all welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md); the collector, the resolver and the application catalog have their own guides and issue forms.

- **First contribution:** pick a [good first issue](https://github.com/search?q=repo%3As4e-io%2Fopenness-collector+repo%3As4e-io%2Fopenness-resolver+repo%3As4e-io%2Fopenness-app-mapper+label%3A%22good+first+issue%22+state%3Aopen&type=issues). Many need only a Linux container or a Windows PC, no Go.
- **Bugs and wrong findings:** open an issue in the project it belongs to.
- **Security vulnerabilities:** report them privately, see [SECURITY.md](SECURITY.md).
- **Ideas, research and datasets:** [Dr. Onur AKTAS](https://www.linkedin.com/in/dr-onur-aktas/), [onur@s4e.io](mailto:onur@s4e.io).

## 📜 License

This repository, [openness-collector](https://github.com/s4e-io/openness-collector) and [openness-resolver](https://github.com/s4e-io/openness-resolver) are licensed under the [Apache License, Version 2.0](LICENSE): use them for anything, including commercial use, and keep the LICENSE and NOTICE files with any copy you distribute. Vendor data the resolver downloads stays under its publishers' terms.

openness is developed and maintained by [S4E (Security For Everyone)](https://s4e.io).

## ⚖️ Disclaimer

openness is an independent open source project and is not affiliated with, endorsed by, or sponsored by Tenable. Nessus is a trademark of its respective owner. Scan only systems you own or are authorised to test.
