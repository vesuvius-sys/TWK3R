<img width="1280" height="480" alt="TWK3R" src="https://github.com/user-attachments/assets/8e82b281-6260-477a-82b3-a9c0b5635c74" />

<div align="center">

# TWK3R

**See what Windows is doing, then decide what to do about it.**

[![Latest Release](https://img.shields.io/github/v/release/vesuvius-sys/TWK3R?style=flat-square)](../../releases/latest)
[![Downloads](https://img.shields.io/badge/downloads-200%2B-brightgreen?style=flat-square)](../../releases)
[![Stars](https://img.shields.io/github/stars/vesuvius-sys/TWK3R?style=flat-square)](../../stargazers)
[![C#](https://img.shields.io/badge/C%23-purple?style=flat-square&logo=csharp)](#)
[![Windows 11/10](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=flat-square&logo=windows)](#)
[![Platform](https://img.shields.io/badge/platform-x64%20%7C%20ARM64-blue?style=flat-square)](#download)
[![License](https://img.shields.io/badge/license-custom%20EULA-lightgrey?style=flat-square)](./EULA.txt)
[![Distribution](https://img.shields.io/badge/distribution-this%20repo%20only-critical?style=flat-square)](#download)

[Download](#download) · [Free](#free) · [Pro](#pro) · [Privacy](#privacy) · [FAQ](#faq)

</div>

TWK3R is a Windows tool for cleaning up, hardening and inspecting your own PC. It explains the registry keys, tracking traces, drivers, services and scheduled tasks it shows you, so you're not just ticking boxes and hoping.

It isn't an antivirus. Findings are scored and explained, but false positives happen and the final call is yours.

The Free version handles cleanup, hardening and maintenance. Pro adds a DNS viewer, a driver scanner and a scheduled task audit. It also works well alongside [O&O ShutUp10](https://www.oo-software.com/en/shutup10).

## Download

Get it from [Releases](../../releases/latest). It's portable: extract the archive and run `TWK3R.exe` as Administrator. Works on x64 and ARM64.

This repository is the only official source. If you got TWK3R somewhere else, don't trust it. Any new download channel will be announced at the top of this page first.

The source is closed and the binary is currently unsigned, so some antivirus tools will flag it ([why](#faq)).

## Free

**Cleanup**
- **Registry Purger:** clears HKCU/HKLM/HKCU-V entries, logs, jumplists, Recycle Bin, hidden files, event logs, hives, Prefetch, Shellbags and the thumbnail cache. Shows a risk summary, has quick select, and each row explains what it is and what removing it does. Includes a System Restore safety net.
- **Browser Purger:** removes browser tracking data, with a three-pass secure delete mode. SSDs can't guarantee the old data is gone.
- **Quick Purge:** the essentials in one click.

**Removing things**
- **OneDrive:** removes it completely and leaves your files alone. Needs a restart.
- **Copilot+ AI:** removes the AI components, including Copilot's Win32 updater.
- **Edge:** removes the browser and its updater (services, scheduled tasks, EdgeUpdate folders), and can stop Edge from reinstalling itself.
- **Xbox:** removes Xbox components.
- **Legacy and remote features:** SMB1, WPAD and Windows Remote Desktop.

**Hardening and privacy**
- **Policy Configuration:** ready-made rule sets that cut telemetry, attack surface and background noise.
- **GDID Stopper:** stops GDID on your PC and clears local traces. Local accounts only.
- **FirewallRuler:** manage Windows Firewall rules.
- **OS Service Check:** flags telemetry, tracking, sync and noise services, and explains each before you disable it.

**Monitoring and everything else**
- **Network Map:** live ETW view of TCP/UDP connections with IP, country and traffic totals. Shows whether a connection was ignored or dropped. Closed connections stay listed as DEAD, so you can see what a PID was doing.
- **ME / AMT Scan:** checks whether your hardware has Intel ME/AMT or the AMD equivalent. Having it doesn't mean it's in use.
- **Temperature Monitor:** per-core CPU and GPU readings with session min/max.
- **Terminal:** multiple PowerShell and CMD sessions, full copy/paste, Up/Down recall, and a history of every command with time and status. Click one to reuse it.
- **Themes:** 13 built in.

## Pro

**$27 a year, or $63.99 / €63.99 once.** One license covers one PC. Refer two friends and you get a year free.

- **DNS Viewer:** live DNS activity through ETW, including failed queries.
  - A detail view for each query, with the process behind it and, where it can be found, the real caller when Windows' DNS service made the lookup.
  - Heuristic scanner that flags random-looking domains and shows why.
  - Decodes readable hex, base32 and base64 payloads hidden in DNS traffic.
  - DNS Trace for extra per-query detail.
  - Import your own IP blacklist (`.txt`), ignore domains you trust, export to CSV.
- **Anomaly Scan:** checks drivers and services, including hidden ones. Scores and verifies every registered driver, and can match known-vulnerable ones against a LOLDrivers hash list you import. Save a snapshot and compare later to see what was added, removed or changed. You can compare hashes, open the file's location or VirusTotal page, and export findings.
- **Scheduled Task Check:** audits your tasks and scores anything unusual.

Pro users also get new features and fixes first, and new Pro tools are added at no extra cost while your license is active. After purchase, your `.exe` and license file are sent to you directly.

## Privacy

The free version makes no network connections of its own. Pro goes online to activate your license and to check file hashes. There's no analytics or telemetry, and your files are never uploaded.

The Pro DNS Viewer keeps a log of recorded queries on your PC.

**[Read PRIVACY.md](PRIVACY.md)** for exactly what is sent and stored. For security reports, see [SECURITY.md](SECURITY.md).

## FAQ

<details>
<summary><strong>Why does VirusTotal flag it?</strong></summary><br>

The app is unsigned and works closely with system files, drivers and the registry. The temperature monitor also uses PawnIO, a signed kernel driver, and some antivirus engines flag any app that installs one. PawnIO is optional. TWK3R asks first, and if you say no you just won't see CPU temperatures.
</details>

<details>
<summary><strong>Why did a sandbox report mention LSASS?</strong></summary><br>

TWK3R checks that critical Windows processes are running from their real locations, which helps catch malware posing as one. It doesn't inject into, read or touch LSASS memory, but some scanners flag this kind of check anyway.

<sub>Detection logic referenced: Sigma Integrated Rule Set (GitHub), Teymur Kheirkhabarov, oscd.community</sub>
</details>

<details>
<summary><strong>Will the purge tools delete my personal files?</strong></summary><br>

No. They target tracking traces, logs, caches and other system-generated data, not documents or photos. The OneDrive, Copilot+ and Edge removers remove the app, not your data.
</details>

<details>
<summary><strong>Will this break Windows Update or other apps?</strong></summary><br>

It shouldn't break Windows Update. Disabling some services can break features that depend on them. Nothing is disabled by default, and each service is explained so you can leave the ones you need.
</details>

<details>
<summary><strong>Can Edge come back after I remove it?</strong></summary><br>

The updater can. Visual Studio and other apps that install WebView2 may bring it back, so run REMOVE EDGE again afterwards. WebView2 itself is left in place on purpose, which also means it won't get updates once the updater is gone.
</details>

<details>
<summary><strong>Does GDID Stopper remove GDID completely?</strong></summary><br>

It stops it on your PC. It can't delete data already sent to Microsoft's servers. It's only for local accounts, not Microsoft accounts.
</details>

<details>
<summary><strong>Does Pro upload files to VirusTotal?</strong></summary><br>

No. There's no VirusTotal API integration. The button just opens the page in your browser. Automatic hash checks go to CIRCL hashlookup (see [PRIVACY.md](PRIVACY.md)).
</details>

## Credits

[IP Geolocation by DB-IP](https://db-ip.com) (CC BY 4.0).

## Responsible use

Use TWK3R only on systems you own or have explicit permission to manage. It isn't meant for bypassing security, evading detection or interfering with enterprise or law enforcement forensics. You're responsible for how you use it, and we don't endorse or accept liability for misuse.

## License

Closed source, all rights reserved. You may run it, but not redistribute, modify or reverse-engineer it. Full terms are in the [EULA](./EULA.txt).
