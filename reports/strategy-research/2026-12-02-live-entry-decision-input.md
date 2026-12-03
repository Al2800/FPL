# Live entry decision input — 2026-12-02

- observed_at: 2026-12-02T07:04:19Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW14 **2026-12-05T11:00:00Z**
- GW13 deadline already locked 2026-12-01T18:30:00Z; GW13 **is_current** (not finished); midweek fixtures in progress / tonight
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-02.md` (reconstructed 15 is **not** either owned squad)

## Executive decision

**Haaland arm (8522487):** Public GW13 picks still show **E.Le Fée owned** and **N.Jackson (C)** / Haaland uncapped / **active_chip=none** / bank **£1.3m** / value **£100.6m**. History total **685** / OR ~2.84m / GW13 pts still **0** pre-finalisation. Into GW14: **force E.Le Fée sell** (bootstrap knee / Expected back 13 Dec; no admit-ready SAFC ISO) — Alysson remains the advisory mapping; prefer **Bruno (C)** vs Coventry with **Haaland (VC)** vs Brentford; hold WC/BB/FH; unused TC → prefer Haaland Hull GW16. Do not chase Gakpo (`model:67bde2d7…`), Gravenberch (`model:314628b4…`), or João Pedro (`model:affff5ed…`).

**No-Haaland arm (7337262):** Public GW13 picks show **N.Jackson (C)** / Evanilson (VC) / Isak / Palmer / Rogers / Tavernier spine with Rice doubtful on the bench (`model:7e0795ff…`) and Raya available on the bench (`model:58cce809…`). History total **697** / OR ~2.31m / bank **£0.1m** / value **£102.6m** / **active_chip=none**. Into GW14: hold chips; captain among owned attackers/mids (Tavernier / Evanilson / Isak / Palmer schools) — no Haaland without a WC plan; do not force Haaland without restructuring.

## Official entry state

| entry | arm | GW12 pts | total (history) | current OR |
|---|---|---:|---:|---:|
| 8522487 | Haaland | 51 | 685 | ~2.84m |
| 7337262 | no Haaland | 35 | 697 | ~2.31m |

| entry | GW13 transfers (so far) | active chip | bank | value |
|---|---:|---|---:|---:|
| 8522487 | 0 | none | 1.3 | 100.6 |
| 7337262 | 0 | none | 0.1 | 102.6 |

Public endpoints do not expose current free transfers for GW14, pending transfers, purchase prices or selling prices. Manager state remains degraded for the next window. Chips history still empty for both entries.

## Authoritative squads, prices and flags (Wednesday morning bootstrap)

### 8522487 — Haaland arm (GW13 picks locked)

| role | player | club | price | status | note |
|---|---|---|---:|---|---|
| GK | Verbruggen | BHA | 4.8 | a | XI |
| DEF | Van Hecke | TOT | 5.3 | a | XI |
| DEF | Gabriel | ARS | 8.1 | a | XI |
| DEF | De Cuyper | BHA | 5.6 | a | XI |
| MID | Groß | BHA | 6.4 | a | XI |
| MID | Tavernier | BOU | 6.9 | a | XI; ep_this **5.2** |
| MID | E.Le Fée | SUN | 5.7 | i | XI; **forced GW14 sell** — knee, Expected back 13 Dec |
| MID | Dewsbury-Hall | EVE | 6.7 | a | XI |
| FWD | Evanilson | BOU | 6.7 | a | **VC**; ep_this **5.5** |
| FWD | N.Jackson | AVL | 7.3 | a | **C** (advisory preferred Haaland) |
| FWD | Haaland | MCI | 15.7 | a | uncapped; advisory preferred **(C)** vs LEE |
| BEN | Dubravka | — | 3.9 | a | |
| BEN | Gibbs-White | NFO | 7.9 | a | |
| BEN | Castagne | FUL | 4.5 | a | |
| BEN | van Ewijk | COV | 3.9 | a | |

### 7337262 — no-Haaland arm (GW13 picks locked)

| role | player | club | price | status | note |
|---|---|---|---:|---|---|
| GK | Verbruggen | BHA | 4.8 | a | XI |
| DEF | Truffert | — | 5.4 | a | XI |
| DEF | De Cuyper | BHA | 5.6 | a | XI |
| DEF | Gabriel | ARS | 8.1 | a | XI |
| MID | Rogers | CHE | 8.2 | a | XI |
| MID | Palmer | CHE | 9.7 | a | XI; ep_this **1.5** |
| MID | Tavernier | BOU | 6.9 | a | XI |
| MID | Rice | ARS | 7.5 | d | BEN risk; ledger doubtful `model:7e0795ff…` |
| FWD | Evanilson | BOU | 6.7 | a | **VC** |
| FWD | N.Jackson | AVL | 7.3 | a | **C** |
| FWD | Isak | LIV | 9.5 | a | XI; ep_this **3.8** |
| BEN | Raya | ARS | 6.2 | a | ledger available `model:58cce809…` |
| BEN | Guéhi | MCI | 5.9 | a | |
| BEN | Castagne | FUL | 4.5 | a | |
| BEN | Anderson | — | 6.2 | a | |

## Chip and transfer notes for live entries

- Neither entry has played BB / FH / WC / TC yet (chips history empty).
- 8522487: priority FT for GW14 is **E.Le Fée → playing MID** (advisory maps Alysson); prefer **Bruno (C)** / Haaland (VC) if Bruno is owned — otherwise Haaland (C) remains the safe Haaland-arm default; do not FH14 by default.
- 7337262: no E.Le Fée hole; Raya risk cleared; Rice remains doubtful through Brentford midweek; captain among owned assets; still no Haaland without WC.
- Account writes: false. Owner approval still required.
