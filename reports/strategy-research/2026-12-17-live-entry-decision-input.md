# Live entry decision input — 2026-12-17

- observed_at: 2026-12-17T07:02:03Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW16 **2026-12-19T11:00:00Z**
- GW15 **finished=true** (avg **55**); GW16 **is_next**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-17.md` (reconstructed 15 is **not** either owned squad)

## Executive decision

**Haaland arm (8522487):** Public GW15 picks show a rebuilt XI around **Haaland (C)** / Gibbs-White (VC) / Barnes / Tavernier / Groß / Dewsbury-Hall / Gabriel / De Cuyper / Castagne / Verbruggen with Evanilson + Van Hecke + van Ewijk on the bench (N.Jackson also started). History total **842** / OR ~2.77m / GW15 pts **58** / **1 transfer** / bank **£0.5m** / value **£100.9m** / **active_chip=none**. Into GW16: prefer **Haaland (C)** and, if the first-half TC remains unused, **TC Haaland vs Hull (H)**; **Van Hecke remains host-admitted unavailable** (`model:62840d00…`) — plan DEF cover / FT before the deadline rather than blindly starting him; do not force the reconstructed Cherki/Wissa/Bruno/Alysson names onto this owned squad; refuse Semenyo chase without host-admitted recovery.

**No-Haaland arm (7337262):** Public GW15 picks show **Isak (C) with active_chip=3xc** / Barnes (VC) / Palmer / Anderson / Rice / Guéhi / De Cuyper / Gabriel / Van Hecke / Verbruggen / Evanilson / N.Jackson. History total **837** / OR ~2.98m / GW15 pts **55** / **2 transfers** / bank **£0.6m** / value **£102.0m**. **TC already used in GW15** — no first-half Triple Captain remains. Into GW16: hold remaining chips; captain among owned assets (no Haaland without a WC/FH plan); **same Van Hecke illness flag** applies; do not assume advisory Haaland TC maps to this entry.

## Official entry state

| entry | overall pts | OR | GW15 pts | transfers GW15 | chip | bank | value |
|---|---:|---:|---:|---:|---|---:|---:|
| 8522487 | 842 | ~2.77m | 58 | 1 | none | £0.5m | £100.9m |
| 7337262 | 837 | ~2.98m | 55 | 2 | **3xc** (Isak) | £0.6m | £102.0m |

## Availability overlay (shared)

- Van Hecke unavailable (`model:62840d00…`) — Spurs illness miss vs Hull; FPL `d`/75%
- Mitchell unavailable (`model:48a7656c…`) — Frank: midweek too early; Sunday only a chance; FPL `d`/75%
- E.Le Fée unavailable (`model:fc0eb511…`) — SAFC Le Bris: still too early
- Xhaka unavailable (`model:712ec49d…`) — SAFC
- Virgil unavailable (`model:94637429…`) — LFC cup update
- Gravenberch unavailable (`model:8af5123c…`)
- Tonali unavailable (`model:66db2c51…`)
- Tosin doubtful (`model:bdcf9512…`)
- McBurnie doubtful (`model:9bf8e1c8…`) — Hull opponent colour for Haaland TC
- Dunk unavailable (`model:3587317d…`) — Brighton re-injury
- Cherki available cup start (`model:592238b0…`) — minutes still uncertain for PL
- Evanilson available cup start (`model:d168a348…`)
- João Pedro / Emegha / Saka remain outs (Saka FPL `i`/0% briefing-only today)

## Host handoff

- Account writes: false
- Owner approval still required
- Ledger tip: `f4e320b1…`
