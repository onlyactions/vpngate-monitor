# 🛡️ VPN Gate Monitor

> **Daily** this repo fetches the complete public [VPN Gate](https://www.vpngate.net/en/) server list, **cleans, deduplicates and archives** it — and then does the part that matters: it **opens a real OpenVPN tunnel to every single listed server**, verifies that traffic genuinely exits through it, checks *where* it exits and **who operates that exit** (ISP, AS, IP reputation), and measures real download **and upload** throughput.
>
> **Everything below this line is the auto-generated living report. No hand-edited numbers.**

[![pipeline](https://github.com/onlyactions/vpngate-monitor/actions/workflows/vpngate.yml/badge.svg)](https://github.com/onlyactions/vpngate-monitor/actions/workflows/vpngate.yml)
[![servers tracked](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fonlyactions%2Fvpngate-monitor%2Fmain%2Fbadges%2Fservers.json)](https://raw.githubusercontent.com/onlyactions/vpngate-monitor/main/badges/servers.json)
[![verified alive](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fonlyactions%2Fvpngate-monitor%2Fmain%2Fbadges%2Falive.json)](https://raw.githubusercontent.com/onlyactions/vpngate-monitor/main/badges/alive.json)
[![avg measured ↓](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fonlyactions%2Fvpngate-monitor%2Fmain%2Fbadges%2Fspeed.json)](https://raw.githubusercontent.com/onlyactions/vpngate-monitor/main/badges/speed.json)
[![avg measured ↑](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fonlyactions%2Fvpngate-monitor%2Fmain%2Fbadges%2Fup-speed.json)](https://raw.githubusercontent.com/onlyactions/vpngate-monitor/main/badges/up-speed.json)
[![clean exits](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fonlyactions%2Fvpngate-monitor%2Fmain%2Fbadges%2Fclean.json)](https://raw.githubusercontent.com/onlyactions/vpngate-monitor/main/badges/clean.json)
[![last run](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fonlyactions%2Fvpngate-monitor%2Fmain%2Fbadges%2Fupdated.json)](https://raw.githubusercontent.com/onlyactions/vpngate-monitor/main/badges/updated.json)

## 📊 Latest results

| | |
|---|---|
| **Run** | [#34 · view run](https://github.com/onlyactions/vpngate-monitor/actions/runs/48084711587) · 2026-12-08 14:43:42 UTC · trigger: `schedule` |
| **Servers fetched (unique)** | **95** |
| **Duplicates removed** | 0 exact + 0 same-IP |
| **Servers tested** | **2,026 of 2,026** — all 95 current + 1,931 historical (every server seen in the API within 30 days) |
| **✅ Verified alive** (tunnel up + egress proven) | **595** — 53 from the current list + 542 historical ♻️ |
| **❌ Dead / unusable** | 1,431 |
| **Usability** | **55.8%** of everything VPN Gate lists right now actually works |
| **⚡ Measured download (avg / median / max)** | **10.3 / 12.2 / 39.4 Mbps** |
| **⚡ Measured upload (avg / max)** | **1.7 / 5.6 Mbps** |
| **🧼 Exit IP reputation** | **149** unflagged ('clean') · **595** residential · **4** mobile · rest datacenter/flagged |
| **🚀 Fastest verified** | **vpn407307981** · 🇵🇹 Portugal · **39.4 Mbps** |
| **🧭 Exit-country mismatches** | 4 (server exits somewhere else than it claims) |
| **🤝 Handshake time (alive, avg)** | 3.4 s |

## 🚀 Fastest verified servers

Each row is fully described by its display name (see [How to read the names](#-how-to-read-the-names) below): country, ISP + AS of the **verified exit IP**, measured download/upload speed, the exit IP itself and its reputation.

```text
1. 🇵🇹 PT | Vodafone Portugal AS12353 | ↓39.4 ↑5.6Mbps | 95.136.48.11 | RES·Flag  (vpn407307981)
2. 🇯🇵 JP | Sony Network AS2527 | ↓24.3 ↑3.2Mbps | 118.241.135.64 | RES·Flag  (vpn953245126)
3. 🇯🇵 JP | Sony Network AS2527 | ↓24.1 ↑3.1Mbps | 164.70.156.68 | RES·Flag  (vpn422016110)
4. 🇲🇽 MX | Uninet S.A. de C.V AS8151 | ↓23.7 ↑2.1Mbps | 187.149.99.126 | RES·Clean  (cetsssa)
5. 🇯🇵 JP | ASAHI Net AS4685 | ↓23.4 ↑3.1Mbps | 138.64.87.141 | RES·Flag  (vpn367633262)
6. 🇯🇵 JP | SoftBank AS17676 | ↓22.4 ↑2.9Mbps | 60.109.2.15 | RES·Clean  (vpn399531613)
7. 🇯🇵 JP | ARTERIA Networks AS2519 | ↓21.9 ↑2.9Mbps | 133.32.180.119 | RES·Clean  (vpn273958916)
8. 🇯🇵 JP | Sony Network AS2527 | ↓21.7 ↑3.0Mbps | 160.86.192.75 | RES·Flag  (vpn393952557)
9. 🇯🇵 JP | ASAHI Net AS4685 | ↓21.7 ↑2.9Mbps | 138.64.209.183 | RES·Flag  (vpn978449893)
10. 🇯🇵 JP | NTT Communications AS4713 | ↓21.4 ↑2.7Mbps | 153.194.200.162 | RES·Flag  (vpn523128030)
```

| # | Server | Country | Endpoint | Exit IP (verified) | ISP · AS · rep | Measured ↓ | Measured ↑ | Claimed ↓ | Score |
|---:|---|---|---|---|---|---:|---:|---:|---:|
| 1 | `vpn407307981` | 🇵🇹 PT | `95.136.48.11:1779`/udp | `95.136.48.11` | Vodafone Portugal AS12353 RES·Flag | **39.4 Mbps** | 5.6 Mbps | 210.5 Mbps | 630,386 |
| 2 | `vpn953245126` | 🇯🇵 JP | `118.241.135.64:1195`/udp | `118.241.135.64` | Sony Network AS2527 RES·Flag | **24.3 Mbps** | 3.2 Mbps | 967.7 Mbps | 730,531 |
| 3 | `vpn422016110` | 🇯🇵 JP | `164.70.156.68:1195`/udp | `164.70.156.68` | Sony Network AS2527 RES·Flag | **24.1 Mbps** | 3.1 Mbps | 849.7 Mbps | 644,148 |
| 4 | `cetsssa` | 🇲🇽 MX | `187.149.99.126:992`/tcp | `187.149.99.126` | Uninet S.A. de C.V AS8151 RES·Clean | **23.7 Mbps** | 2.1 Mbps | 40.7 Mbps | 555,168 |
| 5 | `vpn367633262` | 🇯🇵 JP | `138.64.87.141:39975`/udp | `138.64.87.141` | ASAHI Net AS4685 RES·Flag | **23.4 Mbps** | 3.1 Mbps | 665.7 Mbps | 670,751 |
| 6 | `vpn399531613` | 🇯🇵 JP | `60.109.2.15:1354`/udp | `60.109.2.15` | SoftBank AS17676 RES·Clean | **22.4 Mbps** | 2.9 Mbps | 368.1 Mbps | 612,995 |
| 7 | `vpn273958916` | 🇯🇵 JP | `133.32.180.119:5642`/udp | `133.32.180.119` | ARTERIA Networks AS2519 RES·Clean | **21.9 Mbps** | 2.9 Mbps | 258.0 Mbps | 954,539 |
| 8 | `vpn393952557` | 🇯🇵 JP | `160.86.192.75:1507`/udp | `160.86.192.75` | Sony Network AS2527 RES·Flag | **21.7 Mbps** | 3.0 Mbps | 319.0 Mbps | 853,182 |
| 9 | `vpn978449893` | 🇯🇵 JP | `138.64.209.183:63331`/udp | `138.64.209.183` | ASAHI Net AS4685 RES·Flag | **21.7 Mbps** | 2.9 Mbps | 255.0 Mbps | 723,358 |
| 10 | `vpn523128030` | 🇯🇵 JP | `153.194.200.162:1265`/udp | `153.194.200.162` | NTT Communications AS4713 RES·Flag | **21.4 Mbps** | 2.7 Mbps | 295.2 Mbps | 1,510,842 |

*Measured = 5 MB download + 512 KB upload through the live tunnel to speed.cloudflare.com. Claimed = the server's self-reported line speed in the VPN Gate API. Exit IP/ISP/reputation are looked up from ip-api after the tunnels close. 'Historical' servers are no longer in the API's current top list but still answered our tunnel — we keep re-testing everything we have ever seen.*

## 🏷️ How to read the names

Every verified server gets a display name that tells you everything about **what you would actually connect to**:

```text
🇩🇪 DE | Contabo AS141995 | ↓12.0 ↑1.2Mbps | 84.247.155.196 | DC·Clean
```

| part | meaning |
|------|---------|
| `🇩🇪 DE` | country of the **verified exit** (not what the server claims) |
| `Contabo AS141995` | ISP / organization operating the exit IP and its autonomous system |
| `↓12.0 ↑1.2Mbps` | download / upload measured through the live tunnel (`?` = test failed) |
| `84.247.155.196` | the verified exit IP — your egress address |
| `DC` | datacenter / hosting IP (most VPN Gate servers) |
| `RES` | residential IP — usually the best bet against bot/VPN blocks |
| `MOB` | mobile / carrier IP (CGNAT) |
| `Clean` | exit not listed in ip-api's proxy/VPN/Tor database |
| `Flag` | exit listed as proxy/VPN — expect streaming blocks |

## ⭐ Top-scored & verified alive

| # | Server | Country | Score | Claimed ↓ | Measured ↓ | Measured ↑ | Sessions | Uptime | Log policy |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | `public-vpn-113` | 🇯🇵 JP | 3,102,913 | 293.5 Mbps | 11.8 Mbps | 2.5 Mbps | 115 | 37.9 d | 2weeks |
| 2 | `public-vpn-195` | 🇯🇵 JP | 2,976,975 | 273.3 Mbps | 0.8 Mbps | 1.4 Mbps | 102 | 42.2 d | 2weeks |
| 3 | `public-vpn-81` | 🇯🇵 JP | 2,928,348 | 225.2 Mbps | 12.8 Mbps | 1.9 Mbps | 133 | 44.3 d | 2weeks |
| 4 | `public-vpn-187` | 🇯🇵 JP | 2,927,471 | 280.8 Mbps | 1.9 Mbps | 1.6 Mbps | 95 | 37.9 d | 2weeks |
| 5 | `public-vpn-258` | 🇯🇵 JP | 2,927,383 | 194.9 Mbps | 6.7 Mbps | 1.3 Mbps | 64 | 16.9 d | 2weeks |
| 6 | `public-vpn-237` | 🇯🇵 JP | 2,923,473 | 257.7 Mbps | 5.3 Mbps | 0.6 Mbps | 96 | 33.9 d | 2weeks |
| 7 | `public-vpn-79` | 🇯🇵 JP | 2,871,092 | 246.9 Mbps | 11.4 Mbps | 1.5 Mbps | 53 | 35.9 d | 2weeks |
| 8 | `public-vpn-202` | 🇯🇵 JP | 2,849,321 | 236.5 Mbps | 9.6 Mbps | 0.7 Mbps | 78 | 23.9 d | 2weeks |
| 9 | `public-vpn-160` | 🇯🇵 JP | 2,839,108 | 290.8 Mbps | 12.1 Mbps | 0.7 Mbps | 153 | 32.9 d | 2weeks |
| 10 | `public-vpn-185` | 🇯🇵 JP | 2,833,369 | 234.7 Mbps | 5.7 Mbps | 0.8 Mbps | 125 | 32.9 d | 2weeks |

## 🌍 Countries

| Country | Servers | Verified alive | Best measured ↓ | Fastest server |
|---|---:|---:|---:|---|
| 🇯🇵 Japan (JP) | 872 | 298 | 24.3 Mbps | `vpn953245126` |
| 🇰🇷 Korea Republic of (KR) | 710 | 263 | 21.0 Mbps | `vpn384923948` |
| 🇷🇺 Russian Federation (RU) | 177 | 8 | 12.3 Mbps | `vpn222838868` |
| 🇹🇭 Thailand (TH) | 98 | 7 | 15.9 Mbps | `vpn921693912` |
| 🇺🇸 United States (US) | 46 | 0 | 0.0 Mbps | `` |
| 🇻🇳 Viet Nam (VN) | 29 | 4 | 10.3 Mbps | `vpn251339137` |
| 🇦🇺 Australia (AU) | 9 | 1 | 0.7 Mbps | `vpn618946778` |
| 🇦🇷 Argentina (AR) | 6 | 0 | 0.0 Mbps | `` |
| 🇨🇦 Canada (CA) | 5 | 1 | 7.6 Mbps | `vpn881516329` |
| 🇮🇩 Indonesia (ID) | 5 | 1 | 0.4 Mbps | `vpn104-cyberdewata` |
| 🇮🇳 India (IN) | 5 | 1 | 0.3 Mbps | `vpn359610091` |
| 🇵🇪 Peru (PE) | 5 | 1 | 18.6 Mbps | `vpn378459626` |
| 🇧🇷 Brazil (BR) | 4 | 0 | 0.0 Mbps | `` |
| 🇬🇧 United Kingdom (GB) | 4 | 0 | 0.0 Mbps | `` |
| 🇲🇽 Mexico (MX) | 4 | 1 | 23.7 Mbps | `cetsssa` |
| 🇦🇪 United Arab Emirates (AE) | 3 | 0 | 0.0 Mbps | `` |
| 🇪🇨 Ecuador (EC) | 3 | 0 | 0.0 Mbps | `` |
| 🇭🇷 Croatia (LOCAL Name: Hrvatska) (HR) | 3 | 3 | 1.5 Mbps | `vpn457795651` |
| 🇳🇿 New Zealand (NZ) | 3 | 0 | 0.0 Mbps | `` |
| 🇵🇦 Panama (PA) | 3 | 0 | 0.0 Mbps | `` |
| 🇻🇪 Venezuela (VE) | 3 | 0 | 0.0 Mbps | `` |
| 🇨🇳 China (CN) | 2 | 0 | 0.0 Mbps | `` |
| 🇨🇴 Colombia (CO) | 2 | 0 | 0.0 Mbps | `` |
| 🇭🇰 Hong Kong (HK) | 2 | 1 | 0.6 Mbps | `vpn942711940` |
| 🇮🇹 Italy (IT) | 2 | 0 | 0.0 Mbps | `` |
| 🇳🇱 Netherlands (NL) | 2 | 0 | 0.0 Mbps | `` |
| 🇵🇭 Philippines (PH) | 2 | 1 | 0.8 Mbps | `vpn269589023` |
| 🇷🇴 Romania (RO) | 2 | 1 | 0.4 Mbps | `opengw` |
| 🇸🇪 Sweden (SE) | 2 | 0 | 0.0 Mbps | `` |
| 🇹🇼 Taiwan (TW) | 2 | 0 | 0.0 Mbps | `` |
| 🇨🇭 Switzerland (CH) | 1 | 0 | 0.0 Mbps | `` |
| 🇩🇪 Germany (DE) | 1 | 0 | 0.0 Mbps | `` |
| 🇫🇷 France (FR) | 1 | 0 | 0.0 Mbps | `` |
| 🇬🇩 Grenada (GD) | 1 | 1 | 8.9 Mbps | `diamondgnd` |
| 🇮🇷 Iran (ISLAMIC Republic Of) (IR) | 1 | 0 | 0.0 Mbps | `` |
| 🇯🇴 Jordan (JO) | 1 | 0 | 0.0 Mbps | `` |
| 🇰🇬 Kyrgyzstan (KG) | 1 | 1 | 6.7 Mbps | `vpn571765258` |
| 🇲🇲 Myanmar (MM) | 1 | 0 | 0.0 Mbps | `` |
| 🇵🇸 Palestinian Territory Occupied (PS) | 1 | 0 | 0.0 Mbps | `` |
| 🇵🇹 Portugal (PT) | 1 | 1 | 39.4 Mbps | `vpn407307981` |
| … | +1 more countries | | | |

## 🕵️ Claim vs. reality

The VPN Gate `Speed` field is whatever the server *claims*. Here is the truth, measured through a live tunnel — the hall of shame (claimed ≫ delivered):

| Server | Country | Claims | Delivers | Reality ratio |
|---|---|---:|---:|---:|
| `vpn239399759` | 🇯🇵 JP | 713 Mbps | 0.2 Mbps | 0% |
| `vpn562153292` | 🇯🇵 JP | 473 Mbps | 0.2 Mbps | 0% |
| `vpn517964018` | 🇰🇷 KR | 87 Mbps | 0.1 Mbps | 0% |
| `opengw` | 🇷🇴 RO | 608 Mbps | 0.4 Mbps | 0% |
| `vpn771151831` | 🇰🇷 KR | 43 Mbps | 0.0 Mbps | 0% |
| `vpn223739166` | 🇰🇷 KR | 769 Mbps | 0.7 Mbps | 0% |
| `vpn359610091` | 🇮🇳 IN | 308 Mbps | 0.3 Mbps | 0% |
| `vpn472453679` | 🇯🇵 JP | 595 Mbps | 0.8 Mbps | 0% |
| `vpn618946778` | 🇦🇺 AU | 493 Mbps | 0.7 Mbps | 0% |
| `public-vpn-235` | 🇯🇵 JP | 285 Mbps | 0.5 Mbps | 0% |

Most honest of this round: `vpn766662555` (8 Mbps), `vpn890053288` (12 Mbps), `vpn737724616` (20 Mbps), `vpn230691282` (13 Mbps), `vpn611925402` (11 Mbps).

## 🧭 Exit-country mismatches

These servers are listed under one country but your traffic **actually exits somewhere else** (verified via Cloudflare's geo view of the exit IP) — useful to know before you trust one:

| Server | Claims | Actually exits via | Exit IP | Measured ↓ |
|---|---|---|---|---:|
| `opengw` | 🇷🇴 RO | 🇯🇵 JP | `187.15.136.96` | 0.4 Mbps |
| `vpn962496160` | 🇭🇷 HR | 🇧🇬 BG | `150.40.105.24` | 1.3 Mbps |
| `vpn457795651` | 🇭🇷 HR | 🇧🇬 BG | `150.40.105.20` | 1.5 Mbps |
| `vpn981204829` | 🇭🇷 HR | 🇧🇬 BG | `150.40.105.12` | 1.3 Mbps |

## 📈 History

Alive % trend (last 44 runs): `██▇▆▆▁▄▅▄▃▄█▄▄▄▄▄▄▃▃▃▃▃▂▃▂▂▂▂▁▂▂▂▁▁▁▁▁▁▁▁▁▂▁`

Avg measured speed (Mbps): `▄▅▁▅▁▆▅▄▁▃▁▄▃▄▄▅▅██▄▅█▃▇▄▂▅▅▆▅▆█▆▆█▃██▃▃▇▃▃▇`

| Run at | Fetched | Alive | Alive % | Avg ↓ | Max ↓ | Avg ↑ | Mismatches |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-07 13:54:54 UTC | 97 | 642 | 32% | 13.7 | 33.8 | 2.4 | 6 |
| 2026-12-06 12:17:37 UTC | 95 | 687 | 34% | 10.5 | 50.9 | 1.8 | 3 |
| 2026-12-05 12:19:41 UTC | 96 | 639 | 32% | 10.8 | 24.8 | 1.8 | 3 |
| 2026-12-04 04:38:29 UTC | 97 | 576 | 29% | 14.2 | 81.8 | 2.5 | 5 |
| 2026-12-03 02:46:26 UTC | 90 | 545 | 29% | 10.8 | 24.7 | 1.8 | 3 |
| 2026-12-01 05:32:41 UTC | 92 | 582 | 32% | 11.1 | 35.2 | 1.9 | 0 |
| 2026-11-30 04:43:49 UTC | 98 | 566 | 31% | 15.0 | 57.9 | 2.7 | 0 |
| 2026-11-29 04:26:13 UTC | 93 | 544 | 31% | 14.4 | 131.3 | 2.5 | 1 |
| 2026-11-28 04:25:34 UTC | 99 | 551 | 32% | 11.0 | 46.6 | 1.9 | 0 |
| 2026-11-27 04:31:15 UTC | 95 | 536 | 33% | 15.0 | 38.4 | 2.7 | 1 |
| 2026-11-26 04:32:13 UTC | 94 | 533 | 34% | 12.9 | 63.8 | 2.3 | 0 |
| 2026-11-25 04:34:32 UTC | 95 | 524 | 34% | 12.8 | 52.4 | 2.2 | 1 |
| 2026-11-24 14:41:04 UTC | 95 | 550 | 36% | 14.6 | 38.0 | 2.5 | 2 |
| 2026-11-24 14:29:24 UTC | 94 | 505 | 35% | 13.2 | 31.7 | 0.0 | 1 |
| 2026-11-24 04:29:47 UTC | 87 | 452 | 33% | 12.1 | 39.7 | 0.0 | 1 |

## ⚙️ How the pipeline works

```mermaid
flowchart LR
    C["cron: daily 03:23 UTC"] --> F["fetch vpngate.net CSV API"]
    F --> L["log raw + meta"]
    L --> CL["clean + type-check"]
    CL --> D["dedupe hostname + IP"]
    D --> A["archive .csv.gz snapshot"]
    D --> T["REAL test: OpenVPN tunnel per server<br/>egress + geo + throughput"]
    T --> R["report: README + badges + history"]
    R --> P["commit and push"]
```

1. **Fetch** — `GET /api/iphone/` with retries and endpoint fallback; responses are validated (the API sometimes serves an empty placeholder page to datacenter IPs) and the raw bytes are logged and hashed (sha256).
2. **Clean** — parse the special CSV (`*vpn_servers` marker, `#`-prefixed header), type-check every numeric field, validate IPs, drop broken rows, strip noise.
3. **Dedupe** — remove exact `(HostName, IP)` duplicates, then same-IP entries keeping the highest-scoring one.
4. **Archive** — every run writes an immutable gzipped snapshot to `archive/` (auto-pruned to the newest 360 ≈ 90 days).
5. **Test — the real deal.** For **every** server, every run — not just the API's current list, but **the union of every server that has ever appeared** within the 30-day recall window (kept in `data/known_servers.json`): decode the shared VPN Gate OpenVPN template (all servers ship the same CA + dummy client cert — verified), rebuild each server's config with its remembered `(proto, port)`, force it onto a per-worker `tun` device, disable pushed routes, pin two /32 routes through the tunnel to per-worker Cloudflare anycast IPs, wait for *Initialization Sequence Completed*, then verify egress (`cdn-cgi/trace` through the tunnel must return a foreign exit IP + real exit country), measure a 5 MB download and a 512 KB upload through the same tunnel, and — once all tunnels are down — batch-lookup every verified exit IP at ip-api to add the ISP, AS and IP-reputation flags (datacenter / residential / mobile / proxy-DB) that you see in the display names. Up to 48 isolated tunnels run in parallel; a server that never completes the handshake is hard-killed after 25 s.
6. **Report** — this README, six live badges, `latest.json`, `summary.json` and the `history.jsonl` log are regenerated and committed by `github-actions[bot]`.

## 📁 Data files & programmatic use

All results are in this repo — hotlink them straight from `https://github.com/onlyactions/vpngate-monitor`:

- [`data/latest.json`](https://raw.githubusercontent.com/onlyactions/vpngate-monitor/main/data/latest.json) — the merged dataset: every cleaned server + its latest real test result
- [`data/servers_clean.csv`](https://raw.githubusercontent.com/onlyactions/vpngate-monitor/main/data/servers_clean.csv) — cleaned, deduplicated server list (no bulky config blobs)
- [`data/summary.json`](https://raw.githubusercontent.com/onlyactions/vpngate-monitor/main/data/summary.json) — compact run summary with failure breakdown
- [`data/history.jsonl`](https://raw.githubusercontent.com/onlyactions/vpngate-monitor/main/data/history.jsonl) — one JSON line per run, append-only
- [`archive/`](https://github.com/onlyactions/vpngate-monitor/tree/main/archive) — immutable gzipped snapshots of every run
- full logs, raw API response and per-server error details are attached to each [Actions run](https://github.com/onlyactions/vpngate-monitor/actions) as artifacts (30-day retention)

Grab a working VPN right now:

```bash
curl -s https://raw.githubusercontent.com/onlyactions/vpngate-monitor/main/data/latest.json \
  | python3 -c "import json,sys;[print(s['IP'],s['CountryShort'],s['test']['download_mbps'],'Mbps') for s in json.load(sys.stdin) if s['test'] and s['test']['alive']]" \
  | sort -k3 -nr | head
```

Field units: `Score` points · `Ping` ms · `Speed` bit/s (self-reported) · `Uptime` ms · `TotalUsers` count · `TotalTraffic` bytes · `download_mbps` / `upload_mbps` Mbps (measured through the tunnel) · `exit_*` = ISP/AS/city/reputation of the verified exit IP · `display_name` = the full-descriptor name.

## 🔬 Methodology & caveats

- **Real tunnels, not CSV checks.** A server only counts as alive if OpenVPN completed its handshake *and* an HTTPS request bound to the tunnel egressed with a foreign IP. A server whose tunnel silently black-holes traffic fails the egress step and is reported dead.
- **No DNS through the VPN.** Test destinations are pinned with `curl --resolve` to per-worker Cloudflare anycast addresses, so a broken/hijacking VPN DNS can never fake a success.
- **Throughput** is one 5 MB download plus one 512 KB upload to `speed.cloudflare.com` through the live tunnel — a sample, not a lab measurement.
- **Vantage point**: GitHub Actions runners (Azure, usually US/EU). A server that is slow from there may be fast from your country, and vice versa.
- **Fairness**: volunteer servers are shared — measured speeds dip when many clients are connected (`NumVpnSessions` is listed).
- **Security**: test traffic is TLS to Cloudflare only; we never send anything sensitive through volunteer servers. Neither should you — assume the operator can see traffic metadata.

## ⚠️ Disclaimer

- [VPN Gate](https://www.vpngate.net/en/) is an academic experiment by the University of Tsukuba, Japan (Daiyuu Nobori & co). This project is an independent monitor of its public API and is **not affiliated** with it.
- VPN servers are run by volunteers; some keep connection logs (see `LogType`). Use them legally and responsibly; do not route anything private or illegal through them.
- Data is provided **as-is** for research/educational purposes.

## 📄 License

Code: MIT. Data: originates from VPN Gate's public API — respect their terms.

---
*Auto-generated by [run #34](https://github.com/onlyactions/vpngate-monitor/actions/runs/48084711587) at 2026-12-08 14:58:46 UTC. Next scheduled run: daily 03:23 UTC.*
