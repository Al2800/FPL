# Live entry decision input — 2026-12-23

- observed_at: 2026-12-23T07:02:08Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW17 **2026-12-26T11:00:00Z**
- GW16 **finished=true** / data_checked; GW17 **is_next**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-23.md` (reconstructed 15 is **not** either owned squad)
- ledger tip: `9516a44e…`

## Executive decision

**Haaland arm (8522487):** Public GW16 picks show **Haaland (C)** / Gibbs-White (VC) / Barnes / Tavernier / Groß / Dewsbury-Hall / Gabriel / De Cuyper / Van Hecke / Verbruggen / N.Jackson with Evanilson + Castagne + van Ewijk on the bench. History total **931** / OR ~**2.39m** / GW16 pts **89** / **0 transfers** / bank **£0.5m** / value **£100.9m** / **active_chip=none**. Into GW17: prefer **Haaland (C)** vs NEW (A); **do not auto-fire leftover TC** on Newcastle away despite first-half chip expiry after GW19; this entry **does not own Wissa** so the advisory Wissa→DCL rename does **not** map 1:1 — only take a hit if an owned hole appears; **start Van Hecke** (BOU H); keep Mitchell-equivalent cover via owned DEF; refuse Semenyo chase; do not dump Evanilson for João Pedro on a bench-only return (`model:af7c257b…`).

**No-Haaland arm (7337262):** Public GW16 picks show **Tavernier (C)** / Isak (VC) / Palmer / Anderson / Rice / Guéhi / De Cuyper / Gabriel / Van Hecke / Verbruggen / Evanilson / N.Jackson with Barnes on the bench. History total **886** / OR ~**4.05m** / GW16 pts **49** / **0 transfers** / bank **£0.6m** / value **£101.9m**. **TC already used on Isak in GW15** — no first-half Triple Captain remains. Into GW17: **start Barnes** (ep_next **9.4** colour); hold remaining chips; captain among owned assets (no Haaland without WC/FH); do not assume advisory Haaland TC maps to this entry.

## Official entry state

| entry | overall pts | OR | GW16 pts | transfers GW16 | chip | bank | value |
|---|---:|---:|---:|---:|---|---:|---:|
| 8522487 | 931 | ~2.39m | 89 | 0 | none | £0.5m | £100.9m |
| 7337262 | 886 | ~4.05m | 49 | 0 | **3xc** spent GW15 (Isak) | £0.6m | £101.9m |

## Availability overlay (shared)

- Wissa unavailable / suspended GW17 (`model:8492a6c0…`) — advisory FWD hole only; **8522487 does not own Wissa**
- João Pedro doubtful after bench return (`model:af7c257b…` / `model:495467b0…`) — do not reverse Evanilson
- Emegha unavailable (`model:0dfeb214…` / `model:0aee2c47…`)
- Mitchell unavailable (`model:20de143c…`)
- Alysson available / started + brace vs Chelsea (`model:74243d66…`)
- McGinn available / started Chelsea (`model:ad786a77…`)
- Diop available / started Brighton (`model:0b85b317…`)
- Verbruggen available / started Ipswich (`model:aac670c8…`)
- Virgil doubtful (`model:212c9035…`); Gravenberch unavailable (`model:a8eb3a1f…`); Araujo suspended GW17 (`model:31d9d796…` / `model:b47d8f18…`)
- Dunk unavailable (`model:49c6d6a6…`); Saka unavailable (`model:234f56b1…`); Wood unavailable (`model:7ef5f4df…`); Xhaka unavailable (`model:a9248589…`); Brobbey setback (`model:784056ef…`)
- Tosin unavailable ~10–15 days (`model:06b2a3ee…`); James/Hato Christmas-period outs (`model:e592a470…` / `model:ec958f84…`)
- Colwill / João Gomes / Garner / Ampadu / Kelleher / Robinson / Charles GW17 suspensions refreshed (`model:dd6f22f9…` / `model:3e8e98e0…` / `model:447fb896…` / `model:cabe1bd2…` / `model:64cdfcc3…` / `model:8a69c561…` / `model:d7d9ce7c…`)
- Do **not** treat prior Van Hecke/Tonali/DCL/Caicedo/Semenyo available rejects as fresh ledger admits

## Host handoff

- Account writes: false
- Owner approval still required
- Ledger tip: `9516a44e514f3fff4d53b68167c44a76e8468a3c365badb4fbb0cc4f98627ea9`
