# Live entry decision input — 2026-12-19

- observed_at: 2026-12-19T07:03:41Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW16 **2026-12-19T11:00:00Z** (~4h)
- GW15 **finished=true** (avg **55**); GW16 **is_next**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-19.md` (reconstructed 15 is **not** either owned squad)

## Executive decision

**Haaland arm (8522487):** Public GW15 picks show a rebuilt XI around **Haaland (C)** / Gibbs-White (VC) / Barnes / Tavernier / Groß / Dewsbury-Hall / Gabriel / De Cuyper / Castagne / Verbruggen with Evanilson + Van Hecke + van Ewijk on the bench (N.Jackson also started). History total **842** / OR ~2.77m / GW15 pts **58** / **1 transfer** / bank **£0.5m** / value **£100.9m** / **active_chip=none**. Into GW16: prefer **Haaland (C)** and, if the first-half TC remains unused, **TC Haaland vs Hull (H)** (`model:a80953b5…`); **promote owned Van Hecke into the XI** on Spurs declared availability + FPL `a`/100% (host rejected ledger `available` on supersession — treat as briefing/bootstrap override, not a fresh illness); keep van Ewijk as cover; do not force the reconstructed Cherki/Wissa/Bruno/Alysson names onto this owned squad; refuse Semenyo chase without host-admitted recovery; do not treat Alonso’s João Pedro training update (`model:9386f002…`) as a reason to dump Evanilson without a declared Chelsea start.

**No-Haaland arm (7337262):** Public GW15 picks show **Isak (C) with active_chip=3xc** / Barnes (VC) / Palmer / Anderson / Rice / Guéhi / De Cuyper / Gabriel / Van Hecke / Verbruggen / Evanilson / N.Jackson. History total **837** / OR ~2.98m / GW15 pts **55** / **2 transfers** / bank **£0.6m** / value **£102.0m**. **TC already used in GW15** — no first-half Triple Captain remains. Into GW16: hold remaining chips; captain among owned assets (no Haaland without a WC/FH plan); **same Van Hecke availability override** applies (start him if still owned); do not assume advisory Haaland TC maps to this entry.

## Official entry state

| entry | overall pts | OR | GW15 pts | transfers GW15 | chip | bank | value |
|---|---:|---:|---:|---:|---|---:|---:|
| 8522487 | 842 | ~2.77m | 58 | 1 | none | £0.5m | £100.9m |
| 7337262 | 837 | ~2.98m | 55 | 2 | **3xc** (Isak) | £0.6m | £102.0m |

## Availability overlay (shared)

- Van Hecke: Spurs **declared available** for Anfield (18 Dec discovery lead); FPL `a`/100% / ep_next **3.0**; host **rejected** `available` candidate on supersession — advisory starts him anyway
- Mitchell unavailable (`model:296661f4…`) — Frank: could be too tight; FPL `d`/25%
- Haaland available (`model:a80953b5…`) — Maresca all-fit except Kovačić
- João Pedro doubtful (`model:9386f002…`) — still assessing for Monday
- Emegha unavailable (`model:625cc9b0…`) — few weeks, hamstring
- Evanilson available refresh (`model:2c2f2e4b…`) — Rose: whole squad / no fresh injuries
- Virgil doubtful (`model:fcf105cc…`) — difficult vs Spurs, not ruled out
- Gravenberch unavailable (`model:f1d38fdf…`)
- Dunk unavailable (`model:3efa1789…`)
- Calvert-Lewin doubtful (`model:d0dff8e0…`)
- Aaronson / Okafor unavailable; Saka unavailable (`model:128d5254…`); Callum Wilson unavailable (`model:7583a9bc…`); Tosin unavailable (`model:f3cf7608…`)
- E.Le Fée / Xhaka — prior SAFC claims; Dec 17 pages still briefing-only (no ISO `published_at`)
- Cherki — City all-fit colour only; PL minutes still uncertain
- Tonali available candidate host-rejected (same supersession reason as Van Hecke)

## Host handoff

- Account writes: false
- Owner approval still required
- Ledger tip: `f178bd54…`
