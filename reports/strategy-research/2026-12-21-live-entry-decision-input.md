# Live entry decision input — 2026-12-21

- observed_at: 2026-12-21T07:02:00Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW17 **2026-12-26T11:00:00Z**
- GW16 **is_current** / unfinished (CHE vs AVL tonight 2026-12-21T20:00:00Z); GW17 **is_next**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-21.md` (reconstructed 15 is **not** either owned squad)
- ledger tip: `6c09935b…`

## Executive decision

**Haaland arm (8522487):** Public GW16 picks show **Haaland (C)** / Gibbs-White (VC) / Barnes / Tavernier / Groß / Dewsbury-Hall / Gabriel / De Cuyper / Van Hecke / Verbruggen / N.Jackson with Evanilson + Castagne + van Ewijk on the bench. History total **~930** / OR ~**2.26m** / GW16 pts **88** (partial) / **0 transfers** / bank **£0.5m** / value **£100.9m** / **active_chip=none**. Into GW17: prefer **Haaland (C)** vs NEW (A); **do not auto-fire leftover TC** on Newcastle away; this entry **does not own Wissa** so the advisory Wissa→DCL rename does **not** map 1:1 — only take a hit if an owned hole appears; **start Van Hecke** (BOU H); keep Mitchell-equivalent cover via owned DEF; refuse Semenyo chase; do not dump Evanilson for João Pedro until a declared Chelsea start (`model:1ed9fe11…`).

**No-Haaland arm (7337262):** Public GW16 picks show **Tavernier (C)** / Isak (VC) / Palmer / Anderson / Rice / Guéhi / De Cuyper / Gabriel / Van Hecke / Verbruggen / Evanilson / N.Jackson with Barnes on the bench. History total **883** / OR ~**3.97m** / GW16 pts **46** (partial) / **0 transfers** / bank **£0.6m** / value **£101.9m**. **TC already used on Isak in GW15** — no first-half Triple Captain remains. Into GW17: **start Barnes** (ep_next **9.0** colour; BRE already hauled); hold remaining chips; captain among owned assets (no Haaland without WC/FH); do not assume advisory Haaland TC maps to this entry.

## Official entry state

| entry | overall pts | OR | GW16 pts | transfers GW16 | chip | bank | value |
|---|---:|---:|---:|---:|---|---:|---:|
| 8522487 | ~930 | ~2.26m | 88 (partial) | 0 | none | £0.5m | £100.9m |
| 7337262 | 883 | ~3.97m | 46 (partial) | 0 | **3xc** spent GW15 (Isak) | £0.6m | £101.9m |

## Availability overlay (shared)

- Wissa unavailable / suspended GW17 (`model:7c5ef083…`) — advisory FWD hole only; **8522487 does not own Wissa**
- João Pedro doubtful (`model:1ed9fe11…`) — training optimism; assess after Monday CHE/AVL
- Emegha unavailable (`model:fbe8398f…`)
- Mitchell unavailable (`model:511f9d75…`)
- Haaland available / started Hull (`model:4fbd5a89…`)
- Bogle available / started Fulham (`model:d4174178…`)
- Evanilson available / started Coventry (`model:8bed74df…`)
- Verbruggen available / started Ipswich (`model:30d96782…`)
- Gabriel available / started Man Utd (`model:cb96187f…`)
- Virgil doubtful (`model:5fccd1a7…`); Gravenberch unavailable (`model:aba1c0b0…`); Araujo suspended GW17 (`model:8666b6ba…`)
- Dunk unavailable (`model:8426295d…`); Saka unavailable (`model:fcdf8ee5…`); Wood unavailable (`model:bd8bbd9b…`)
- Ampadu / Kelleher / Robinson GW17 suspensions (`model:296699a6…` / `model:aaeaf62e…` / `model:78019462…`)
- Do **not** treat prior Van Hecke/Tonali/DCL/Caicedo available rejects as fresh ledger admits

## Host handoff

- Account writes: false
- Owner approval still required
- Ledger tip: `6c09935bc2fcd33cc1c6199e60323158627c16dd5da5f46646e505c0191367f7`
