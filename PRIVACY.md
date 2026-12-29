# Privacy

TWK3R has no analytics or usage telemetry. Your files are never uploaded.

## Free vs Pro

**Hashes are sent online only in TWK3R Pro, the purchased version. The free version sends no file hashes and no hardware fingerprint.**

License activation, file reputation lookups and the VirusTotal button do not exist in the free version.

## What goes online

| Feature | Edition | What is sent | Where | When |
|---|---|---|---|---|
| License activation | Pro | License key ID and a hardware fingerprint (hash) | `super-shadow-5a95.velour-vesuvius.workers.dev` (Cloudflare) | At startup, until this PC is activated |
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

- Scan results, DNS monitoring and IP-to-country lookup are handled locally.
- `%APPDATA%\twk3r\`: license cache, reputation settings, lookup cache and log of suppressed warnings.
- `HKCU\Software\TWK3R`: the EULA version you accepted and when.
- Your license file (`license.key`, Pro) contains your email address. TWK3R does not send it.

The DNS viewer can turn on the Windows DNS Client event log. That log is kept by Windows on your PC.

## Contact

https://github.com/vesuvius-sys/twk3r/issues

Last updated: 2026-12-23
