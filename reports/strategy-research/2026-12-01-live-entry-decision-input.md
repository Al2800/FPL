# Live entry decision input — 2026-12-01

- observed_at: 2026-12-01T07:02:52Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW13 **2026-12-01T18:30:00Z**
- GW12 deadline already locked 2026-11-27T18:30:00Z; GW12 **finished + data_checked** (still **is_current**)
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-01.md` (reconstructed 15 is **not** either owned squad)

## Executive decision

**Haaland arm (8522487):** Entry-history shows GW12 **51** / total **685** / OR ~2.82m with **active_chip=none** (N.Jackson (C); Haaland uncapped). Into GW13: **force E.Le Fée sell** (bootstrap knee / Expected back 13 Dec) — Alysson is the advisory mapping; **Haaland (C)** vs Leeds (H); hold WC/BB/FH; unused TC → prefer Haaland Hull GW16 (Leeds is the early alternative). Do not chase Gakpo (`model:6cc9892abe…`) or Gravenberch (`model:0ae70d2566…`). Raya recovery (`model:6872b16e…`) is irrelevant to this owned GK set.

**No-Haaland arm (7337262):** Entry-history shows GW12 **35** / total **697** / OR ~2.29m with **active_chip=none**. Raya now ledger **available** after starting vs City (`model:6872b16e…`) — prior GK risk clears. Into GW13: hold chips; captain among Palmer / Rogers / Tavernier / Evanilson / N.Jackson / Isak / Wirtz schools (no Haaland without a WC plan); Rice remains **doubtful** (`model:4e31d26d91…`) on the bench. Do not force Haaland without restructuring.

## Official entry state

| entry | arm | GW12 pts | total (history) | current OR |
|---|---|---:|---:|---:|
| 8522487 | Haaland | 51 | 685 | ~2.82m |
| 7337262 | no Haaland | 35 | 697 | ~2.29m |

| entry | GW12 transfers | GW12 transfer cost | active chip |
|---|---:|---:|---|
| 8522487 | 1 | 0 | none |
| 7337262 | 0 | 0 | none |

Public endpoints do not expose current free transfers for GW13, pending transfers, purchase prices or selling prices. Manager state remains degraded for the next window. Chips history still empty for both entries.

## Authoritative squads, prices and flags (Tuesday morning bootstrap)

### 8522487 — Haaland arm (GW12 picks; GW13 picks not yet set)

| role | player | club | price | status | note |
|---|---|---|---:|---|---|
| GK | Verbruggen | BHA | 4.8 | a | XI |
| DEF | Van Hecke | TOT | 5.3 | a | XI; ep_next **5.7** |
| DEF | Gabriel | ARS | — | a | XI |
| DEF | De Cuyper | BHA | — | a | XI |
| MID | Groß | BHA | — | a | XI |
| MID | Tavernier | BOU | 6.9 | a | XI; ep_next **7.0** |
| MID | E.Le Fée | SUN | 5.7 | i | XI; **forced sell** — knee, Expected back 13 Dec |
| MID | Dewsbury-Hall | EVE | — | a | XI |
| FWD | Evanilson | BOU | 6.7 | a | **VC**; ep_next **7.3** |
| FWD | N.Jackson | AVL | 7.3 | a | **C** in GW12; ep_next **5.0** |
| FWD | Haaland | MCI | 15.7 | a | uncapped in GW12; restore **(C)** vs LEE |
| BEN | Dubravka | — | — | a | |
| BEN | Gibbs-White | NFO | 7.8 | a | |
| BEN | Castagne | FUL | — | a | |
| BEN | van Ewijk | COV | 3.9 | a | |

### 7337262 — no-Haaland arm (GW12 picks; GW13 picks not yet set)

| role | player | club | price | status | note |
|---|---|---|---:|---|---|
| GK | Verbruggen | BHA | 4.8 | a | XI |
| DEF | Gabriel | ARS | — | a | XI |
| DEF | Truffert | — | — | a | XI |
| DEF | De Cuyper | BHA | — | a | XI |
| DEF | Guéhi | MCI | 5.9 | a | XI |
| MID | Palmer | — | — | a | XI |
| MID | Tavernier | BOU | 6.9 | a | XI |
| MID | Rogers | CHE | 8.2 | a | XI |
| FWD | N.Jackson | AVL | 7.3 | a | **C** in GW12 |
| FWD | Isak | LIV | 9.5 | a | XI; ep_next **4.2** |
| FWD | Evanilson | BOU | 6.7 | a | **VC** |
| BEN | Raya | ARS | 6.2 | a | ledger available `model:6872b16e…` |
| BEN | Rice | ARS | 7.5 | d | ledger doubtful `model:4e31d26d91…` |
| BEN | Castagne | FUL | — | a | |
| BEN | Anderson | MCI | 6.2 | a | |

## Chip and transfer notes for live entries

- Neither entry has played BB / FH / WC / TC yet (chips history empty).
- 8522487: priority FT is **E.Le Fée → playing MID** (advisory maps Alysson); captain **Haaland**; do not FH13 by default.
- 7337262: no E.Le Fée hole; Raya risk cleared; captain among owned attackers/mids; still no Haaland without WC.
- Account writes: false. Owner approval still required.
