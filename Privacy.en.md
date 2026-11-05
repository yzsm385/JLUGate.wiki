🌐 [中文](Privacy) · [English](Privacy.en)

# 🔒 Privacy & Security

## Fixtures redaction

The `Fixtures/` directory has been **fully redacted** (synthetic accounts, preserved addresses, recomputed digests) and is safe to publish.

## Credential storage

Real credentials and raw captures are kept only in `local/PRIVATE.md`: excluded by `.gitignore`, and `.git/hooks/pre-commit` intercepts accidental commits.

## What never enters the repo

- Any `*.pcap` / `*.har` files.
- Any real student IDs, passwords, MACs, or hostnames.

## Privacy scan

Run `./scripts/privacy-scan.sh` before pushing—it scans for real captures, MACs, student IDs, and private IPs.

## Release flow

See [docs/PUBLISH.md](https://github.com/yzsm385/JLUGate/blob/main/docs/PUBLISH.md).

## Developer ground rules

1. 🚫 **No real network verification on the dev machine.** No auth, no campus-network captures; the only allowed "networking" is talking to a mock gateway on `127.0.0.1`.
2. 📐 **Packets must follow the offsets in [docs/CHECKLIST.md](https://github.com/yzsm385/JLUGate/blob/main/docs/CHECKLIST.md)**; no invented fields. When offsets don't match captures, captures win.
3. 🔍 **Suspect the environment before the credentials.** If any of interface, MAC, DHCP, or routing is off, no auth packet is sent.

See [SECURITY.md](https://github.com/yzsm385/JLUGate/blob/main/SECURITY.md) for details.
