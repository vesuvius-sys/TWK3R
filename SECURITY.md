# Security Policy

I build TWK3R on my own and I want you to feel safe running it. Below is what it touches, what goes online, and how to reach me.

## What TWK3R is

A Windows desktop security and privacy tool. It scans drivers, services and scheduled tasks, monitors DNS activity, checks system configuration, removes browser and registry traces, and debloats Windows.

## What TWK3R touches

| Area | What it does |
|---|---|
| Drivers, services, tasks | Checks them for security risks |
| Registry | Reads, and cleans trace entries |
| Windows apps and features | Removes Edge, OneDrive, Copilot, Xbox and other bloat when you ask |
| Browser data | Removes browsing traces when you ask. Some items are removed at the next restart |
| Event logs and traces | Reads and cleans Windows logs |
| Network | Monitors DNS and network activity locally |

Most removals are permanent, so treat them as one-way. TWK3R asks you to confirm before removing OneDrive, Edge, Xbox or Copilot. Removing components such as Edge can break features that depend on them, and Windows updates may restore them. Create a restore point and back up what you need first.

## Secure file deletion

For secure deletion, TWK3R uses a three-step delete, which is far safer than an ordinary delete. On SSDs and flash drives, no software method can guarantee the old data is gone.

## Anomaly Scanner detections

TWK3R is not an antivirus, and it does not replace one. Its Anomaly Scanner points out things that look unusual. A detection is not always malware, and no detection does not guarantee safety. If a result looks wrong, open an issue.

## Privacy

- No credential harvesting.

TWK3R uses the internet for the following:

| Service | Purpose | What it receives |
|---|---|---|
| TWK3R activation server (Cloudflare Workers) | License activation (Pro) | License key ID and a one-way hashed hardware fingerprint |
| CIRCL hashlookup | File reputation (Pro, on by default) | SHA-256 hash of a checked file |
| MalwareBazaar | File reputation (Pro, only if you add your own key) | SHA-256 hash of a checked file |
| GitHub (LOLDrivers) | Vulnerable driver list | A download request only |
| VirusTotal, GitHub | Opened in your browser | The page you request, including the file hash for VirusTotal |

As with any connection, these services can see your IP address.

Your license email is not sent during activation. File reputation lookups send hashes, never files. To turn them off, set `enabled=false` in `%APPDATA%\twk3r\reputation.txt`.

Country lookups for IP addresses run offline. IP Geolocation by [DB-IP](https://db-ip.com) (CC BY 4.0).

## If your antivirus flags TWK3R

Expect some warnings. TWK3R changes privacy settings and Windows parts that are normally left alone, and `TWK3R.exe` is not code-signed. Antivirus tools often flag that kind of behaviour. If you get a warning, report it with the engine name, detection name and file SHA-256.

TWK3R includes the signed PawnIO driver installer, used for hardware sensor readings ([PawnIO latest releases](https://github.com/namazso/PawnIO.Setup/releases/latest)).

## Verifying your download

`TWK3R.exe` is not code-signed yet, so Windows may warn you. Download only from this repository's Releases page. Compare the hash with the one in the release notes:

```powershell
Get-FileHash .\TWK3R.exe -Algorithm SHA256
```

## Supported versions

Only the latest release receives security fixes. 64-bit Windows with .NET Framework 4.8 is required.

## Bugs and questions

For normal bugs, wrong scan results and questions, open an issue. I will answer as best I can.

## Reporting a vulnerability

Please do not open a public issue. Use **Security > Report a vulnerability** in this repository.

Include the TWK3R version, Windows version, steps to reproduce and the impact.

What happens next:

1. I confirm I got your report.
2. I check it and work out how serious it is.
3. I fix it and release an update.
4. I keep you posted along the way.

Thank you for helping make TWK3R better.
