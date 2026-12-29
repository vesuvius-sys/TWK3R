<img width="1280" height="480" alt="header_repository" src="https://github.com/user-attachments/assets/8e82b281-6260-477a-82b3-a9c0b5635c74" />

<div align="center">

# TWK3R

**A unified Windows utility for system inspection, diagnostics, and configuration management.**

[![Latest Release](https://img.shields.io/github/v/release/vesuvius-sys/TWK3R?style=flat-square)](../../releases/latest)
[![Downloads](https://img.shields.io/badge/downloads-200%2B-brightgreen?style=flat-square)](../../releases)
[![Stars](https://img.shields.io/github/stars/vesuvius-sys/TWK3R?style=flat-square)](../../stargazers)
[![C#](https://img.shields.io/badge/C%23-purple?style=flat-square&logo=csharp)](#)
[![Windows 11/10](https://img.shields.io/badge/OS-Windows-0078D6?style=flat-square&logo=windows)](#)
[![Platform](https://img.shields.io/badge/platform-x64%20%7C%20ARM64-blue?style=flat-square)](#-official-distribution)
[![License](https://img.shields.io/badge/license-custom%20EULA-lightgrey?style=flat-square)](./EULA.txt)
[![Distribution](https://img.shields.io/badge/distribution-this%20repo%20only-critical?style=flat-square)](#-official-distribution)

Source is closed. Binaries only. Official releases are published exclusively through this repository.

This tool is designed for user privacy on systems they own. It is not intended to bypass security systems,
evade detection, or interfere with forensic investigations in enterprise or law enforcement environments.

</div>

<div align="center">

[About](#-about-this-tool) · [Free](#-free--feature-summary) · [Pro](#-pro--what-you-get-on-top-of-free) · [Privacy](#-privacy--data-handling) · [FAQ](#-faq) · [Responsible Use](#-responsible-use) · [License](#-license)

</div>

---

## 🔍 About This Tool

Windows hides most of what it's actually doing. TWK3R makes it visible - every registry key, tracking artifact, driver, service, and scheduled task comes with a real explanation, not just a checkbox.

Not an antivirus. An inspection tool: see what's on your system and why, before you decide what to do about it. Findings are scored and explained so you can tell a poorly-signed but harmless driver apart from an actual anomaly - false positives happen, and you get the context to judge them yourself instead of guessing.

Two tiers:
**Free**, covering cleanup, hardening, and day-to-day maintenance, and 
**Pro**, adding deep inspection tooling — DNS analysis, driver/kernel anomaly detection, and scheduled task auditing.

Pairs perfectly well with [O&OShutUp](https://www.oo-software.com/en/shutup10) for full isolation.

---

## 🆓 Free — Feature Summary

- 💻 **Terminal** — PowerShell & CMD, multiple sessions, full copy/paste, Up/Down command recall, and a HISTORY view of every command run (time and status, click to reuse)
- 🗃 **Registry Purger** — Clears HKCU/HKLM/HKCU-V, logs, jumplists, Recycle Bin, hidden files, event logs, hives, Prefetch, Shellbags, thumbnail cache — System Restore safety net included. Redesigned UI with risk summary, quick select, and a per-row details panel explaining what each item is and what happens if it's removed
- 🧹 **Browser Purger** — Securely deletes browser tracking data, unrecoverable by design
- ⚡ **Quick Purge** — One-click repeatable cleanup for the essentials
- 📋 **Policy Configuration** — Ready-made rule sets cutting telemetry, attack surface, background noise. Fully reworked UI with new rules, and more on the way
- 🛰 **GDID Stopper & Cleaner** — Fully stops GDID client-side and clears local leftover traces; local account only
- ☁ **OneDrive Remover** — Fully removes OneDrive; personal files untouched (restart required)
- 🤖 **Copilot+ AI Remover** — Removes Copilot+ AI components, including Copilot's Win32 updater
- 🧭 **Edge Remover** — Removes Microsoft Edge and the Edge updater (services, scheduled tasks, EdgeUpdate folders)
- 🩹 **Edge Self-Healing Remover** — Stops Edge from coming back on its own
- 📡 **SMB1 Remover** — Removes the legacy SMB1 protocol
- 🧩 **WPAD Remover** — Removes WPAD (Web Proxy Auto-Discovery)
- 🖥 **Windows Remote Desktop Remover** — Removes Windows Remote Desktop
- 🔥 **FirewallRuler** — Windows Firewall rule management
- 🌍 **Network Map** — Live view of all connections captured with ETW: TCP/UDP, IP, country, usage, total download/upload, and whether a connection was ignored or dropped. Ended connections stay listed as DEAD so you can see what a PID was running
- 🔬 **ME / AMT Scan** — Intel ME/AMT and AMD scanner: checks if your hardware has this capability (present on virtually every chip since 2008, whether actively used or not)
- ⚙ **OS Service Check** — Flags telemetry/tracking/sync/noise services, explained before you disable them
- 🔥 **Temperature Monitor** — Real-time per-core CPU & GPU, with session max/min
- 🎨 **Themes** — 8 built-in themes, including the new PEARL (cool near-black with a mint accent)

...and more!

---

## ⭐ PRO — What You Get on Top of Free
Pro is **$27/year**, one license per PC, or a **lifetime license for $63.99 / €63.99**. Refer 2 friends and get 1 year free.
It unlocks three deep-inspection tools that don't exist in Free at all:

### 🌐 DNS Viewer
Live DNS activity via ETW, including failed queries, with a full detail view per entry.
- **Blacklist Import** — bring your own IP blacklist from a `.txt` file
- **Ignore List** — hide domains you already trust
- **DNS Heuristic Scanner** — scores DNS requests/domains for suspicious or malicious patterns and flags anything worth a second look, including weird domains and encoded payloads sent through DNS
- **DNS Trace** — extended per-query detail beyond the base log view
- Export findings to CSV

### 🛡 Anomaly Scan (Driver/Kernel Scan)
Scans all registered drivers, including kernel-level and hidden ones, scores and verifies each one, and presents the results for your review.
- **Snapshot Comparison** — takes a memory snapshot of scanned drivers so you can compare it later and see what's been added, removed, or modified
- **Driver Detail View** — compare hashes, open the file's VirusTotal page in your browser to check it yourself, open file location, export findings

### 📋 Scheduled Task Check
Audits scheduled tasks for anything unusual, scored the same way as drivers and services — no memory/snapshot component needed here, since tasks don't change the way running drivers do.

### 🎁 What Else Pro Includes
- **Faster updates** — Pro users get new features and fixes ahead of the Free release cycle
- **Private delivery** — your Pro `.exe` and license file are sent directly to you after purchase, not a public download
- **Pro tooling grows over time** — new deep-inspection tools are added to Pro periodically at no extra cost to active subscribers

---

## 🔒 Privacy & Data Handling

**FREE is fully OFFLINE.** No network calls, no telemetry, analytics, crash reporting, or update pinging — nothing is ever sent anywhere. Everything stays local on your machine: settings and config are stored locally, in the app directory and in places like registry keys, and never leave your PC.

**PRO goes online for these:**

- **License activation** - sends your license key ID and a hash of your hardware ID, so one license can't be used on another PC. Only the hash is sent, not the hardware details. The key ID is tied to your purchase.
- **File reputation** - during scans, the SHA-256 of a file is checked at CIRCL hashlookup. On by default; set `enabled=false` in `%APPDATA%\twk3r\reputation.txt` to turn it off.
- **MalwareBazaar** - the same hash is also checked there, only if you add your own Auth-Key.
- **VirusTotal button** - opens the file's hash page in your browser, only when you click.

**Files are never uploaded. Hashes are sent only in Pro.** No analytics or usage telemetry. Full details: [PRIVACY.md](PRIVACY.md).

---

## ❓ FAQ

<details>
<summary><strong>Will this break Windows Update?</strong></summary><br>

No — if anything, it makes downloads more secure by reducing data leakage and preventing apps (and Windows components) from phoning home unnecessarily.
</details>

<details>
<summary><strong>Will disabling services break some apps or features?</strong></summary><br>

Some services, yes — but not all of them, and not by default. Most of the time you'll already know if a flagged service is one you actually need, so you can simply leave it enabled and skip configuring it. Every service comes with an explanation of what it does before you touch it; the tool won't make the call for you.
</details>

<details>
<summary><strong>Are x64 and ARM64 supported?</strong></summary><br>

Yes, both.
</details>

<details>
<summary><strong>Why does VirusTotal flag it?</strong></summary><br>

The temperature monitor relies on PawnIO, a signed kernel driver used for per-core CPU/GPU readings. Some AV engines flag any app that installs a kernel driver as a heuristic precaution — not because of malicious behavior. The driver is optional: TWK3R asks before installing it. If you decline, CPU temperatures are not shown.
</details>

<details>
<summary><strong>Is it signed?</strong></summary><br>

No — currently unsigned, which is part of why antivirus tools and VirusTotal may flag it. This is a known false positive tied to how deeply the app interacts with low-level system files, drivers, and the registry.
</details>

<details>
<summary><strong>Will Quick Purge or the Registry/Browser Purger delete my personal files?</strong></summary><br>

No. Purging targets tracking artifacts, logs, caches, and similar system-generated data — not your documents, photos, or personal files. OneDrive Remover, Copilot+ AI Remover, and Edge Remover work the same way: they remove the app/component itself, never your personal data.
</details>

<details>
<summary><strong>Will the Edge updater come back after I remove Edge?</strong></summary><br>

It can. Visual Studio and other apps that install the WebView2 runtime may bring the Edge updater back. Just run REMOVE EDGE again after installing them. The WebView2 runtime itself is left in place on purpose, so it won't receive updates once the updater is gone.
</details>

<details>
<summary><strong>Do I need to be an Administrator to run it?</strong></summary><br>

Yes, Administrator privileges are required.
</details>

<details>
<summary><strong>Is an installer needed?</strong></summary><br>

No — it's portable. Extract the archive and run `TWK3R.exe` as Administrator. Settings are stored locally, in the app directory and in registry keys; nothing is sent anywhere.
</details>

<details>
<summary><strong>How is Pro licensed?</strong></summary><br>

One license per PC: **$27 billed yearly**, or a **lifetime license for $63.99 / €63.99**. There's a promo option — refer 2 friends, get 1 year free — so it's worth sharing.
</details>

<details>
<summary><strong>How does Pro stop one license from being used on several PCs?</strong></summary><br>

License activation sends your license key ID and a hash of your system's hardware ID (HWID). That ties a license to one PC, so it can't be reused on another. The hardware details themselves are not sent.
</details>

<details>
<summary><strong>Does it check files against VirusTotal itself?</strong></summary><br>

No — there's no VirusTotal API integration yet. Pro opens the VirusTotal page in your browser when you click. It does check file hashes automatically with CIRCL hashlookup (see [Privacy](#-privacy--data-handling)).
</details>

<details>
<summary><strong>Is Free fully offline?</strong></summary><br>

Yes. Free makes no network calls at all — no telemetry, no update checks.
</details>

<details>
<summary><strong>Does the GDID Stopper fully remove GDID from Windows?</strong></summary><br>

Yes and no. It fully stops GDID on your system — no new data leaves the machine. What it can't touch is data already sent in the past: that stays on Microsoft's servers and is never correlated again, but it isn't retroactively deleted server-side. It's also only relevant if you're on a **local account**; if you sign in with a Microsoft account, this feature isn't for you.
</details>

<details>
<summary><strong>What's the difference between Free and Pro?</strong></summary><br>

Free covers day-to-day cleanup, hardening, and maintenance (registry/browser purging, service checks, OneDrive/Copilot+/Edge removal, temperature monitoring, and more).

Pro adds three dedicated deep-inspection tools not available in Free at all: the DNS Viewer, Anomaly Scan (driver/kernel scanning), and Scheduled Task Check.
</details>

<details>
<summary><strong>Why did a VirusTotal sandbox test mention "LSASS" or flag something about it?</strong></summary><br>

An integrity check confirms that critical Windows system processes are running from their legitimate location — a technique that helps catch malware masquerading as a system process. Nothing injects into, reads, or otherwise touches LSASS memory. Some scanners flag this category of check because it superficially resembles techniques used by malware, even though the actual behavior is unrelated.

<sub>Detection logic referenced: Sigma Integrated Rule Set (GitHub) — Teymur Kheirkhabarov, oscd.community</sub>
</details>

---

## ⚠ Responsible Use

Built for people managing systems.

Not intended to bypass security systems, evade detection, or interfere with forensic investigations in enterprise or law enforcement environments.

**Use this software on systems you own or have explicit authorization to manage.** 🔑

How it's used from there is on the user — we don't endorse or accept liability for misuse. Full terms > [EULA](./EULA.txt). 📄

---

## 📦 Official Distribution

This repository is the **only** official source. No third-party sites, stores, mirrors, or bundled installers are authorized — if you got it elsewhere, don't trust it. ❌

Any future distribution channel will be announced at the top of this README, never silently. If no such notice is present, this repository is the sole legitimate source.

---

## 📜 License

All rights reserved. Closed-source software distributed under a custom [EULA](./EULA.txt) — not an open-source license. You may run it; you may not redistribute, modify, or reverse-engineer it. See the EULA for full terms.
