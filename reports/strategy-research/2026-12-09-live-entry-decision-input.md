# Live entry decision input — 2026-12-09

- observed_at: 2026-12-09T07:05:00Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW15 **2026-12-12T13:30:00Z**
- GW14 finished; GW14 remains **is_current** on bootstrap with GW15 **is_next**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-09.md` (reconstructed 15 is **not** either owned squad)

## Executive decision

**Haaland arm (8522487):** Public GW14 picks still show **E.Le Fée owned** (bench) and **N.Jackson (C)** / Haaland uncapped / **active_chip=none** / bank **£1.3m** / value **£100.7m**. History total **784** / OR ~2.62m / GW14 pts **55** / **0 transfers**. Into GW15: **force E.Le Fée sell** (bootstrap knee / Expected back 13 Dec; PL hub still lists him out `model:9ca25659…`) — Alysson remains the advisory mapping (`model:a39e5a8a…`); prefer **Haaland (C)** because Bruno is not owned (Haaland midweek Barça start `model:3e032247…`); vice among Evanilson / Gibbs-White / Tavernier / Groß schools; hold WC/BB/FH; unused TC → prefer Haaland Hull GW16. Do not chase Gakpo (`model:43a59ee0…` doubtful/training only), Gravenberch (`model:89ea6bf6…`), João Pedro (`model:6c332e7c…`), or Semenyo (Barça bench; no recovery candidate).

**No-Haaland arm (7337262):** Public GW14 picks show **N.Jackson (C)** / Evanilson (VC) / Isak / Palmer / Rogers / Tavernier spine with Rice on the bench and Raya on the bench. History total **782** / OR ~2.71m / bank **£0.1m** / value **£102.5m** / **active_chip=none** / **0 transfers**. Into GW15: hold chips; captain among owned attackers/mids (Isak LEE H / Evanilson / Tavernier / Palmer / N.Jackson schools) — no Haaland without a WC plan; Rice remains available from prior derby start; do not force Haaland without restructuring.

## Official entry state

| entry | arm | GW13 pts | GW14 pts | total (history) | current OR |
|---|---|---:|---:|---:|---:|
| 8522487 | Haaland | 36 | 55 | 784 | ~2.62m |
| 7337262 | no Haaland | 37 | 49 | 782 | ~2.71m |

| entry | GW14 transfers | active chip | bank | value |
|---|---:|---|---:|---:|
| 8522487 | 0 | none | 1.3 | 100.7 |
| 7337262 | 0 | none | 0.1 | 102.5 |

Public endpoints do not expose current free transfers for GW15, pending transfers, purchase prices or selling prices. Manager state remains degraded for the next window. Chips history still empty for both entries.

## Authoritative squads, prices and flags (Tuesday morning bootstrap)

### 8522487 — Haaland arm (GW14 picks)

| role | player | club | price | status | note |
|---|---|---|---:|---|---|
| GK | Verbruggen | BHA | 4.8 | a | XI; ep_next **5.8** |
| DEF | Van Hecke | TOT | 5.3 | a | XI |
| DEF | De Cuyper | BHA | 5.7 | a | XI |
| DEF | Gabriel | ARS | 8.2 | a | XI |
| MID | Groß | BHA | 6.4 | a | XI |
| MID | Gibbs-White | NFO | 8.0 | a | XI; ep_next **6.5** |
| MID | Dewsbury-Hall | EVE | 6.7 | a | XI; ep_next **4.8** |
| MID | Tavernier | BOU | 7.0 | a | XI; ep_next **5.2** |
| FWD | Haaland | MCI | 15.8 | a | uncapped; midweek Barça **start** (`model:3e032247…`); ep_next **6.2**; prefer **(C)** for GW15 |
| FWD | Evanilson | BOU | 6.8 | a | **VC** in GW14; ep_next **4.2** |
| FWD | N.Jackson | AVL | 7.1 | a | **C** in GW14; ep_next **1.8** |
| BEN | Dubravka | TOT | 3.8 | a | |
| BEN | E.Le Fée | SUN | 5.6 | i | **forced GW15 sell** — knee; PL hub still lists absentee (`model:9ca25659…`) |
| BEN | Castagne | FUL | 4.5 | a | |
| BEN | van Ewijk | COV | 3.9 | a | |

### 7337262 — no-Haaland arm (GW14 picks)

| role | player | club | price | status | note |
|---|---|---|---:|---|---|
| GK | Verbruggen | BHA | 4.8 | a | XI |
| DEF | Truffert | BOU | 5.4 | a | XI |
| DEF | De Cuyper | BHA | 5.7 | a | XI |
| DEF | Gabriel | ARS | 8.2 | a | XI |
| MID | Rogers | CHE | 8.0 | a | XI |
| MID | Palmer | CHE | 9.5 | a | XI |
| MID | Tavernier | BOU | 7.0 | a | XI |
| MID | Rice | ARS | 7.4 | a | BEN; prior derby start still stands |
| FWD | Evanilson | BOU | 6.8 | a | **VC** |
| FWD | N.Jackson | AVL | 7.1 | a | **C** |
| FWD | Isak | LIV | 9.4 | a | XI; LEE (H) for GW15 |
| BEN | Raya | ARS | 6.2 | a | |
| BEN | Guéhi | MCI | 5.9 | a | |
| BEN | Castagne | FUL | 4.5 | a | |
| BEN | Anderson | MCI | 6.2 | a | |

## Chip and transfer notes for live entries

- Neither entry has played BB / FH / WC / TC yet (chips history empty).
- 8522487: priority FT for GW15 remains **E.Le Fée → playing MID** (advisory maps Alysson); prefer **Haaland (C)** because Bruno is not owned; do not FH15 by default.
- 7337262: no E.Le Fée hole; captain among owned assets (Isak vs Leeds is the strongest owned ceiling); still no Haaland without WC.
