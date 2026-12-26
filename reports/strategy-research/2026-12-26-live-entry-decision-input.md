# Live entry decision input — 2026-12-26

- observed_at: 2026-12-26T07:04:43Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW17 **2026-12-26T11:00:00Z** (~4h)
- GW16 **finished=true** / data_checked; GW17 **is_next**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-26.md` (reconstructed 15 is **not** either owned squad)
- ledger tip: `2e9098c378b3b8268422db1dc2a86bb02c58f3c661fcd672ea30a853db7e986a`

## Executive decision

**Haaland arm (8522487):** Public GW16 picks show **Haaland (C)** / Gibbs-White (VC) / Barnes / Tavernier / Groß / Dewsbury-Hall / Gabriel / De Cuyper / Van Hecke / Verbruggen / N.Jackson with Evanilson + Castagne + van Ewijk on the bench. History total **931** / OR ~**2.39m** / GW16 pts **89** / **0 transfers** / bank **£0.5m** / value **£100.9m** / **active_chip=none**. Into GW17: prefer **Haaland (C)** vs NEW (A) despite Maresca festive rest colour (`model:e515f89b…`); pick a VC who starts if Haaland is omitted (Gibbs-White or an owned attacker — not Cherki); **do not auto-fire leftover TC** on Newcastle away despite first-half chip expiry after GW19; this entry **does not own Wissa** so the advisory Wissa→DCL rename does **not** map 1:1 — only take a hit if an owned hole appears; **start Van Hecke** (BOU H); keep Mitchell-equivalent cover via owned DEF; refuse Semenyo chase; do not dump Evanilson solely for João Pedro transfers-in buzz while JP start remains TBD (`model:6e817d4a…`).

**No-Haaland arm (7337262):** Public GW16 picks show **Tavernier (C)** / Isak (VC) / Palmer / Anderson / Rice / De Cuyper / Guéhi / Gabriel / Verbruggen / Evanilson / N.Jackson with Barnes + Truffert + Van Hecke on the bench. History total **886** / OR ~**4.05m** / GW16 pts **49** / **0 transfers** / bank **£0.6m** / value **£101.9m** / **TC already used on Isak GW15**. Into GW17: **start Barnes** from the bench (NEW H colour / ep_next **9.4**); do **not** chase advisory Haaland/Alysson/DCL names with hits unless an owned hole appears; hold FH/BB/WC; no second TC available.

## Entry snapshots (FPL API, morning of 2026-12-26)

| entry | overall pts | OR | GW16 pts | GW16 transfers | bank | value | chips used | GW16 (C)/(VC) |
|---|---:|---:|---:|---:|---:|---:|---|---|
| 8522487 | 931 | ~2.39m | 89 | 0 | £0.5m | £100.9m | none | Haaland / Gibbs-White |
| 7337262 | 886 | ~4.05m | 49 | 0 | £0.6m | £101.9m | 3xc GW15 (Isak) | Tavernier / Isak |

## Owned vs advisory mismatches (do not conflate)

- Advisory reconstructed XV includes **Calvert-Lewin / Alysson / McGinn / Bogle / Kinsky / Cherki / Mitchell / Diop** — neither tracked entry owns that full set.
- **8522487** owns **Barnes + Gabriel + Tavernier + Groß + Dewsbury-Hall + N.Jackson** and does **not** own Wissa — advisory Wissa→DCL is not an automatic hit instruction for this entry.
- **7337262** already spent **TC**; advisory “no leftover-TC” is moot for that chip; priority is **start Barnes** and avoid panic hits into WC17 drafts.

## Falsifiers for live entries before 2026-12-26T11:00:00Z

- Haaland confirmed omitted from Newcastle squad → move armband on 8522487 before deadline
- Frank confirms Mitchell start and an owned DEF is flagged → reconsider XI only for owned players
- Alonso starts João Pedro 60′+ and owner of Evanilson wants the lock revisited
- Owned hole appears (injury/suspension) that forces a hit independent of the advisory rename
