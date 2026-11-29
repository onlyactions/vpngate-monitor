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
| **Run** | [#26 · view run](https://github.com/onlyactions/vpngate-monitor/actions/runs/46224762375) · 2026-11-29 04:26:13 UTC · trigger: `schedule` |
| **Servers fetched (unique)** | **93** |
| **Duplicates removed** | 0 exact + 1 same-IP |
| **Servers tested** | **1,756 of 1,756** — all 93 current + 1,663 historical (every server seen in the API within 30 days) |
| **✅ Verified alive** (tunnel up + egress proven) | **544** — 59 from the current list + 485 historical ♻️ |
| **❌ Dead / unusable** | 1,212 |
| **Usability** | **63.4%** of everything VPN Gate lists right now actually works |
| **⚡ Measured download (avg / median / max)** | **14.4 / 15.9 / 131.3 Mbps** |
| **⚡ Measured upload (avg / max)** | **2.5 / 15.9 Mbps** |
| **🧼 Exit IP reputation** | **153** unflagged ('clean') · **544** residential · **4** mobile · rest datacenter/flagged |
| **🚀 Fastest verified** | **vpn407625834** · 🇺🇸 United States · **131.3 Mbps** |
| **🧭 Exit-country mismatches** | 1 (server exits somewhere else than it claims) |
| **🤝 Handshake time (alive, avg)** | 3.1 s |

## 🚀 Fastest verified servers

Each row is fully described by its display name (see [How to read the names](#-how-to-read-the-names) below): country, ISP + AS of the **verified exit IP**, measured download/upload speed, the exit IP itself and its reputation.

```text
1. 🇺🇸 US | Isomedia AS18530 | ↓131.3 ↑15.9Mbps | 66.114.142.213 | RES·Flag  (vpn407625834)
2. 🇺🇸 US | Frontier AS5650 | ↓96.4 ↑14.8Mbps | 47.150.212.85 | RES·Clean  (vpn932993769)
3. 🇯🇵 JP | Sony Network AS2527 | ↓35.2 ↑4.5Mbps | 118.241.135.64 | RES·Flag  (vpn953245126)
4. 🇯🇵 JP | Sony Network AS2527 | ↓35.1 ↑4.6Mbps | 118.241.5.212 | RES·Flag  (vpn728489552)
5. 🇲🇽 MX | Television AS265594 | ↓34.4 ↑6.6Mbps | 189.219.64.67 | RES·Clean  (vpn678204705)
6. 🇯🇵 JP | Sony Network AS2527 | ↓34.2 ↑4.6Mbps | 223.132.1.215 | RES·Flag  (vpn482888807)
7. 🇯🇵 JP | DION (KDDI AS2516 | ↓33.0 ↑4.5Mbps | 118.154.9.31 | RES·Clean  (vpn358380061)
8. 🇯🇵 JP | Sony Network AS2527 | ↓32.2 ↑4.3Mbps | 39.110.8.90 | RES·Flag  (vpn336873355)
9. 🇯🇵 JP | Sony Network AS2527 | ↓32.2 ↑4.2Mbps | 147.192.140.77 | RES·Flag  (vpn831230332)
10. 🇯🇵 JP | Sony Network AS2527 | ↓32.0 ↑4.3Mbps | 160.86.192.75 | RES·Flag  (vpn393952557)
```

| # | Server | Country | Endpoint | Exit IP (verified) | ISP · AS · rep | Measured ↓ | Measured ↑ | Claimed ↓ | Score |
|---:|---|---|---|---|---|---:|---:|---:|---:|
| 1 | `vpn407625834` | 🇺🇸 US | `66.114.142.213:1357`/tcp | `66.114.142.213` | Isomedia AS18530 RES·Flag | **131.3 Mbps** | 15.9 Mbps | 180.7 Mbps | 1,958,117 |
| 2 | `vpn932993769` | 🇺🇸 US | `47.150.212.85:1785`/tcp | `47.150.212.85` | Frontier AS5650 RES·Clean | **96.4 Mbps** | 14.8 Mbps | 167.9 Mbps | 1,992,640 |
| 3 | `vpn953245126` | 🇯🇵 JP | `118.241.135.64:1195`/udp | `118.241.135.64` | Sony Network AS2527 RES·Flag | **35.2 Mbps** | 4.5 Mbps | 967.7 Mbps | 730,531 |
| 4 | `vpn728489552` | 🇯🇵 JP | `118.241.5.212:1195`/udp | `118.241.5.212` | Sony Network AS2527 RES·Flag | **35.1 Mbps** | 4.6 Mbps | 893.4 Mbps | 780,147 |
| 5 | `vpn678204705` | 🇲🇽 MX | `189.219.64.67:1195`/udp | `189.219.64.67` | Television AS265594 RES·Clean | **34.4 Mbps** | 6.6 Mbps | 96.5 Mbps | 616,667 |
| 6 | `vpn482888807` | 🇯🇵 JP | `223.132.1.215:1195`/udp | `223.132.1.215` | Sony Network AS2527 RES·Flag | **34.2 Mbps** | 4.6 Mbps | 925.0 Mbps | 1,156,381 |
| 7 | `vpn358380061` | 🇯🇵 JP | `118.154.9.31:1543`/udp | `118.154.9.31` | DION (KDDI AS2516 RES·Clean | **33.0 Mbps** | 4.5 Mbps | 708.7 Mbps | 1,503,889 |
| 8 | `vpn336873355` | 🇯🇵 JP | `39.110.8.90:1806`/udp | `39.110.8.90` | Sony Network AS2527 RES·Flag | **32.2 Mbps** | 4.3 Mbps | 975.0 Mbps | 574,001 |
| 9 | `vpn831230332` | 🇯🇵 JP | `147.192.140.77:1195`/udp | `147.192.140.77` | Sony Network AS2527 RES·Flag | **32.2 Mbps** | 4.2 Mbps | 957.6 Mbps | 702,065 |
| 10 | `vpn393952557` | 🇯🇵 JP | `160.86.192.75:1195`/udp | `160.86.192.75` | Sony Network AS2527 RES·Flag | **32.0 Mbps** | 4.3 Mbps | 303.2 Mbps | 646,728 |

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
| 1 | `public-vpn-153` | 🇯🇵 JP | 2,987,427 | 417.7 Mbps | 15.2 Mbps | 3.1 Mbps | 98 | 33.9 d | 2weeks |
| 2 | `public-vpn-186` | 🇯🇵 JP | 2,968,169 | 725.0 Mbps | 16.9 Mbps | 0.6 Mbps | 291 | 34.9 d | 2weeks |
| 3 | `public-vpn-120` | 🇯🇵 JP | 2,923,898 | 365.3 Mbps | 19.4 Mbps | 1.7 Mbps | 110 | 34.9 d | 2weeks |
| 4 | `public-vpn-126` | 🇯🇵 JP | 2,878,776 | 569.1 Mbps | 15.2 Mbps | 3.5 Mbps | 117 | 29.9 d | 2weeks |
| 5 | `public-vpn-160` | 🇯🇵 JP | 2,839,108 | 290.8 Mbps | 20.3 Mbps | 3.5 Mbps | 153 | 32.9 d | 2weeks |
| 6 | `public-vpn-185` | 🇯🇵 JP | 2,833,369 | 234.7 Mbps | 19.8 Mbps | 2.8 Mbps | 125 | 32.9 d | 2weeks |
| 7 | `public-vpn-52` | 🇯🇵 JP | 2,801,266 | 276.9 Mbps | 19.4 Mbps | 3.5 Mbps | 99 | 29.9 d | 2weeks |
| 8 | `public-vpn-71` | 🇯🇵 JP | 2,752,827 | 308.8 Mbps | 15.9 Mbps | 3.4 Mbps | 80 | 34.9 d | 2weeks |
| 9 | `public-vpn-198` | 🇯🇵 JP | 2,740,628 | 862.0 Mbps | 7.8 Mbps | 2.4 Mbps | 121 | 35.9 d | 2weeks |
| 10 | `public-vpn-164` | 🇯🇵 JP | 2,732,238 | 201.4 Mbps | 19.0 Mbps | 3.7 Mbps | 93 | 20.9 d | 2weeks |

## 🌍 Countries

| Country | Servers | Verified alive | Best measured ↓ | Fastest server |
|---|---:|---:|---:|---|
| 🇯🇵 Japan (JP) | 801 | 305 | 35.2 Mbps | `vpn953245126` |
| 🇰🇷 Korea Republic of (KR) | 578 | 193 | 24.2 Mbps | `vpn611057015` |
| 🇷🇺 Russian Federation (RU) | 141 | 20 | 15.7 Mbps | `vpn379312268` |
| 🇹🇭 Thailand (TH) | 77 | 4 | 19.2 Mbps | `vpn605489791` |
| 🇺🇸 United States (US) | 42 | 8 | 131.3 Mbps | `vpn407625834` |
| 🇻🇳 Viet Nam (VN) | 25 | 1 | 12.7 Mbps | `vpn651331574` |
| 🇦🇺 Australia (AU) | 9 | 2 | 7.2 Mbps | `vpn664218160` |
| 🇦🇷 Argentina (AR) | 7 | 0 | 0.0 Mbps | `` |
| 🇧🇷 Brazil (BR) | 5 | 0 | 0.0 Mbps | `` |
| 🇨🇦 Canada (CA) | 5 | 3 | 31.8 Mbps | `vpn491348575` |
| 🇵🇪 Peru (PE) | 5 | 0 | 0.0 Mbps | `` |
| 🇮🇩 Indonesia (ID) | 4 | 1 | 15.9 Mbps | `vpn104-cyberdewata` |
| 🇲🇽 Mexico (MX) | 4 | 1 | 34.4 Mbps | `vpn678204705` |
| 🇦🇪 United Arab Emirates (AE) | 3 | 0 | 0.0 Mbps | `` |
| 🇪🇨 Ecuador (EC) | 3 | 0 | 0.0 Mbps | `` |
| 🇬🇧 United Kingdom (GB) | 3 | 0 | 0.0 Mbps | `` |
| 🇭🇷 Croatia (LOCAL Name: Hrvatska) (HR) | 3 | 0 | 0.0 Mbps | `` |
| 🇮🇳 India (IN) | 3 | 1 | 10.7 Mbps | `vpn359610091` |
| 🇲🇲 Myanmar (MM) | 3 | 0 | 0.0 Mbps | `` |
| 🇻🇪 Venezuela (VE) | 3 | 0 | 0.0 Mbps | `` |
| 🇧🇾 Belarus (BY) | 2 | 0 | 0.0 Mbps | `` |
| 🇨🇳 China (CN) | 2 | 0 | 0.0 Mbps | `` |
| 🇨🇴 Colombia (CO) | 2 | 0 | 0.0 Mbps | `` |
| 🇭🇰 Hong Kong (HK) | 2 | 0 | 0.0 Mbps | `` |
| 🇮🇹 Italy (IT) | 2 | 0 | 0.0 Mbps | `` |
| 🇲🇾 Malaysia (MY) | 2 | 0 | 0.0 Mbps | `` |
| 🇳🇱 Netherlands (NL) | 2 | 1 | 16.2 Mbps | `vpn234493668` |
| 🇳🇿 New Zealand (NZ) | 2 | 0 | 0.0 Mbps | `` |
| 🇵🇦 Panama (PA) | 2 | 0 | 0.0 Mbps | `` |
| 🇵🇭 Philippines (PH) | 2 | 0 | 0.0 Mbps | `` |
| 🇹🇼 Taiwan (TW) | 2 | 1 | 0.9 Mbps | `vpn503500791` |
| 🇨🇭 Switzerland (CH) | 1 | 0 | 0.0 Mbps | `` |
| 🇩🇪 Germany (DE) | 1 | 0 | 0.0 Mbps | `` |
| 🇫🇷 France (FR) | 1 | 0 | 0.0 Mbps | `` |
| 🇬🇩 Grenada (GD) | 1 | 1 | 9.9 Mbps | `diamondgnd` |
| 🇯🇴 Jordan (JO) | 1 | 0 | 0.0 Mbps | `` |
| 🇰🇬 Kyrgyzstan (KG) | 1 | 1 | 1.4 Mbps | `vpn571765258` |
| 🇵🇸 Palestinian Territory Occupied (PS) | 1 | 0 | 0.0 Mbps | `` |
| 🇵🇹 Portugal (PT) | 1 | 0 | 0.0 Mbps | `` |
| 🇷🇴 Romania (RO) | 1 | 1 | 0.5 Mbps | `opengw` |
| … | +1 more countries | | | |

## 🕵️ Claim vs. reality

The VPN Gate `Speed` field is whatever the server *claims*. Here is the truth, measured through a live tunnel — the hall of shame (claimed ≫ delivered):

| Server | Country | Claims | Delivers | Reality ratio |
|---|---|---:|---:|---:|
| `vpn981288372` | 🇯🇵 JP | 185 Mbps | 0.1 Mbps | 0% |
| `vpn275519280` | 🇯🇵 JP | 201 Mbps | 0.1 Mbps | 0% |
| `opengw` | 🇷🇴 RO | 451 Mbps | 0.5 Mbps | 0% |
| `vpn239399759` | 🇯🇵 JP | 713 Mbps | 1.1 Mbps | 0% |
| `vpn989011939` | 🇰🇷 KR | 38 Mbps | 0.1 Mbps | 0% |
| `vpn419941365` | 🇯🇵 JP | 853 Mbps | 1.4 Mbps | 0% |
| `vpn107502003` | 🇯🇵 JP | 812 Mbps | 1.4 Mbps | 0% |
| `vpn267521680` | 🇯🇵 JP | 152 Mbps | 0.3 Mbps | 0% |
| `vpn618946778` | 🇦🇺 AU | 493 Mbps | 1.1 Mbps | 0% |
| `vpn739981111` | 🇯🇵 JP | 114 Mbps | 0.3 Mbps | 0% |

Most honest of this round: `vpn244093263` (18 Mbps), `vpn491348575` (32 Mbps), `vpn940788711` (19 Mbps), `vpn151821463` (19 Mbps), `vpn408435278` (18 Mbps).

## 🧭 Exit-country mismatches

These servers are listed under one country but your traffic **actually exits somewhere else** (verified via Cloudflare's geo view of the exit IP) — useful to know before you trust one:

| Server | Claims | Actually exits via | Exit IP | Measured ↓ |
|---|---|---|---|---:|
| `opengw` | 🇷🇴 RO | 🇯🇵 JP | `187.15.136.91` | 0.5 Mbps |

## 📈 History

Alive % trend (last 36 runs): `██▇▆▆▁▄▅▄▃▄█▄▄▄▄▄▄▃▃▃▃▃▂▃▂▂▂▂▁▂▂▂▁▁▁`

Avg measured speed (Mbps): `▄▅▁▅▁▆▅▄▁▃▁▄▃▄▄▅▅██▄▅█▃▇▄▂▅▅▆▅▆█▆▆█▃`

| Run at | Fetched | Alive | Alive % | Avg ↓ | Max ↓ | Avg ↑ | Mismatches |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-28 04:25:34 UTC | 99 | 551 | 32% | 11.0 | 46.6 | 1.9 | 0 |
| 2026-11-27 04:31:15 UTC | 95 | 536 | 33% | 15.0 | 38.4 | 2.7 | 1 |
| 2026-11-26 04:32:13 UTC | 94 | 533 | 34% | 12.9 | 63.8 | 2.3 | 0 |
| 2026-11-25 04:34:32 UTC | 95 | 524 | 34% | 12.8 | 52.4 | 2.2 | 1 |
| 2026-11-24 14:41:04 UTC | 95 | 550 | 36% | 14.6 | 38.0 | 2.5 | 2 |
| 2026-11-24 14:29:24 UTC | 94 | 505 | 35% | 13.2 | 31.7 | 0.0 | 1 |
| 2026-11-24 04:29:47 UTC | 87 | 452 | 33% | 12.1 | 39.7 | 0.0 | 1 |
| 2026-11-23 04:37:36 UTC | 92 | 479 | 36% | 13.3 | 39.2 | 0.0 | 2 |
| 2026-11-22 04:22:09 UTC | 95 | 445 | 35% | 12.3 | 35.6 | 0.0 | 2 |
| 2026-11-21 04:18:18 UTC | 93 | 435 | 36% | 12.0 | 28.8 | 0.0 | 2 |
| 2026-11-20 04:21:47 UTC | 93 | 436 | 38% | 9.8 | 39.0 | 0.0 | 2 |
| 2026-11-19 04:25:57 UTC | 95 | 429 | 40% | 11.4 | 47.3 | 0.0 | 3 |
| 2026-11-18 04:22:25 UTC | 92 | 389 | 39% | 14.2 | 37.8 | 0.0 | 2 |
| 2026-11-17 04:21:05 UTC | 98 | 397 | 42% | 11.0 | 26.6 | 0.0 | 3 |
| 2026-11-16 04:58:07 UTC | 94 | 366 | 42% | 14.3 | 35.9 | 0.0 | 1 |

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
*Auto-generated by [run #26](https://github.com/onlyactions/vpngate-monitor/actions/runs/46224762375) at 2026-11-29 04:38:26 UTC. Next scheduled run: daily 03:23 UTC.*
