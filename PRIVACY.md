# Privacy

TWK3R has no analytics or usage telemetry. Your files are never uploaded.

## Free vs Pro

**The free version makes no network connections of its own.** It sends no file hashes and no hardware fingerprint. License activation, file reputation lookups and the VirusTotal button exist only in Pro.

Links you click open in your browser. Commands you run in the built-in terminal can of course go online.

## What goes online

| Feature | Edition | What is sent | Where | When |
|---|---|---|---|---|
| License activation | Pro | License key ID and a hardware fingerprint (hash) | `super-shadow-5a95.velour-vesuvius.workers.dev` (Cloudflare) | At startup, when there is no valid saved activation (first run, expired, or changed hardware) |
| File reputation | Pro | SHA-256 hash of a scanned file | `hashlookup.circl.lu` | During scans. On by default |
| Malware sample lookup | Pro | SHA-256 hash and your own Auth-Key | `mb-api.abuse.ch` | Only if you add a key |
| VirusTotal button | Pro | SHA-256 hash, inside the link | `virustotal.com`, in your browser | Only when you click |
| GitHub links | All | Nothing added by TWK3R | `github.com`, in your browser | Only when you click |

As with any connection, these services can see your IP address. Their own privacy policies apply.

### Hardware fingerprint

A SHA-256 hash made from the motherboard UUID, disk serial number and Windows MachineGuid. The raw values are not sent.

### Turning reputation lookups off

Set `enabled=false` in `%APPDATA%\twk3r\reputation.txt`. The file is created on first use.

## What stays on your PC

Scan results, DNS monitoring and IP-to-country lookup are handled locally. TWK3R saves data in these places:

- **`dnslog` folder next to the app (Pro):** every DNS query the DNS Viewer records, in daily CSV files. This is a history of your DNS activity. Delete the folder to clear it.
- **App folder:** settings, including your DNS ignore list.
- **`%APPDATA%\twk3r\`:** license cache, reputation settings, lookup cache, scan snapshots and the log of suppressed warnings.
- **`%LOCALAPPDATA%\TWK3R\`:** the "Remember me" setting.
- **`%ProgramData%\TWK3R\`:** saved settings used to undo hardening changes.
- **`HKCU\Software\TWK3R`:** the EULA version you accepted and when, and startup choices.
- **`license.key` (Pro):** contains your email address. TWK3R does not send it.

The DNS Viewer can turn on the Windows DNS Client event log. Windows keeps that log on your PC, and it may stay on after you close TWK3R.

## Contact

https://github.com/vesuvius-sys/twk3r/issues

Last updated: 2026-12-29
