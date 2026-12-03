# Live entry decision input — 2026-12-03

- observed_at: 2026-12-03T07:01:44Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW14 **2026-12-05T11:00:00Z**
- GW13 deadline already locked 2026-12-01T18:30:00Z; GW13 **is_current** (not finished); TOT v FUL remains tonight **2026-12-03T20:00:00Z**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-03.md` (reconstructed 15 is **not** either owned squad)

## Executive decision

**Haaland arm (8522487):** Public GW13 picks still show **E.Le Fée owned** and **N.Jackson (C)** / Haaland uncapped / **active_chip=none** / bank **£1.3m** / value **£100.6m**. History total **721** / OR ~3.09m / GW13 pts **36** (midweek in progress). Into GW14: **force E.Le Fée sell** (bootstrap knee / Expected back 13 Dec; no admit-ready SAFC ISO) — Alysson remains the advisory mapping; prefer **Haaland (C)** if Bruno is not owned (this entry does not own Bruno) with Evanilson/Tavernier/Gibbs-White as vice schools; hold WC/BB/FH; unused TC → prefer Haaland Hull GW16. Do not chase Gakpo (`model:6844e678…`), Gravenberch (`model:42c15740…`), João Pedro (`model:f46efdf8…`), or Semenyo (City matchday return; host rejected recovery).

**No-Haaland arm (7337262):** Public GW13 picks show **N.Jackson (C)** / Evanilson (VC) / Isak / Palmer / Rogers / Tavernier spine with Rice on the bench and Raya on the bench. History total **734** / OR ~2.57m / bank **£0.1m** / value **£102.6m** / **active_chip=none**. Into GW14: hold chips; captain among owned attackers/mids (Tavernier / Evanilson / Isak / Palmer / N.Jackson schools) — no Haaland without a WC plan; Arteta named Rice among Brentford substitutes (Lane A recovery **rejected**); do not force Haaland without restructuring.

## Official entry state

| entry | arm | GW12 pts | GW13 pts (live) | total (history) | current OR |
|---|---|---:|---:|---:|---:|
| 8522487 | Haaland | 51 | 36 | 721 | ~3.09m |
| 7337262 | no Haaland | 35 | 37 | 734 | ~2.57m |

| entry | GW13 transfers | active chip | bank | value |
|---|---:|---|---:|---:|
| 8522487 | 0 | none | 1.3 | 100.6 |
| 7337262 | 0 | none | 0.1 | 102.6 |

Public endpoints do not expose current free transfers for GW14, pending transfers, purchase prices or selling prices. Manager state remains degraded for the next window. Chips history still empty for both entries.

## Authoritative squads, prices and flags (Thursday morning bootstrap)

### 8522487 — Haaland arm (GW13 picks locked)

| role | player | club | price | status | note |
|---|---|---|---:|---|---|
| GK | Verbruggen | BHA | 4.8 | a | XI |
| DEF | Van Hecke | TOT | 5.3 | a | XI |
| DEF | Gabriel | ARS | 8.1 | a | XI |
| DEF | De Cuyper | BHA | 5.6 | a | XI |
| MID | Groß | BHA | 6.4 | a | XI |
| MID | Tavernier | BOU | 6.9 | a | XI; ep_next **5.5** |
| MID | E.Le Fée | SUN | 5.7 | i | XI; **forced GW14 sell** — knee, Expected back 13 Dec |
| MID | Dewsbury-Hall | EVE | 6.7 | a | XI |
| FWD | Evanilson | BOU | 6.7 | a | **VC**; ep_next **6.0** |
| FWD | N.Jackson | AVL | 7.2 | a | **C** (advisory preferred Haaland if Bruno not owned) |
| FWD | Haaland | MCI | 15.7 | a | uncapped; City beat Leeds midweek |
| BEN | Dubravka | — | 3.9 | a | |
| BEN | Gibbs-White | NFO | 7.9 | a | ep_next **7.0** |
| BEN | Castagne | FUL | 4.5 | a | |
| BEN | van Ewijk | COV | 3.9 | a | |

### 7337262 — no-Haaland arm (GW13 picks locked)

| role | player | club | price | status | note |
|---|---|---|---:|---|---|
| GK | Verbruggen | BHA | 4.8 | a | XI |
| DEF | Truffert | — | 5.4 | a | XI |
| DEF | De Cuyper | BHA | 5.6 | a | XI |
| DEF | Gabriel | ARS | 8.1 | a | XI |
| MID | Rogers | CHE | 8.1 | a | XI |
| MID | Palmer | CHE | 9.6 | a | XI; ep_next **2.0** |
| MID | Tavernier | BOU | 6.9 | a | XI |
| MID | Rice | ARS | 7.4 | a | BEN; prior doubtful ledger; Arteta named among BRE substitutes (recovery rejected) |
| FWD | Evanilson | BOU | 6.7 | a | **VC** |
| FWD | N.Jackson | AVL | 7.2 | a | **C** |
| FWD | Isak | LIV | 9.5 | a | XI; ep_next **4.2** |
| BEN | Raya | ARS | 6.2 | a | |
| BEN | Guéhi | MCI | 5.9 | a | |
| BEN | Castagne | FUL | 4.5 | a | |
| BEN | Anderson | MCI | 6.2 | d | flagged |

## Chip and transfer notes for live entries

- Neither entry has played BB / FH / WC / TC yet (chips history empty).
- 8522487: priority FT for GW14 is **E.Le Fée → playing MID** (advisory maps Alysson); prefer **Haaland (C)** because Bruno is not owned; do not FH14 by default.
- 7337262: no E.Le Fée hole; captain among owned assets; still no Haaland without WC.
- Both: reject Semenyo/Gakpo/João Pedro chase into either squad before Friday pressers.
