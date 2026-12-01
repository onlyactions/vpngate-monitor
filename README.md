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
| **Run** | [#28 · view run](https://github.com/onlyactions/vpngate-monitor/actions/runs/46583682427) · 2026-12-01 05:32:41 UTC · trigger: `schedule` |
| **Servers fetched (unique)** | **92** |
| **Duplicates removed** | 0 exact + 5 same-IP |
| **Servers tested** | **1,848 of 1,848** — all 92 current + 1,756 historical (every server seen in the API within 30 days) |
| **✅ Verified alive** (tunnel up + egress proven) | **582** — 62 from the current list + 520 historical ♻️ |
| **❌ Dead / unusable** | 1,266 |
| **Usability** | **67.4%** of everything VPN Gate lists right now actually works |
| **⚡ Measured download (avg / median / max)** | **11.1 / 12.5 / 35.2 Mbps** |
| **⚡ Measured upload (avg / max)** | **1.9 / 6.9 Mbps** |
| **🧼 Exit IP reputation** | **174** unflagged ('clean') · **580** residential · **8** mobile · rest datacenter/flagged |
| **🚀 Fastest verified** | **vpn678204705** · 🇲🇽 Mexico · **35.2 Mbps** |
| **🧭 Exit-country mismatches** | 0 (server exits somewhere else than it claims) |
| **🤝 Handshake time (alive, avg)** | 3.4 s |

## 🚀 Fastest verified servers

Each row is fully described by its display name (see [How to read the names](#-how-to-read-the-names) below): country, ISP + AS of the **verified exit IP**, measured download/upload speed, the exit IP itself and its reputation.

```text
1. 🇲🇽 MX | Television AS265594 | ↓35.2 ↑6.2Mbps | 189.219.64.67 | RES·Clean  (vpn678204705)
2. 🇯🇵 JP | Sony Network AS2527 | ↓24.8 ↑3.2Mbps | 39.111.221.149 | RES·Flag  (vpn167234104)
3. 🇯🇵 JP | Sony Network AS2527 | ↓24.8 ↑3.2Mbps | 118.240.3.52 | RES·Flag  (vpn630509601)
4. 🇯🇵 JP | Sony Network AS2527 | ↓23.9 ↑3.1Mbps | 131.147.36.66 | RES·Flag  (vpn189019752)
5. 🇯🇵 JP | Sony Network AS2527 | ↓23.6 ↑3.1Mbps | 223.132.1.215 | RES·Flag  (vpn482888807)
6. 🇯🇵 JP | DION (KDDI AS2516 | ↓23.6 ↑3.1Mbps | 124.209.226.195 | RES·Flag  (vpn679218486)
7. 🇯🇵 JP | ARTERIA Networks AS2519 | ↓23.6 ↑3.1Mbps | 133.32.133.240 | RES·Flag  (vpn537511968)
8. 🇯🇵 JP | Sony Network AS2527 | ↓23.4 ↑3.1Mbps | 92.202.36.233 | RES·Flag  (vpn592956396)
9. 🇯🇵 JP | BIGLOBE AS2518 | ↓23.3 ↑3.1Mbps | 110.233.241.249 | RES·Clean  (vpn575184406)
10. 🇯🇵 JP | ASAHI Net AS4685 | ↓23.3 ↑3.1Mbps | 138.64.97.146 | RES·Flag  (vpn821116418)
```

| # | Server | Country | Endpoint | Exit IP (verified) | ISP · AS · rep | Measured ↓ | Measured ↑ | Claimed ↓ | Score |
|---:|---|---|---|---|---|---:|---:|---:|---:|
| 1 | `vpn678204705` | 🇲🇽 MX | `189.219.64.67:1195`/udp | `189.219.64.67` | Television AS265594 RES·Clean | **35.2 Mbps** | 6.2 Mbps | 96.5 Mbps | 616,667 |
| 2 | `vpn167234104` | 🇯🇵 JP | `39.111.221.149:1195`/udp | `39.111.221.149` | Sony Network AS2527 RES·Flag | **24.8 Mbps** | 3.2 Mbps | 715.4 Mbps | 618,855 |
| 3 | `vpn630509601` | 🇯🇵 JP | `118.240.3.52:1195`/udp | `118.240.3.52` | Sony Network AS2527 RES·Flag | **24.8 Mbps** | 3.2 Mbps | 893.1 Mbps | 617,313 |
| 4 | `vpn189019752` | 🇯🇵 JP | `131.147.36.66:1195`/udp | `131.147.36.66` | Sony Network AS2527 RES·Flag | **23.9 Mbps** | 3.1 Mbps | 939.0 Mbps | 586,535 |
| 5 | `vpn482888807` | 🇯🇵 JP | `223.132.1.215:1195`/udp | `223.132.1.215` | Sony Network AS2527 RES·Flag | **23.6 Mbps** | 3.1 Mbps | 925.0 Mbps | 1,156,381 |
| 6 | `vpn679218486` | 🇯🇵 JP | `124.209.226.195:1752`/udp | `124.209.226.195` | DION (KDDI AS2516 RES·Flag | **23.6 Mbps** | 3.1 Mbps | 462.5 Mbps | 662,622 |
| 7 | `vpn537511968` | 🇯🇵 JP | `133.32.133.240:7610`/udp | `133.32.133.240` | ARTERIA Networks AS2519 RES·Flag | **23.6 Mbps** | 3.1 Mbps | 529.5 Mbps | 618,402 |
| 8 | `vpn592956396` | 🇯🇵 JP | `92.202.36.233:1323`/udp | `92.202.36.233` | Sony Network AS2527 RES·Flag | **23.4 Mbps** | 3.1 Mbps | 953.1 Mbps | 694,502 |
| 9 | `vpn575184406` | 🇯🇵 JP | `110.233.241.249:1743`/udp | `110.233.241.249` | BIGLOBE AS2518 RES·Clean | **23.3 Mbps** | 3.1 Mbps | 653.2 Mbps | 739,620 |
| 10 | `vpn821116418` | 🇯🇵 JP | `138.64.97.146:21635`/udp | `138.64.97.146` | ASAHI Net AS4685 RES·Flag | **23.3 Mbps** | 3.1 Mbps | 741.3 Mbps | 1,419,159 |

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
| 1 | `public-vpn-113` | 🇯🇵 JP | 3,102,913 | 293.5 Mbps | 15.0 Mbps | 1.8 Mbps | 115 | 37.9 d | 2weeks |
| 2 | `public-vpn-100` | 🇯🇵 JP | 3,003,937 | 236.1 Mbps | 8.1 Mbps | 1.4 Mbps | 179 | 16.9 d | 2weeks |
| 3 | `public-vpn-258` | 🇯🇵 JP | 2,927,383 | 194.9 Mbps | 12.2 Mbps | 0.5 Mbps | 64 | 16.9 d | 2weeks |
| 4 | `public-vpn-120` | 🇯🇵 JP | 2,923,898 | 365.3 Mbps | 14.3 Mbps | 2.6 Mbps | 110 | 34.9 d | 2weeks |
| 5 | `public-vpn-237` | 🇯🇵 JP | 2,923,473 | 257.7 Mbps | 10.5 Mbps | 1.2 Mbps | 96 | 33.9 d | 2weeks |
| 6 | `public-vpn-79` | 🇯🇵 JP | 2,871,092 | 246.9 Mbps | 7.1 Mbps | 0.8 Mbps | 53 | 35.9 d | 2weeks |
| 7 | `public-vpn-202` | 🇯🇵 JP | 2,849,321 | 236.5 Mbps | 6.5 Mbps | 1.0 Mbps | 78 | 23.9 d | 2weeks |
| 8 | `public-vpn-160` | 🇯🇵 JP | 2,839,108 | 290.8 Mbps | 14.2 Mbps | 2.5 Mbps | 153 | 32.9 d | 2weeks |
| 9 | `public-vpn-154` | 🇯🇵 JP | 2,815,821 | 282.2 Mbps | 13.8 Mbps | 2.4 Mbps | 59 | 36.9 d | 2weeks |
| 10 | `public-vpn-52` | 🇯🇵 JP | 2,801,266 | 276.9 Mbps | 9.8 Mbps | 2.4 Mbps | 99 | 29.9 d | 2weeks |

## 🌍 Countries

| Country | Servers | Verified alive | Best measured ↓ | Fastest server |
|---|---:|---:|---:|---|
| 🇯🇵 Japan (JP) | 833 | 305 | 24.8 Mbps | `vpn167234104` |
| 🇰🇷 Korea Republic of (KR) | 615 | 225 | 21.2 Mbps | `vpn833698783` |
| 🇷🇺 Russian Federation (RU) | 150 | 20 | 15.3 Mbps | `vpn485836114` |
| 🇹🇭 Thailand (TH) | 84 | 7 | 15.1 Mbps | `vpn364956440` |
| 🇺🇸 United States (US) | 43 | 7 | 12.5 Mbps | `vpn463069125` |
| 🇻🇳 Viet Nam (VN) | 29 | 2 | 7.8 Mbps | `vpn551113625` |
| 🇦🇺 Australia (AU) | 9 | 2 | 11.7 Mbps | `vpn863521180` |
| 🇦🇷 Argentina (AR) | 7 | 0 | 0.0 Mbps | `` |
| 🇧🇷 Brazil (BR) | 5 | 0 | 0.0 Mbps | `` |
| 🇨🇦 Canada (CA) | 5 | 2 | 21.8 Mbps | `vpn491348575` |
| 🇮🇩 Indonesia (ID) | 5 | 1 | 12.9 Mbps | `vpn104-cyberdewata` |
| 🇵🇪 Peru (PE) | 5 | 0 | 0.0 Mbps | `` |
| 🇲🇽 Mexico (MX) | 4 | 1 | 35.2 Mbps | `vpn678204705` |
| 🇦🇪 United Arab Emirates (AE) | 3 | 0 | 0.0 Mbps | `` |
| 🇪🇨 Ecuador (EC) | 3 | 0 | 0.0 Mbps | `` |
| 🇬🇧 United Kingdom (GB) | 3 | 1 | 0.3 Mbps | `vpn178694931` |
| 🇭🇷 Croatia (LOCAL Name: Hrvatska) (HR) | 3 | 0 | 0.0 Mbps | `` |
| 🇮🇳 India (IN) | 3 | 1 | 7.4 Mbps | `vpn359610091` |
| 🇲🇲 Myanmar (MM) | 3 | 0 | 0.0 Mbps | `` |
| 🇻🇪 Venezuela (VE) | 3 | 0 | 0.0 Mbps | `` |
| 🇧🇾 Belarus (BY) | 2 | 0 | 0.0 Mbps | `` |
| 🇨🇳 China (CN) | 2 | 0 | 0.0 Mbps | `` |
| 🇨🇴 Colombia (CO) | 2 | 0 | 0.0 Mbps | `` |
| 🇭🇰 Hong Kong (HK) | 2 | 1 | 0.6 Mbps | `vpn942711940` |
| 🇮🇹 Italy (IT) | 2 | 0 | 0.0 Mbps | `` |
| 🇲🇾 Malaysia (MY) | 2 | 1 | 1.4 Mbps | `vpn667888734` |
| 🇳🇱 Netherlands (NL) | 2 | 1 | 18.6 Mbps | `vpn234493668` |
| 🇳🇿 New Zealand (NZ) | 2 | 0 | 0.0 Mbps | `` |
| 🇵🇦 Panama (PA) | 2 | 1 | 4.0 Mbps | `vpn743273359` |
| 🇵🇭 Philippines (PH) | 2 | 1 | 6.4 Mbps | `vpn269589023` |
| 🇷🇴 Romania (RO) | 2 | 0 | 0.0 Mbps | `` |
| 🇹🇼 Taiwan (TW) | 2 | 1 | 0.7 Mbps | `vpn503500791` |
| 🇨🇭 Switzerland (CH) | 1 | 0 | 0.0 Mbps | `` |
| 🇩🇪 Germany (DE) | 1 | 0 | 0.0 Mbps | `` |
| 🇫🇷 France (FR) | 1 | 0 | 0.0 Mbps | `` |
| 🇬🇩 Grenada (GD) | 1 | 1 | 9.9 Mbps | `diamondgnd` |
| 🇯🇴 Jordan (JO) | 1 | 0 | 0.0 Mbps | `` |
| 🇰🇬 Kyrgyzstan (KG) | 1 | 1 | 7.2 Mbps | `vpn571765258` |
| 🇵🇸 Palestinian Territory Occupied (PS) | 1 | 0 | 0.0 Mbps | `` |
| 🇵🇹 Portugal (PT) | 1 | 0 | 0.0 Mbps | `` |
| … | +1 more countries | | | |

## 🕵️ Claim vs. reality

The VPN Gate `Speed` field is whatever the server *claims*. Here is the truth, measured through a live tunnel — the hall of shame (claimed ≫ delivered):

| Server | Country | Claims | Delivers | Reality ratio |
|---|---|---:|---:|---:|
| `vpn699620341` | 🇰🇷 KR | 340 Mbps | 0.2 Mbps | 0% |
| `vpn949825988` | 🇯🇵 JP | 260 Mbps | 0.2 Mbps | 0% |
| `vpn239399759` | 🇯🇵 JP | 713 Mbps | 0.5 Mbps | 0% |
| `vpn981288372` | 🇯🇵 JP | 185 Mbps | 0.1 Mbps | 0% |
| `vpn355459250` | 🇰🇷 KR | 764 Mbps | 0.5 Mbps | 0% |
| `vpn419941365` | 🇯🇵 JP | 853 Mbps | 0.7 Mbps | 0% |
| `vpn107502003` | 🇯🇵 JP | 812 Mbps | 0.9 Mbps | 0% |
| `vpn618946778` | 🇦🇺 AU | 493 Mbps | 0.6 Mbps | 0% |
| `vpn739981111` | 🇯🇵 JP | 114 Mbps | 0.1 Mbps | 0% |
| `vpn838701359` | 🇯🇵 JP | 27 Mbps | 0.0 Mbps | 0% |

Most honest of this round: `vpn782108235` (11 Mbps), `vpn466281884` (14 Mbps), `vpn491348575` (22 Mbps), `vpn774482453` (9 Mbps), `vpn434117392` (9 Mbps).

## 🧭 Exit-country mismatches

. ✅ Every verified server exits where it claims.

## 📈 History

Alive % trend (last 38 runs): `██▇▆▆▁▄▅▄▃▄█▄▄▄▄▄▄▃▃▃▃▃▂▃▂▂▂▂▁▂▂▂▁▁▁▁▁`

Avg measured speed (Mbps): `▄▅▁▅▁▆▅▄▁▃▁▄▃▄▄▅▅██▄▅█▃▇▄▂▅▅▆▅▆█▆▆█▃██`

| Run at | Fetched | Alive | Alive % | Avg ↓ | Max ↓ | Avg ↑ | Mismatches |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-30 04:43:49 UTC | 98 | 566 | 31% | 15.0 | 57.9 | 2.7 | 0 |
| 2026-11-29 04:26:13 UTC | 93 | 544 | 31% | 14.4 | 131.3 | 2.5 | 1 |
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
*Auto-generated by [run #28](https://github.com/onlyactions/vpngate-monitor/actions/runs/46583682427) at 2026-12-01 05:45:53 UTC. Next scheduled run: daily 03:23 UTC.*
