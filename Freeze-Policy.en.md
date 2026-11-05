🌐 [中文](Freeze-Policy) · [English](Freeze-Policy.en)

# ❄️ Freeze Policy

The login/connection chain has been verified working. Since 0.3.6, **this code is frozen**.

## Protected files (11)

**JLUGateNet (6)**
- `Sources/JLUGateNet/DrcomEngine.swift`
- `Sources/JLUGateNet/AuthCoordinator.swift`
- `Sources/JLUGateNet/DatagramChannel.swift`
- `Sources/JLUGateNet/BSDChannel.swift`
- `Sources/JLUGateNet/NWChannel.swift`
- `Sources/JLUGateNet/InterfaceResolver.swift`

**JLUGateCore (5)**
- `Sources/JLUGateCore/DrcomCodec.swift`
- `Sources/JLUGateCore/PacketLayout.swift`
- `Sources/JLUGateCore/DrcomPacket.swift`
- `Sources/JLUGateCore/MD5.swift`

## Rules

1. Changes to UI, copy, sites, colleges, health checks, etc. **must not touch the above files**;
2. When a connection-path change is genuinely needed:
   - It must be a **standalone commit** with a message starting with `[CONN]`;
   - `docs/connection-freeze.sha256` must be updated simultaneously (signaling "I know I'm touching the connection");
   - `make ci` must pass, with real-device verification results attached;
3. `make ci` automatically runs `scripts/connection-guard.sh`: if a protected file's hash doesn't match the frozen record and the freeze list hasn't been updated, the build fails.

## Confirmed failure modes (documented to avoid repeating)

| Symptom | Root cause |
|---|---|
| Persistent `ldap auth error` / `0x15` | Startup read **stale password** into memory; connect() treated it as "this session's input"; the old password never succeeded |
| Can't connect after update | Config decode failed silently; account/gateway became empty |
| Auto-mode picked wireless | Port selection interfered by "force wired / stale lock" rules |
