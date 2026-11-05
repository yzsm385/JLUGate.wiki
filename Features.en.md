🌐 [中文](Features) · [English](Features.en)

# ⚙️ Features

Each module handles one category of pain points.

---

## 🌐 Three-Network Access

One key for all three doors; auto-picks the right one, reconnects on drops.

- **Auto-detects the path**: sends one challenge packet; if it's not the campus network, it sends nothing at all—no blind auth on the public internet.
- **10-second keepalive**: keeps the session alive after login.
- **Exponential-backoff reconnect**: on disconnect it backs off (1s → 2s → 4s …) instead of hammering the gateway.
- **Sleep/wake auto-recovery**: closing and reopening the lid reconnects automatically.
- **Plug/unplug adapt**: wired when plugged in, auto-detects the right path otherwise.
- **MAC-based NIC selection or manual**: the school authenticates by NIC; this helps you match the right identity.

---

## 🔧 Parameters & MAC

The school authenticates by NIC, but the system keeps changing its "face"—this module strips the mask and matches the ID.

- **Authenticates with the factory MAC**: not fooled by system randomization.
- **Shows current / factory / registered MAC side by side**: instantly see which card the school has registered.
- **One-click fill from system readings**: but **only when the NIC is manually configured**—never from DHCP, to avoid copying wrong DHCP-assigned addresses.

---

## 🔖 JLU Quick Links

Scattered campus entrances gathered into one showcase.

- **14 sites in 5 categories**: Study & Academics / Office & Admin / Email / Campus Network / News & Official.
- **Each tagged campus-only / VPN-needed / public**: know whether it opens off-campus.
- **Searchable**: by title / domain / purpose.
- **Opens in system browser**: no embedded WebView, safer.
- **Credential copy for logins**; "copy password" **auto-clears clipboard after 60 seconds**.
- **"My College"**: recognizes college from student ID, 44 colleges searchable, one-click to official site.
- **"Campus portal / today's ads"**: button to open, **never auto-pops**.

> College directory: [CollegeDirectory.swift](https://github.com/yzsm385/JLUGate/blob/main/Sources/JLUGateCore/CollegeDirectory.swift); site directory: [JLUSiteDirectory.swift](https://github.com/yzsm385/JLUGate/blob/main/Sources/JLUGateCore/JLUSiteDirectory.swift). Coverage is incomplete—contributions welcome, see the [contributing guide](https://github.com/yzsm385/JLUGate#参与贡献).

---

## 🩺 Network Health Check

Don't guess at a black box—open it layer by layer: road broken, door closed, or no one home.

- **Can you surf?**: google / brave / duckduckgo / bing / Baidu + academic / OA / mail, per-site attribution.
- **Egress IP from 3 sources**: Cloudflare / ipify / ifconfig.me, with country flags.
- **Self-implemented STUN**: gets the same WebRTC public IP as browsers, no third-party dependency.
- **DNS-leak reverse lookup**: is the resolution exit hijacked by a proxy?
- **Captcha reachability**: reCAPTCHA / domestic mirror / Turnstile / CF challenge pages.
- **IP purity**: multi-source cross-check, residential vs datacenter.
- **Bandwidth tiers**: direct / default egress / local proxy, auto port detection.

---

## 🛤️ Proxy & Routing

Your proxy is a detour that may hijack auth packets; this measures how far apart the two paths are.

- **"Auth-channel latency: direct vs via proxy"**: data-driven, should you add a bypass rule for campus-network ranges?
- **Is the route TUN-hijacked?**: clear verdict.
- **Is ConfigMethod Manual?**: clear verdict.

---

## 🖥️ UI & Status

No jargon—like a savvy friend pointing at the line saying "here's where you are, here's what to do next."

- **Menu-bar resident**, no Dock icon.
- **Plain-language copy**, minimal jargon.
- **Launch watchdog**: crashes once → **safe mode** (no auto-connect, no password read), so you can still open settings.

---

## 🔄 Update & Uninstall

Arrives cleanly, leaves cleanly.

- **In-app update check**: new versions download → quit → replace → relaunch, no manual overwrite.
- **Uninstall script**: removes app, config, logs, and keychain entries—no residue.

---

## 🔒 Restraint

It minds its own business and doesn't touch what it shouldn't.

- **JLU.WIFI goes through the system browser**: the app never handles plaintext passwords, no DOM ops or auto-fill.
- **Pre-checks only advise, never block**: the server decides whether to allow access; the app doesn't decide for you.
