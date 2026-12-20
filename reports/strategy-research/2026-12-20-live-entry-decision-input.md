# Live entry decision input — 2026-12-20

- observed_at: 2026-12-20T07:00:40Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW17 **2026-12-26T11:00:00Z**
- GW16 **is_current** / unfinished (deadline passed 2026-12-19T11:00:00Z); GW17 **is_next**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-20.md` (reconstructed 15 is **not** either owned squad)

## Executive decision

**Haaland arm (8522487):** Public GW16 picks show **Haaland (C)** / Gibbs-White (VC) / Barnes / Tavernier / Groß / Dewsbury-Hall / N.Jackson / Gabriel / De Cuyper / Van Hecke / Verbruggen with Evanilson + Castagne + van Ewijk + Dubravka on the bench. Partial GW16: history total **892** / OR ~2.60m / GW16 pts **50** so far / **0 transfers** / bank **£0.5m** / value **£100.9m** / **active_chip=none**. Haaland brace (**13**) already landed. Into GW17: keep **Haaland (C)** vs Newcastle (A); **do not play leftover first-half TC** on that away fixture by default; Barnes (**18** at Brentford) stays a core MID — no need to chase the advisory Wissa→DCL rename (this entry does not own Wissa); prefer owned XI order that starts Barnes and keeps Van Hecke if selected; refuse Semenyo chase without host-admitted recovery; do not dump Evanilson on João Pedro training optimism alone (`model:5a91c8f9…`).

**No-Haaland arm (7337262):** Public GW16 picks show **Tavernier (C)** / Isak (VC) / Palmer / Anderson / Rice / Guéhi / De Cuyper / Gabriel / Verbruggen / Evanilson / N.Jackson with Barnes + Van Hecke + Truffert + Raya on the bench. Partial GW16: history total **854** / OR ~4.08m / GW16 pts **17** so far / **0 transfers** / bank **£0.6m** / value **£101.9m**. **TC already used on Isak in GW15** — no first-half Triple Captain remains. Into GW17: **start owned Barnes** (ep_next **9.0**; haul vs Brentford) over weaker MID/FWD minutes; captain among owned assets (no Haaland without WC/FH); hold remaining chips unless ≥3 holes appear; Van Hecke remains a usable DEF if selected.

## Official entry state

| entry | overall pts | OR | GW16 pts (partial) | transfers GW16 | chip | bank | value |
|---|---:|---:|---:|---:|---|---:|---:|
| 8522487 | 892 | ~2.60m | 50 | 0 | none | £0.5m | £100.9m |
| 7337262 | 854 | ~4.08m | 17 | 0 | **3xc** spent GW15 (Isak) | £0.6m | £101.9m |

## Availability overlay (shared)

- Wissa: **suspended GW17** (`model:f034d1e0…`); FPL `s`/0% until 30 Dec — relevant to advisory reconstructed XV, not these owned squads
- Haaland: available started_match brace (`model:7e6f845e…`); FPL `a`/100% / ep_next **7.3** / £15.9m
- Van Hecke: started Anfield; FPL `a`/100%; host **rejected** `available` on supersession — advisory/live still treat as available
- Calvert-Lewin: started Fulham brace; FPL `a`/100% / ep_next **7.3**; host **rejected** `available` on supersession — advisory FT target only
- Mitchell unavailable (`model:2d2db00f…`) — Frank: could be too tight; FPL `d`/25%
- João Pedro doubtful (`model:5a91c8f9…`) — still assessing for Monday
- Emegha unavailable — few weeks, hamstring
- Evanilson available (`model:a32a5a5e…`) — started vs Coventry
- Bogle available (`model:edb3d87d…`)
- Virgil doubtful (`model:eed13d03…`); Gravenberch unavailable; Dunk unavailable; Saka unavailable; Callum Wilson unavailable; Tosin unavailable; Wood unavailable
- Cherki — 83′ vs Hull (progress); still a rotation watch for Newcastle away
- Semenyo — do not re-emit available without clean supersession chain

## Host handoff

- Account writes: false
- Owner approval still required
- Ledger tip: `939f197e…`
