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
| **Run** | [#36 · view run](https://github.com/onlyactions/vpngate-monitor/actions/runs/48618526032) · 2026-12-10 18:38:48 UTC · trigger: `schedule` |
| **Servers fetched (unique)** | **91** |
| **Duplicates removed** | 0 exact + 2 same-IP |
| **Servers tested** | **2,026 of 2,026** — all 91 current + 1,935 historical (every server seen in the API within 30 days) |
| **✅ Verified alive** (tunnel up + egress proven) | **410** — 31 from the current list + 379 historical ♻️ |
| **❌ Dead / unusable** | 1,616 |
| **Usability** | **34.1%** of everything VPN Gate lists right now actually works |
| **⚡ Measured download (avg / median / max)** | **12.3 / 13.7 / 35.1 Mbps** |
| **⚡ Measured upload (avg / max)** | **2.2 / 10.2 Mbps** |
| **🧼 Exit IP reputation** | **86** unflagged ('clean') · **407** residential · **3** mobile · rest datacenter/flagged |
| **🚀 Fastest verified** | **vpn422016110** · 🇯🇵 Japan · **35.1 Mbps** |
| **🧭 Exit-country mismatches** | 4 (server exits somewhere else than it claims) |
| **🤝 Handshake time (alive, avg)** | 3.2 s |

## 🚀 Fastest verified servers

Each row is fully described by its display name (see [How to read the names](#-how-to-read-the-names) below): country, ISP + AS of the **verified exit IP**, measured download/upload speed, the exit IP itself and its reputation.

```text
1. 🇯🇵 JP | Sony Network AS2527 | ↓35.1 ↑4.7Mbps | 164.70.156.68 | RES·Flag  (vpn422016110)
2. 🇯🇵 JP | ASAHI Net AS4685 | ↓33.0 ↑2.2Mbps | 138.64.97.146 | RES·Flag  (vpn821116418)
3. 🇯🇵 JP | TOKAI Communications AS10010 | ↓31.3 ↑4.2Mbps | 112.139.139.111 | RES·Flag  (vpn376257253)
4. 🇯🇵 JP | ARTERIA Networks AS2519 | ↓31.2 ↑4.1Mbps | 133.32.180.119 | RES·Clean  (vpn273958916)
5. 🇯🇵 JP | Sony Network AS2527 | ↓29.0 ↑2.6Mbps | 118.240.250.95 | RES·Flag  (vpn724833364)
6. 🇵🇹 PT | Vodafone Portugal AS12353 | ↓28.9 ↑3.8Mbps | 95.136.48.11 | RES·Flag  (vpn407307981)
7. 🇰🇷 KR | Korea Telecom AS4766 | ↓28.7 ↑3.7Mbps | 220.125.128.62 | RES·Flag  (vpn980553333)
8. 🇰🇷 KR | Korea Telecom AS4766 | ↓28.6 ↑3.7Mbps | 211.221.198.244 | RES·Flag  (vpn311787559)
9. 🇰🇷 KR | Korea Telecom AS4766 | ↓27.8 ↑3.6Mbps | 175.199.193.131 | RES·Flag  (vpn737724616)
10. 🇯🇵 JP | NTT Communications AS4713 | ↓26.8 ↑3.8Mbps | 121.113.6.228 | RES·Flag  (vpn284736039)
```

| # | Server | Country | Endpoint | Exit IP (verified) | ISP · AS · rep | Measured ↓ | Measured ↑ | Claimed ↓ | Score |
|---:|---|---|---|---|---|---:|---:|---:|---:|
| 1 | `vpn422016110` | 🇯🇵 JP | `164.70.156.68:1195`/udp | `164.70.156.68` | Sony Network AS2527 RES·Flag | **35.1 Mbps** | 4.7 Mbps | 849.7 Mbps | 644,148 |
| 2 | `vpn821116418` | 🇯🇵 JP | `138.64.97.146:21635`/udp | `138.64.97.146` | ASAHI Net AS4685 RES·Flag | **33.0 Mbps** | 2.2 Mbps | 741.3 Mbps | 1,419,159 |
| 3 | `vpn376257253` | 🇯🇵 JP | `112.139.139.111:1585`/udp | `112.139.139.111` | TOKAI Communications AS10010 RES·Flag | **31.3 Mbps** | 4.2 Mbps | 502.5 Mbps | 1,455,491 |
| 4 | `vpn273958916` | 🇯🇵 JP | `133.32.180.119:5642`/udp | `133.32.180.119` | ARTERIA Networks AS2519 RES·Clean | **31.2 Mbps** | 4.1 Mbps | 258.0 Mbps | 954,539 |
| 5 | `vpn724833364` | 🇯🇵 JP | `118.240.250.95:1343`/udp | `118.240.250.95` | Sony Network AS2527 RES·Flag | **29.0 Mbps** | 2.6 Mbps | 148.1 Mbps | 1,442,397 |
| 6 | `vpn407307981` | 🇵🇹 PT | `95.136.48.11:1779`/udp | `95.136.48.11` | Vodafone Portugal AS12353 RES·Flag | **28.9 Mbps** | 3.8 Mbps | 210.5 Mbps | 630,386 |
| 7 | `vpn980553333` | 🇰🇷 KR | `220.125.128.62:1959`/udp | `220.125.128.62` | Korea Telecom AS4766 RES·Flag | **28.7 Mbps** | 3.7 Mbps | 114.1 Mbps | 745,785 |
| 8 | `vpn311787559` | 🇰🇷 KR | `211.221.198.244:1317`/udp | `211.221.198.244` | Korea Telecom AS4766 RES·Flag | **28.6 Mbps** | 3.7 Mbps | 72.3 Mbps | 1,393,914 |
| 9 | `vpn737724616` | 🇰🇷 KR | `175.199.193.131:1419`/udp | `175.199.193.131` | Korea Telecom AS4766 RES·Flag | **27.8 Mbps** | 3.6 Mbps | 21.4 Mbps | 821,133 |
| 10 | `vpn284736039` | 🇯🇵 JP | `121.113.6.228:1966`/udp | `121.113.6.228` | NTT Communications AS4713 RES·Flag | **26.8 Mbps** | 3.8 Mbps | 93.9 Mbps | 703,434 |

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
| 1 | `public-vpn-58` | 🇯🇵 JP | 3,016,743 | 580.6 Mbps | 6.1 Mbps | 1.5 Mbps | 172 | 47.5 d | 2weeks |
| 2 | `public-vpn-228` | 🇯🇵 JP | 2,951,023 | 183.0 Mbps | 8.5 Mbps | 0.8 Mbps | 100 | 42.2 d | 2weeks |
| 3 | `public-vpn-81` | 🇯🇵 JP | 2,928,348 | 225.2 Mbps | 5.0 Mbps | 2.5 Mbps | 133 | 44.3 d | 2weeks |
| 4 | `public-vpn-237` | 🇯🇵 JP | 2,923,473 | 257.7 Mbps | 5.5 Mbps | 0.2 Mbps | 96 | 33.9 d | 2weeks |
| 5 | `public-vpn-79` | 🇯🇵 JP | 2,871,092 | 246.9 Mbps | 5.9 Mbps | 2.4 Mbps | 53 | 35.9 d | 2weeks |
| 6 | `public-vpn-202` | 🇯🇵 JP | 2,849,321 | 236.5 Mbps | 5.0 Mbps | 0.8 Mbps | 78 | 23.9 d | 2weeks |
| 7 | `public-vpn-98` | 🇯🇵 JP | 2,782,162 | 252.1 Mbps | 17.5 Mbps | 0.5 Mbps | 151 | 44.3 d | 2weeks |
| 8 | `public-vpn-159` | 🇯🇵 JP | 2,780,494 | 275.9 Mbps | 9.6 Mbps | 0.6 Mbps | 51 | 37.9 d | 2weeks |
| 9 | `public-vpn-75` | 🇯🇵 JP | 2,771,285 | 267.5 Mbps | 2.4 Mbps | 2.4 Mbps | 74 | 34.9 d | 2weeks |
| 10 | `public-vpn-82` | 🇯🇵 JP | 2,745,812 | 269.7 Mbps | 2.8 Mbps | 0.3 Mbps | 92 | 31.3 d | 2weeks |

## 🌍 Countries

| Country | Servers | Verified alive | Best measured ↓ | Fastest server |
|---|---:|---:|---:|---|
| 🇯🇵 Japan (JP) | 863 | 213 | 35.1 Mbps | `vpn422016110` |
| 🇰🇷 Korea Republic of (KR) | 707 | 158 | 28.7 Mbps | `vpn980553333` |
| 🇷🇺 Russian Federation (RU) | 183 | 12 | 14.3 Mbps | `vpn908098700` |
| 🇹🇭 Thailand (TH) | 104 | 2 | 18.5 Mbps | `vpn640380829` |
| 🇺🇸 United States (US) | 44 | 3 | 17.1 Mbps | `vpn167065968` |
| 🇻🇳 Viet Nam (VN) | 34 | 5 | 14.5 Mbps | `vpn950656919` |
| 🇦🇺 Australia (AU) | 10 | 1 | 2.2 Mbps | `vpn792900172` |
| 🇮🇩 Indonesia (ID) | 6 | 2 | 9.3 Mbps | `vpn104-cyberdewata` |
| 🇦🇷 Argentina (AR) | 5 | 0 | 0.0 Mbps | `` |
| 🇨🇦 Canada (CA) | 5 | 2 | 22.7 Mbps | `vpn111017151` |
| 🇵🇪 Peru (PE) | 5 | 1 | 0.3 Mbps | `vpn378459626` |
| 🇧🇷 Brazil (BR) | 4 | 0 | 0.0 Mbps | `` |
| 🇮🇳 India (IN) | 4 | 1 | 0.4 Mbps | `vpn359610091` |
| 🇲🇽 Mexico (MX) | 4 | 1 | 20.9 Mbps | `cetsssa` |
| 🇦🇪 United Arab Emirates (AE) | 3 | 0 | 0.0 Mbps | `` |
| 🇬🇧 United Kingdom (GB) | 3 | 0 | 0.0 Mbps | `` |
| 🇭🇰 Hong Kong (HK) | 3 | 1 | 1.0 Mbps | `vpn942711940` |
| 🇭🇷 Croatia (LOCAL Name: Hrvatska) (HR) | 3 | 1 | 0.8 Mbps | `vpn962496160` |
| 🇳🇿 New Zealand (NZ) | 3 | 1 | 26.8 Mbps | `vpn640114063` |
| 🇵🇦 Panama (PA) | 3 | 1 | 6.4 Mbps | `vpn743273359` |
| 🇨🇳 China (CN) | 2 | 0 | 0.0 Mbps | `` |
| 🇨🇴 Colombia (CO) | 2 | 0 | 0.0 Mbps | `` |
| 🇪🇨 Ecuador (EC) | 2 | 0 | 0.0 Mbps | `` |
| 🇮🇹 Italy (IT) | 2 | 0 | 0.0 Mbps | `` |
| 🇳🇱 Netherlands (NL) | 2 | 0 | 0.0 Mbps | `` |
| 🇷🇴 Romania (RO) | 2 | 0 | 0.0 Mbps | `` |
| 🇸🇪 Sweden (SE) | 2 | 0 | 0.0 Mbps | `` |
| 🇻🇪 Venezuela (VE) | 2 | 0 | 0.0 Mbps | `` |
| 🇨🇭 Switzerland (CH) | 1 | 0 | 0.0 Mbps | `` |
| 🇩🇪 Germany (DE) | 1 | 0 | 0.0 Mbps | `` |
| 🇫🇷 France (FR) | 1 | 0 | 0.0 Mbps | `` |
| 🇬🇩 Grenada (GD) | 1 | 1 | 8.1 Mbps | `diamondgnd` |
| 🇬🇪 Georgia (GE) | 1 | 1 | 18.9 Mbps | `vpn664022988` |
| 🇮🇷 Iran (ISLAMIC Republic Of) (IR) | 1 | 0 | 0.0 Mbps | `` |
| 🇯🇴 Jordan (JO) | 1 | 0 | 0.0 Mbps | `` |
| 🇰🇬 Kyrgyzstan (KG) | 1 | 1 | 9.8 Mbps | `vpn571765258` |
| 🇲🇲 Myanmar (MM) | 1 | 1 | 4.5 Mbps | `vpn192397778` |
| 🇵🇭 Philippines (PH) | 1 | 0 | 0.0 Mbps | `` |
| 🇵🇸 Palestinian Territory Occupied (PS) | 1 | 0 | 0.0 Mbps | `` |
| 🇵🇹 Portugal (PT) | 1 | 1 | 28.9 Mbps | `vpn407307981` |
| … | +2 more countries | | | |

## 🕵️ Claim vs. reality

The VPN Gate `Speed` field is whatever the server *claims*. Here is the truth, measured through a live tunnel — the hall of shame (claimed ≫ delivered):

| Server | Country | Claims | Delivers | Reality ratio |
|---|---|---:|---:|---:|
| `vpn184169581` | 🇯🇵 JP | 710 Mbps | 0.3 Mbps | 0% |
| `vpn718496341` | 🇯🇵 JP | 120 Mbps | 0.1 Mbps | 0% |
| `vpn419941365` | 🇯🇵 JP | 853 Mbps | 1.0 Mbps | 0% |
| `vpn359610091` | 🇮🇳 IN | 308 Mbps | 0.4 Mbps | 0% |
| `public-vpn-229` | 🇯🇵 JP | 206 Mbps | 0.3 Mbps | 0% |
| `public-vpn-232` | 🇯🇵 JP | 230 Mbps | 0.4 Mbps | 0% |
| `vpn107502003` | 🇯🇵 JP | 812 Mbps | 1.5 Mbps | 0% |
| `vpn158072336` | 🇰🇷 KR | 191 Mbps | 0.3 Mbps | 0% |
| `vpn378459626` | 🇵🇪 PE | 153 Mbps | 0.3 Mbps | 0% |
| `public-vpn-238` | 🇯🇵 JP | 568 Mbps | 1.1 Mbps | 0% |

Most honest of this round: `vpn737724616` (28 Mbps), `vpn230691282` (19 Mbps), `vpn578034962` (18 Mbps), `vpn633946009` (18 Mbps), `vpn370723894` (19 Mbps).

## 🧭 Exit-country mismatches

These servers are listed under one country but your traffic **actually exits somewhere else** (verified via Cloudflare's geo view of the exit IP) — useful to know before you trust one:

| Server | Claims | Actually exits via | Exit IP | Measured ↓ |
|---|---|---|---|---:|
| `vpn127728667` | 🇷🇺 RU | 🇺🇦 UA | `109.110.90.244` | 3.6 Mbps |
| `vpn192397778` | 🇲🇲 MM | 🇮🇳 IN | `167.103.2.105` | 4.5 Mbps |
| `vpn962496160` | 🇭🇷 HR | 🇧🇬 BG | `150.40.105.24` | 0.8 Mbps |
| `vpn569352061` | 🇯🇵 JP | 🇺🇸 US | `149.22.84.143` | 1.5 Mbps |

## 📈 History

Alive % trend (last 46 runs): `██▇▆▆▁▅▅▄▄▄█▄▅▄▄▄▄▄▄▃▃▃▃▃▃▃▂▃▂▂▃▂▂▂▂▂▂▂▁▁▂▂▂▁▁`

Avg measured speed (Mbps): `▄▅▁▅▁▆▅▄▁▃▁▄▃▄▄▅▅██▄▅█▃▇▄▂▅▅▆▅▆█▆▆█▃██▃▃▇▃▃▇▃▂`

| Run at | Fetched | Alive | Alive % | Avg ↓ | Max ↓ | Avg ↑ | Mismatches |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-09 17:05:20 UTC | 97 | 476 | 24% | 10.1 | 30.8 | 1.8 | 2 |
| 2026-12-08 14:43:42 UTC | 95 | 595 | 29% | 10.3 | 39.4 | 1.7 | 4 |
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
*Auto-generated by [run #36](https://github.com/onlyactions/vpngate-monitor/actions/runs/48618526032) at 2026-12-10 18:54:15 UTC. Next scheduled run: daily 03:23 UTC.*
