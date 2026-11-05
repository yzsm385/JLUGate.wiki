🌐 [中文](Quick-Start) · [English](Quick-Start.en)

# 🚀 Quick Start

## make commands

```bash
make test            # 193 unit tests (encoder golden vectors + state machine + channels + probe/routing/web-auth/route guard)
make self-test       # Full flow against a mock gateway on 127.0.0.1: challenge → login → keepalive
make portal-self-test# Against a mock portal on 127.0.0.1: 302 → login page → POST → 204
make ci              # The above three + privacy scan (matches GitHub Actions)
make dump-login      # Print the 342-byte login packet offline for manual offset verification
```

## Read-only diagnostics (no system changes, safe to run anytime)

```bash
swift run jlugate-probe --interfaces     # NIC / MAC / IPv4
swift run jlugate-probe --route-check    # Is the 10.100.61.3 egress TUN-hijacked? Is ConfigMethod Manual?
swift run jlugate-probe --detect         # Only detect which link to use (1 challenge packet, no auth; for real devices)
swift run jlugate-probe --net-detail     # NIC / route / DNS / VPN snapshot, each field with a plain-language note
swift run jlugate-probe --ping           # Gateway and public latency (direct vs default egress incl. VPN)
swift run jlugate-probe --speed          # Download speed test (direct vs VPN)
```

> These commands are **read-only**; they don't change system state and can be run anytime.
