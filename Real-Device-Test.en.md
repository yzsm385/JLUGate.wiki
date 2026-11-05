🌐 [中文](Real-Device-Test) · [English](Real-Device-Test.en)

# 🧪 Real-Device Test

> This can only be done on the Mac that's plugged into the campus network. The dev machine (Environment A) only does compilation, unit tests, and mock-gateway runs; this flow assumes you're sitting at **the Mac with a campus wired connection** (Environment B).

## 0. Preparation

```bash
# On the dev machine, build a universal binary and copy it to the real device
make release-probe
#   → .build/apple/Products/Release/jlugate-probe
lipo -info .build/apple/Products/Release/jlugate-probe
```

The real device only needs this one binary + a terminal; **no Xcode required**.

## 1. Read-only diagnostics first (3 seconds, doesn't affect your connection)

```bash
./jlugate-probe --interfaces
./jlugate-probe --route-check
```

Confirm four things:

| What to check | Expected | If wrong |
|---|---|---|
| Wired NIC MAC | Matches what's registered with the school | Re-register after changing NIC/port |
| `ConfigMethod` | `Manual` | If DHCP, must switch to manual first, or auth will fail |
| Route egress | Physical interface (e.g. `en7`) | If `utunN` → a proxy has taken over the campus-network range |
| Default gateway | The one in your records | Mismatch means network params were copied wrong |

Three more raw commands (paste results back for credibility):

```bash
sudo lsof -nP -iUDP:61440     # Who's holding the auth port
arp -an | grep 10.100.61.3    # Is the gateway in ARP
scutil --dns | grep nameserver | head -5
```

## 2. Detect link (sends 1 challenge, no auth)

```bash
./jlugate-probe --detect
```

## 3. Login + keepalive

```bash
./jlugate-probe --login \
    --account <student-id> --password <password> --mac <registered-MAC> --seconds 60
```

## Pass criteria

**Logs in and stays connected for 10 minutes without dropping** ✅.

Paste the terminal output and `tcpdump -i en7 -n "udp port 61440"` capture back. Full flow: [docs/runbook.md](https://github.com/yzsm385/JLUGate/blob/main/docs/runbook.md).

> ⚠️ **Redact before pasting** logs and captures—no plaintext passwords, no raw student IDs. Redaction rules: [SECURITY.md](https://github.com/yzsm385/JLUGate/blob/main/SECURITY.md).
