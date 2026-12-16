# Live entry decision input — 2026-12-16

- observed_at: 2026-12-16T07:03:43Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW16 **2026-12-19T11:00:00Z**
- GW15 **finished=true** (avg **55**); GW16 **is_next**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-16.md` (reconstructed 15 is **not** either owned squad)

## Executive decision

**Haaland arm (8522487):** Public GW15 picks show a rebuilt XI around **Haaland (C)** / Gibbs-White (VC) / Barnes / Tavernier / Groß / Dewsbury-Hall / Gabriel / De Cuyper / Castagne / Verbruggen with Evanilson + Van Hecke + van Ewijk on the bench. History total **842** / OR ~2.77m / GW15 pts **58** / **1 transfer** / bank **£0.5m** / value **£100.9m** / **active_chip=none**. Into GW16: prefer **Haaland (C)** and, if the first-half TC remains unused, **TC Haaland vs Hull (H)**; **Van Hecke remains host-admitted unavailable** (`model:3f64be30…`) — plan DEF cover / FT before the deadline rather than blindly starting him; do not force the reconstructed Cherki/Wissa/Bruno/Alysson names onto this owned squad; refuse Semenyo chase without host-admitted recovery.

**No-Haaland arm (7337262):** Public GW15 picks show **Isak (C) with active_chip=3xc** / Barnes (VC) / Palmer / Anderson / Rice / Guéhi / De Cuyper / Gabriel / Van Hecke / Verbruggen. History total **837** / OR ~2.98m / GW15 pts **55** / **2 transfers** / bank **£0.6m** / value **£102.0m**. **TC already used in GW15** — no first-half Triple Captain remains. Into GW16: hold remaining chips; captain among owned assets (no Haaland without a WC/FH plan); **same Van Hecke illness flag** applies; do not assume advisory Haaland TC maps to this entry.

## Official entry state

| entry | overall pts | OR | GW15 pts | transfers GW15 | chip | bank | value |
|---|---:|---:|---:|---:|---|---:|---:|
| 8522487 | 842 | ~2.77m | 58 | 1 | none | £0.5m | £100.9m |
| 7337262 | 837 | ~2.98m | 55 | 2 | **3xc** (Isak) | £0.6m | £102.0m |

## Availability overlay (shared)

- Van Hecke unavailable (`model:3f64be30…`) — Spurs illness miss vs Hull; FPL `d`/75%
- Mitchell unavailable (`model:22e32117…`) — omitted from CPFC XI/bench vs United
- E.Le Fée unavailable (`model:bba37459…`) — SAFC Le Bris: still too early
- Xhaka unavailable (`model:cd503e88…`) — SAFC
- Virgil unavailable (`model:314e0c33…`) — LFC cup update
- Gravenberch unavailable (`model:f01dc572…`)
- Tonali unavailable (`model:bf71e86d…`)
- Tosin doubtful (`model:ad8b8130…`)
- McBurnie doubtful (`model:1c4847a5…`) — Hull opponent colour for Haaland TC
- Ruggeri available watchlist-only (`model:938dfaa2…`)
- Saliba available watchlist-only (`model:e0815a8e…`)
- Onana unavailable (`model:b97b7f86…`)
- João Pedro / Emegha remain prior-ledger outs

## Host handoff

- Account writes: false
- Owner approval still required
- Ledger tip: `3e773f80…`
