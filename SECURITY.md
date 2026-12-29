# Security Policy

I build TWK3R on my own and I want you to feel safe running it. Below is what it touches and how to reach me.

## What TWK3R is

A Windows desktop security and privacy tool. It checks drivers, services, scheduled tasks and system configuration, monitors DNS and network activity, removes browser and registry traces, and debloats Windows. Some of these tools are Pro only.

## What TWK3R touches

| Area | What it does |
|---|---|
| Drivers, services, tasks | Checks them for security risks |
| Registry | Reads, cleans trace entries and applies the settings you choose |
| Windows apps and features | Removes Edge, OneDrive, Copilot, Xbox and other components when you ask |
| Browser data | Removes browsing traces when you ask. Some items are removed at the next restart |
| Event logs and traces | Reads and cleans Windows logs |
| Network | Monitors DNS and network activity on your PC |

It needs Administrator rights.

Most removals are permanent, so treat them as one-way. TWK3R asks you to confirm before removing OneDrive, Edge, Xbox or Copilot. Removing components such as Edge can break features that depend on them, and Windows updates may restore them. Create a restore point and back up what you need first.

## Secure file deletion

The Browser Purger's secure mode overwrites files up to 256 MB three times before deleting them. Larger files get an ordinary delete. On SSDs and flash drives, no overwrite method can guarantee the old data is gone.

## Anomaly Scanner detections

TWK3R is not an antivirus and does not replace one. The Anomaly Scanner points out things that look unusual. A detection is not always malware, and no detection does not guarantee safety. If a result looks wrong, open an issue.

## Network and privacy

The free version makes no network connections of its own. Pro goes online for license activation and file hash lookups. No credentials are harvested, and there is no analytics or telemetry. Full details are in [PRIVACY.md](PRIVACY.md).

The LOLDrivers hash list is not downloaded automatically. You download it yourself and import it into TWK3R.

## If your antivirus flags TWK3R

Expect some warnings. TWK3R changes privacy settings and Windows parts that are normally left alone, and `TWK3R.exe` is not code-signed. If you get a warning, report it with the engine name, detection name and file SHA-256.

TWK3R includes the signed PawnIO driver installer, used for hardware sensor readings ([PawnIO releases](https://github.com/namazso/PawnIO.Setup/releases/latest)). It asks before installing.

## Verifying your download

`TWK3R.exe` is not code-signed yet, so Windows may warn you. Download only from this repository's Releases page and compare the hash with the one in the release notes:

```powershell
Get-FileHash .\TWK3R.exe -Algorithm SHA256
```

## Supported versions

Only the latest release receives security fixes. 64-bit Windows with .NET Framework 4.8 is required.

## Bugs and questions

For normal bugs, wrong scan results and questions, open an issue.

## Reporting a vulnerability

Please do not open a public issue. Use **Security > Report a vulnerability** in this repository.

Include the TWK3R version, Windows version, steps to reproduce and the impact. I will confirm I got your report, assess it, fix it, release an update and keep you posted.
