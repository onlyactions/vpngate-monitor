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
| **Run** | [#37 · view run](https://github.com/onlyactions/vpngate-monitor/actions/runs/48863107849) · 2026-12-11 19:54:39 UTC · trigger: `schedule` |
| **Servers fetched (unique)** | **93** |
| **Duplicates removed** | 0 exact + 0 same-IP |
| **Servers tested** | **2,033 of 2,033** — all 93 current + 1,940 historical (every server seen in the API within 30 days) |
| **✅ Verified alive** (tunnel up + egress proven) | **429** — 42 from the current list + 387 historical ♻️ |
| **❌ Dead / unusable** | 1,604 |
| **Usability** | **45.2%** of everything VPN Gate lists right now actually works |
| **⚡ Measured download (avg / median / max)** | **10.2 / 11.8 / 39.1 Mbps** |
| **⚡ Measured upload (avg / max)** | **1.8 / 7.3 Mbps** |
| **🧼 Exit IP reputation** | **100** unflagged ('clean') · **429** residential · **6** mobile · rest datacenter/flagged |
| **🚀 Fastest verified** | **vpn407307981** · 🇵🇹 Portugal · **39.1 Mbps** |
| **🧭 Exit-country mismatches** | 1 (server exits somewhere else than it claims) |
| **🤝 Handshake time (alive, avg)** | 3.4 s |

## 🚀 Fastest verified servers

Each row is fully described by its display name (see [How to read the names](#-how-to-read-the-names) below): country, ISP + AS of the **verified exit IP**, measured download/upload speed, the exit IP itself and its reputation.

```text
1. 🇵🇹 PT | Vodafone Portugal AS12353 | ↓39.1 ↑5.2Mbps | 95.136.48.11 | RES·Flag  (vpn407307981)
2. 🇨🇦 CA | Bell Canada AS855 | ↓37.9 ↑6.3Mbps | 47.55.11.80 | RES·Flag  (vpn111017151)
3. 🇨🇦 CA | Distributel AS11814 | ↓27.9 ↑5.8Mbps | 72.53.71.173 | RES·Flag  (vpn881516329)
4. 🇯🇵 JP | Sony Network AS2527 | ↓24.1 ↑1.7Mbps | 118.240.250.95 | RES·Flag  (vpn724833364)
5. 🇬🇪 GE | Magticom AS16010 | ↓23.2 ↑3.2Mbps | 212.58.120.58 | RES·Clean  (vpn664022988)
6. 🇯🇵 JP | ARTERIA Networks AS2519 | ↓22.9 ↑3.0Mbps | 133.32.180.119 | RES·Clean  (vpn273958916)
7. 🇯🇵 JP | Sony Network AS2527 | ↓22.3 ↑3.1Mbps | 39.110.8.90 | RES·Flag  (vpn336873355)
8. 🇯🇵 JP | NTT Communications AS4713 | ↓21.7 ↑2.9Mbps | 153.194.200.162 | RES·Flag  (vpn523128030)
9. 🇯🇵 JP | TOKAI Communications AS10010 | ↓21.6 ↑3.0Mbps | 112.139.139.111 | RES·Flag  (vpn376257253)
10. 🇯🇵 JP | Kddi AS2516 | ↓21.2 ↑2.8Mbps | 106.156.229.156 | RES·Flag  (vpn156555613)
```

| # | Server | Country | Endpoint | Exit IP (verified) | ISP · AS · rep | Measured ↓ | Measured ↑ | Claimed ↓ | Score |
|---:|---|---|---|---|---|---:|---:|---:|---:|
| 1 | `vpn407307981` | 🇵🇹 PT | `95.136.48.11:1779`/udp | `95.136.48.11` | Vodafone Portugal AS12353 RES·Flag | **39.1 Mbps** | 5.2 Mbps | 210.5 Mbps | 630,386 |
| 2 | `vpn111017151` | 🇨🇦 CA | `47.55.11.80:1241`/tcp | `47.55.11.80` | Bell Canada AS855 RES·Flag | **37.9 Mbps** | 6.3 Mbps | 150.8 Mbps | 656,375 |
| 3 | `vpn881516329` | 🇨🇦 CA | `72.53.71.173:1614`/tcp | `72.53.71.173` | Distributel AS11814 RES·Flag | **27.9 Mbps** | 5.8 Mbps | 188.9 Mbps | 745,663 |
| 4 | `vpn724833364` | 🇯🇵 JP | `118.240.250.95:1343`/udp | `118.240.250.95` | Sony Network AS2527 RES·Flag | **24.1 Mbps** | 1.7 Mbps | 148.1 Mbps | 1,442,397 |
| 5 | `vpn664022988` | 🇬🇪 GE | `212.58.120.58:18673`/udp | `212.58.120.58` | Magticom AS16010 RES·Clean | **23.2 Mbps** | 3.2 Mbps | 46.2 Mbps | 645,079 |
| 6 | `vpn273958916` | 🇯🇵 JP | `133.32.180.119:5642`/udp | `133.32.180.119` | ARTERIA Networks AS2519 RES·Clean | **22.9 Mbps** | 3.0 Mbps | 258.0 Mbps | 954,539 |
| 7 | `vpn336873355` | 🇯🇵 JP | `39.110.8.90:1806`/udp | `39.110.8.90` | Sony Network AS2527 RES·Flag | **22.3 Mbps** | 3.1 Mbps | 975.0 Mbps | 574,001 |
| 8 | `vpn523128030` | 🇯🇵 JP | `153.194.200.162:1265`/udp | `153.194.200.162` | NTT Communications AS4713 RES·Flag | **21.7 Mbps** | 2.9 Mbps | 295.2 Mbps | 1,510,842 |
| 9 | `vpn376257253` | 🇯🇵 JP | `112.139.139.111:1585`/udp | `112.139.139.111` | TOKAI Communications AS10010 RES·Flag | **21.6 Mbps** | 3.0 Mbps | 502.5 Mbps | 1,455,491 |
| 10 | `vpn156555613` | 🇯🇵 JP | `106.156.229.156:1731`/udp | `106.156.229.156` | Kddi AS2516 RES·Flag | **21.2 Mbps** | 2.8 Mbps | 690.0 Mbps | 818,942 |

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
| 1 | `public-vpn-113` | 🇯🇵 JP | 3,102,913 | 293.5 Mbps | 6.1 Mbps | 0.4 Mbps | 115 | 37.9 d | 2weeks |
| 2 | `public-vpn-58` | 🇯🇵 JP | 3,016,743 | 580.6 Mbps | 11.8 Mbps | 1.8 Mbps | 172 | 47.5 d | 2weeks |
| 3 | `public-vpn-228` | 🇯🇵 JP | 2,951,023 | 183.0 Mbps | 8.7 Mbps | 0.5 Mbps | 100 | 42.2 d | 2weeks |
| 4 | `public-vpn-81` | 🇯🇵 JP | 2,928,348 | 225.2 Mbps | 9.9 Mbps | 1.3 Mbps | 133 | 44.3 d | 2weeks |
| 5 | `public-vpn-237` | 🇯🇵 JP | 2,923,473 | 257.7 Mbps | 6.3 Mbps | 0.7 Mbps | 96 | 33.9 d | 2weeks |
| 6 | `public-vpn-79` | 🇯🇵 JP | 2,871,092 | 246.9 Mbps | 9.0 Mbps | 1.4 Mbps | 53 | 35.9 d | 2weeks |
| 7 | `public-vpn-160` | 🇯🇵 JP | 2,839,108 | 290.8 Mbps | 9.5 Mbps | 0.8 Mbps | 153 | 32.9 d | 2weeks |
| 8 | `public-vpn-98` | 🇯🇵 JP | 2,782,162 | 252.1 Mbps | 6.3 Mbps | 1.3 Mbps | 151 | 44.3 d | 2weeks |
| 9 | `public-vpn-159` | 🇯🇵 JP | 2,780,494 | 275.9 Mbps | 8.6 Mbps | 1.4 Mbps | 51 | 37.9 d | 2weeks |
| 10 | `public-vpn-75` | 🇯🇵 JP | 2,771,285 | 267.5 Mbps | 13.6 Mbps | 0.4 Mbps | 74 | 34.9 d | 2weeks |

## 🌍 Countries

| Country | Servers | Verified alive | Best measured ↓ | Fastest server |
|---|---:|---:|---:|---|
| 🇯🇵 Japan (JP) | 867 | 233 | 24.1 Mbps | `vpn724833364` |
| 🇰🇷 Korea Republic of (KR) | 720 | 167 | 20.7 Mbps | `vpn737724616` |
| 🇷🇺 Russian Federation (RU) | 177 | 8 | 17.1 Mbps | `vpn856084155` |
| 🇹🇭 Thailand (TH) | 103 | 2 | 16.4 Mbps | `vpn761121400` |
| 🇺🇸 United States (US) | 41 | 5 | 12.4 Mbps | `vpn167065968` |
| 🇻🇳 Viet Nam (VN) | 34 | 2 | 11.8 Mbps | `vpn764427404` |
| 🇦🇺 Australia (AU) | 10 | 0 | 0.0 Mbps | `` |
| 🇮🇩 Indonesia (ID) | 6 | 1 | 8.0 Mbps | `vpn104-cyberdewata` |
| 🇦🇷 Argentina (AR) | 5 | 0 | 0.0 Mbps | `` |
| 🇨🇦 Canada (CA) | 5 | 2 | 37.9 Mbps | `vpn111017151` |
| 🇵🇪 Peru (PE) | 5 | 1 | 0.7 Mbps | `vpn378459626` |
| 🇧🇷 Brazil (BR) | 4 | 0 | 0.0 Mbps | `` |
| 🇮🇳 India (IN) | 4 | 1 | 0.5 Mbps | `vpn359610091` |
| 🇲🇽 Mexico (MX) | 4 | 0 | 0.0 Mbps | `` |
| 🇦🇪 United Arab Emirates (AE) | 3 | 0 | 0.0 Mbps | `` |
| 🇬🇧 United Kingdom (GB) | 3 | 0 | 0.0 Mbps | `` |
| 🇭🇰 Hong Kong (HK) | 3 | 0 | 0.0 Mbps | `` |
| 🇭🇷 Croatia (LOCAL Name: Hrvatska) (HR) | 3 | 0 | 0.0 Mbps | `` |
| 🇳🇿 New Zealand (NZ) | 3 | 0 | 0.0 Mbps | `` |
| 🇵🇦 Panama (PA) | 3 | 1 | 3.4 Mbps | `vpn743273359` |
| 🇪🇨 Ecuador (EC) | 2 | 0 | 0.0 Mbps | `` |
| 🇮🇹 Italy (IT) | 2 | 0 | 0.0 Mbps | `` |
| 🇳🇱 Netherlands (NL) | 2 | 1 | 17.5 Mbps | `vpn234493668` |
| 🇷🇴 Romania (RO) | 2 | 1 | 10.5 Mbps | `opengw` |
| 🇸🇪 Sweden (SE) | 2 | 0 | 0.0 Mbps | `` |
| 🇻🇪 Venezuela (VE) | 2 | 0 | 0.0 Mbps | `` |
| 🇨🇭 Switzerland (CH) | 1 | 0 | 0.0 Mbps | `` |
| 🇨🇳 China (CN) | 1 | 0 | 0.0 Mbps | `` |
| 🇨🇴 Colombia (CO) | 1 | 0 | 0.0 Mbps | `` |
| 🇩🇪 Germany (DE) | 1 | 0 | 0.0 Mbps | `` |
| 🇫🇷 France (FR) | 1 | 0 | 0.0 Mbps | `` |
| 🇬🇩 Grenada (GD) | 1 | 1 | 0.4 Mbps | `diamondgnd` |
| 🇬🇪 Georgia (GE) | 1 | 1 | 23.2 Mbps | `vpn664022988` |
| 🇮🇷 Iran (ISLAMIC Republic Of) (IR) | 1 | 0 | 0.0 Mbps | `` |
| 🇯🇴 Jordan (JO) | 1 | 0 | 0.0 Mbps | `` |
| 🇰🇬 Kyrgyzstan (KG) | 1 | 1 | 6.8 Mbps | `vpn571765258` |
| 🇲🇲 Myanmar (MM) | 1 | 0 | 0.0 Mbps | `` |
| 🇲🇻 Maldives (MV) | 1 | 0 | 0.0 Mbps | `` |
| 🇵🇭 Philippines (PH) | 1 | 0 | 0.0 Mbps | `` |
| 🇵🇸 Palestinian Territory Occupied (PS) | 1 | 0 | 0.0 Mbps | `` |
| … | +4 more countries | | | |

## 🕵️ Claim vs. reality

The VPN Gate `Speed` field is whatever the server *claims*. Here is the truth, measured through a live tunnel — the hall of shame (claimed ≫ delivered):

| Server | Country | Claims | Delivers | Reality ratio |
|---|---|---:|---:|---:|
| `vpn419941365` | 🇯🇵 JP | 853 Mbps | 0.4 Mbps | 0% |
| `vpn981288372` | 🇯🇵 JP | 185 Mbps | 0.1 Mbps | 0% |
| `vpn392446430` | 🇯🇵 JP | 827 Mbps | 0.9 Mbps | 0% |
| `vpn107502003` | 🇯🇵 JP | 812 Mbps | 0.9 Mbps | 0% |
| `vpn184169581` | 🇯🇵 JP | 710 Mbps | 0.8 Mbps | 0% |
| `vpn267521680` | 🇯🇵 JP | 147 Mbps | 0.2 Mbps | 0% |
| `vpn979052232` | 🇰🇷 KR | 486 Mbps | 0.8 Mbps | 0% |
| `vpn359610091` | 🇮🇳 IN | 308 Mbps | 0.5 Mbps | 0% |
| `vpn569352061` | 🇯🇵 JP | 424 Mbps | 0.9 Mbps | 0% |
| `vpn379858910` | 🇯🇵 JP | 365 Mbps | 0.9 Mbps | 0% |

Most honest of this round: `vpn799057875` (13 Mbps), `vpn737724616` (21 Mbps), `vpn578034962` (14 Mbps), `vpn443825676` (12 Mbps), `vpn251616582` (14 Mbps).

## 🧭 Exit-country mismatches

These servers are listed under one country but your traffic **actually exits somewhere else** (verified via Cloudflare's geo view of the exit IP) — useful to know before you trust one:

| Server | Claims | Actually exits via | Exit IP | Measured ↓ |
|---|---|---|---|---:|
| `opengw` | 🇷🇴 RO | 🇯🇵 JP | `187.15.134.244` | 10.5 Mbps |

## 📈 History

Alive % trend (last 47 runs): `██▇▆▆▂▅▅▄▄▄█▅▅▄▄▄▄▄▄▄▄▄▃▄▃▃▃▃▂▃▃▃▃▂▂▂▂▂▂▂▂▃▂▂▁▁`

Avg measured speed (Mbps): `▄▅▁▅▁▆▅▄▁▃▁▄▃▄▄▅▅██▄▅█▃▇▄▂▅▅▆▅▆█▆▆█▃██▃▃▇▃▃▇▃▂▅`

| Run at | Fetched | Alive | Alive % | Avg ↓ | Max ↓ | Avg ↑ | Mismatches |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-10 18:38:48 UTC | 91 | 410 | 20% | 12.3 | 35.1 | 2.2 | 4 |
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
*Auto-generated by [run #37](https://github.com/onlyactions/vpngate-monitor/actions/runs/48863107849) at 2026-12-11 20:10:38 UTC. Next scheduled run: daily 03:23 UTC.*
