# Live entry decision input — 2026-12-24

- observed_at: 2026-12-24T07:03:05Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW17 **2026-12-26T11:00:00Z**
- GW16 **finished=true** / data_checked; GW17 **is_next**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-24.md` (reconstructed 15 is **not** either owned squad)
- ledger tip: `07188144919c34a628b234bfabc1065f8376afb5a776d84535d2a9d4f1775365`

## Executive decision

**Haaland arm (8522487):** Public GW16 picks show **Haaland (C)** / Gibbs-White (VC) / Barnes / Tavernier / Groß / Dewsbury-Hall / Gabriel / De Cuyper / Van Hecke / Verbruggen / N.Jackson with Evanilson + Castagne + van Ewijk on the bench. History total **931** / OR ~**2.39m** / GW16 pts **89** / **0 transfers** / bank **£0.5m** / value **£100.9m** / **active_chip=none**. Into GW17: prefer **Haaland (C)** vs NEW (A); **do not auto-fire leftover TC** on Newcastle away despite first-half chip expiry after GW19; this entry **does not own Wissa** so the advisory Wissa→DCL rename does **not** map 1:1 — only take a hit if an owned hole appears; **start Van Hecke** (BOU H); keep Mitchell-equivalent cover via owned DEF; refuse Semenyo chase; do not dump Evanilson for João Pedro on a start-TBD Boxing Day decision (`model:7f33d912…`).

**No-Haaland arm (7337262):** Public GW16 picks show **Tavernier (C)** / Isak (VC) / Palmer / Anderson / Rice / Guéhi / De Cuyper / Gabriel / Van Hecke / Verbruggen / Evanilson / N.Jackson with Barnes on the bench. History total **886** / OR ~**4.05m** / GW16 pts **49** / **0 transfers** / bank **£0.6m** / value **£101.9m**. **TC already used on Isak in GW15** — no first-half Triple Captain remains. Into GW17: **start Barnes** (ep_next **9.4** colour); hold remaining chips; captain among owned assets (no Haaland without WC/FH); do not assume advisory Haaland TC maps to this entry.

## Official entry state

| entry | overall pts | OR | GW16 pts | transfers GW16 | chip | bank | value |
|---|---:|---:|---:|---:|---|---:|---:|
| 8522487 | 931 | ~2.39m | 89 | 0 | none | £0.5m | £100.9m |
| 7337262 | 886 | ~4.05m | 49 | 0 | **3xc** spent GW15 (Isak) | £0.6m | £101.9m |

## Availability overlay (shared)

- Wissa unavailable / suspended GW17 (`model:8492a6c0…`) — advisory FWD hole only; **8522487 does not own Wissa**
- João Pedro doubtful — Coventry start TBD Boxing Day (`model:7f33d912…`) — do not reverse Evanilson
- Mitchell doubtful — Frank hopeful possibility only (`model:d8a368a9…`); FPL chance **50%** — do not auto-promote
- Emegha unavailable (`model:…` hub refresh)
- Alysson / McGinn keep for LEE (H); both on 4 yellows
- Virgil doubtful (`model:e7fd4f6b…`); Gravenberch unavailable; Araujo suspended GW17
- Dunk unavailable (`model:c5d79bbf…`); Saka unavailable (`model:bd3b4a19…`); Wood unavailable (`model:72317fc2…`); Brobbey setback; Xhaka unavailable
- City festive: Kovačić unavailable (`model:52ddd8a9…`) — no Haaland minutes flag
- Tosin / James / Hato outs refreshed; Ampadu / Kelleher and other GW17 suspensions tip-of-record
- Do **not** treat prior Van Hecke/Tonali/DCL/Caicedo/Semenyo available rejects as fresh ledger admits

## Host handoff

- Account writes: false
- Owner approval still required
- Ledger tip: `07188144919c34a628b234bfabc1065f8376afb5a776d84535d2a9d4f1775365`
