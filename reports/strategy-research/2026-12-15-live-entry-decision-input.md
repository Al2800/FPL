# Live entry decision input — 2026-12-15

- observed_at: 2026-12-15T07:03:07Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW16 **2026-12-19T11:00:00Z**
- GW15 **is_current** (all 10 ties started after Hull–Spurs; bootstrap still `finished=false`); GW16 **is_next**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-15.md` (reconstructed 15 is **not** either owned squad)

## Executive decision

**Haaland arm (8522487):** Public GW15 picks show a rebuilt XI around **Haaland (C)** / Gibbs-White (VC) / Barnes / Tavernier / Groß / Dewsbury-Hall / Gabriel / De Cuyper / Van Hecke / Verbruggen with Evanilson on the bench. History total **841** / OR ~2.69m / GW15 pts **57** / **1 transfer** / bank **£0.5m** / value **£100.9m** / **active_chip=none**. Into GW16: prefer **Haaland (C)** and, if the first-half TC remains unused, **TC Haaland vs Hull (H)**; **Van Hecke is now host-admitted unavailable** (`model:8a673c73…`) — this owned squad should plan a DEF cover / FT before the deadline rather than blindly starting him; do not force the reconstructed Cherki/Wissa/Bruno/Alysson names onto this owned squad; refuse Semenyo chase without host-admitted recovery.

**No-Haaland arm (7337262):** Public GW15 picks show **Isak (C) with active_chip=3xc** / Barnes (VC) / Palmer / Anderson / Rice / Guéhi / De Cuyper / Gabriel / Van Hecke / Verbruggen. History total **835** / OR ~2.94m / GW15 pts **53** / **2 transfers** / bank **£0.6m** / value **£102.0m**. **TC already used in GW15** — no first-half Triple Captain remains. Into GW16: hold remaining chips; captain among owned assets (no Haaland without a WC/FH plan); **same Van Hecke illness flag** applies to this entry’s defence; do not assume advisory Haaland TC maps to this entry.

## Official entry state

| entry | overall pts | OR | GW15 pts | transfers GW15 | chip | bank | value |
|---|---:|---:|---:|---:|---|---:|---:|
| 8522487 | 841 | ~2.69m | 57 | 1 | none | £0.5m | £100.9m |
| 7337262 | 835 | ~2.94m | 53 | 2 | **3xc** (Isak) | £0.6m | £102.0m |

## Availability overlay (shared)

- Van Hecke unavailable (`model:8a673c73…`) — Spurs illness miss vs Hull; FPL `d`/75%
- Mitchell unavailable (`model:1b0ed7e8…`) — omitted from CPFC XI/bench vs United
- João Pedro unavailable (`model:99f87de6…`)
- Emegha unavailable (`model:67b71b27…`) — Chelsea watchlist
- Tonali unavailable (`model:f9dc3954…`) — Spurs watchlist
- Tosin doubtful (`model:59c06746…`) — Spurs watchlist
- Ruggeri available watchlist-only (`model:70905ee3…`)
- Saliba available watchlist-only (`model:fff198b0…`)
- E.Le Fée still bootstrap `i` (PL hub refresh host 403)
- Haaland **6** in GW15; Alysson **13**; Cherki **1** (**8′**); Wissa **1**; Bogle **6**

## Host handoff

- Account writes: false
- Owner approval still required
- Ledger tip: `5db467d8…`
