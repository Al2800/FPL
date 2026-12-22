# Live entry decision input — 2026-12-22

- observed_at: 2026-12-22T07:01:56Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW17 **2026-12-26T11:00:00Z**
- GW16 **is_current** / unfinished in FPL API (`finished=false` pending bonuses) but pitch results complete including CHE 0-2 AVL; GW17 **is_next**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-22.md` (reconstructed 15 is **not** either owned squad)
- ledger tip: `617a563d…`

## Executive decision

**Haaland arm (8522487):** Public GW16 picks show **Haaland (C)** / Gibbs-White (VC) / Barnes / Tavernier / Groß / Dewsbury-Hall / Gabriel / De Cuyper / Van Hecke / Verbruggen / N.Jackson with Evanilson + Castagne + van Ewijk on the bench. History total **931** / OR ~**2.33m** / GW16 pts **89** / **0 transfers** / bank **£0.5m** / value **£100.9m** / **active_chip=none**. Into GW17: prefer **Haaland (C)** vs NEW (A); **do not auto-fire leftover TC** on Newcastle away; this entry **does not own Wissa** so the advisory Wissa→DCL rename does **not** map 1:1 — only take a hit if an owned hole appears; **start Van Hecke** (BOU H); keep Mitchell-equivalent cover via owned DEF; refuse Semenyo chase; do not dump Evanilson for João Pedro on a 28′ return (`model:e8300bef…`).

**No-Haaland arm (7337262):** Public GW16 picks show **Tavernier (C)** / Isak (VC) / Palmer / Anderson / Rice / Guéhi / De Cuyper / Gabriel / Van Hecke / Verbruggen / Evanilson / N.Jackson with Barnes on the bench. History total **886** / OR ~**3.98m** / GW16 pts **49** / **0 transfers** / bank **£0.6m** / value **£101.9m**. **TC already used on Isak in GW15** — no first-half Triple Captain remains. Into GW17: **start Barnes** (ep_next **9.4** colour); hold remaining chips; captain among owned assets (no Haaland without WC/FH); do not assume advisory Haaland TC maps to this entry.

## Official entry state

| entry | overall pts | OR | GW16 pts | transfers GW16 | chip | bank | value |
|---|---:|---:|---:|---:|---|---:|---:|
| 8522487 | 931 | ~2.33m | 89 | 0 | none | £0.5m | £100.9m |
| 7337262 | 886 | ~3.98m | 49 | 0 | **3xc** spent GW15 (Isak) | £0.6m | £101.9m |

## Availability overlay (shared)

- Wissa unavailable / suspended GW17 (`model:3b854b69…`) — advisory FWD hole only; **8522487 does not own Wissa**
- João Pedro doubtful after 28′ sub return (`model:e8300bef…`) — do not reverse Evanilson
- Emegha unavailable (`model:e3d2fe99…`)
- Mitchell unavailable (`model:7622c99d…`)
- Haaland available / started Hull (`model:7def6f61…` / `model:0d388d46…`)
- Cherki available / started Hull (`model:be831974…` / `model:d81fdfec…`)
- Alysson available / started + brace vs Chelsea (`model:740da5b9…`)
- Diop available / started Brighton (`model:a54779e9…`)
- Verbruggen available / started Ipswich (`model:a421bef5…`)
- Virgil doubtful (`model:d869815c…` / `model:0c5b9808…`); Gravenberch unavailable (`model:acb5fbc7…`); Araujo suspended GW17 (`model:fb5b92e5…`)
- Dunk unavailable (`model:5f99bde7…`); Saka unavailable (`model:e0b6890e…`); Wood unavailable (`model:4598b482…`); Xhaka unavailable (`model:37365ba8…`)
- Colwill / João Gomes / Garner / Ampadu / Kelleher / Robinson / Charles GW17 suspensions (`model:3a632ead…` / `model:6295f600…` / `model:19c9e6b8…` / `model:2e60a9f3…` / `model:92cb5a0d…` / `model:084af9d9…` / `model:a6ad8225…`)
- Do **not** treat prior Van Hecke/Tonali/DCL/Caicedo/Semenyo available rejects as fresh ledger admits

## Host handoff

- Account writes: false
- Owner approval still required
- Ledger tip: `617a563d19b399a0c85d8a8c86e4d7ec889a56683aaad33cbbfadb9f2fefd40c`
