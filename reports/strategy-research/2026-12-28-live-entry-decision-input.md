# Live entry decision input — 2026-12-28

- observed_at: 2026-12-28T07:05:14Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW18 **2026-12-29T18:00:00Z**
- GW17 **is_current** (scores in overnight; bootstrap still `finished=false` / `data_checked=false`); GW18 **is_next**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-28.md` (reconstructed 15 is **not** either owned squad)
- ledger tip: `29ed8a03a16641457abbeba8ad38f111c487a22e3bb078c3b5615b4ca3982a58`

## Executive decision

**Haaland arm (8522487):** Public GW17 picks show **Haaland (C)** / Gibbs-White (VC) / Barnes / Tavernier / Groß / Dewsbury-Hall / Gabriel / De Cuyper / Van Hecke / Verbruggen / N.Jackson with Evanilson + Castagne + van Ewijk on the bench. Live snapshot morning of 28 Dec: history total **1003** / OR ~**2.13m** / GW17 event_pts **72** / **0 transfers** / bank **£0.5m** / **active_chip=none**. Into GW18: prefer **Haaland (C)** vs EVE (A); keep a live VC who starts if Haaland is omitted (Gibbs-White or owned Barnes as differential — Barnes ep_next **8.2** is owned); **do not auto-fire leftover TC** on Everton away despite first-half chip expiry after GW19 (prefer planning GW19 TOT H if a TC must burn); this entry **does not own Wissa** so advisory DCL hold is not an automatic hit instruction; refuse Semenyo chase; **do not dump Evanilson for João Pedro** after the Coventry hat-trick ended in a knee withdrawal (`model:7171fec8…`); monitor owned attackers vs advisory Alysson flag — this entry does **not** own Alysson.

**No-Haaland arm (7337262):** Public GW17 picks show **Tavernier (C)** / Isak (VC) / Palmer / Anderson / Rice / De Cuyper / Guéhi / Gabriel / Verbruggen / Evanilson / N.Jackson with Barnes + Truffert (suspended) + Van Hecke on the bench. Live snapshot: history total **935** / OR ~**4.50m** / GW17 event_pts **49** / **0 transfers** / bank **£0.6m** / **TC already used on Isak GW15**. Into GW18: **start Barnes** (bench in GW17; ep_next **8.2** vs NFO H); avoid chasing advisory Haaland/Alysson/DCL names with hits unless an owned hole appears; **Truffert is suspended GW18** — plan DEF cover from owned Van Hecke / Guéhi / Gabriel options; hold FH/BB/WC; no second TC available; do not reverse Evanilson for João Pedro after the knee scare.

## Entry snapshots (FPL API, morning of 2026-12-28)

| entry | overall pts | OR | GW17 pts | GW17 transfers | bank | chips used | GW17 (C)/(VC) |
|---|---:|---:|---:|---:|---:|---|---|
| 8522487 | 1003 | ~2.13m | 72 | 0 | £0.5m | none | Haaland / Gibbs-White |
| 7337262 | 935 | ~4.50m | 49 | 0 | £0.6m | 3xc GW15 (Isak) | Tavernier / Isak |

## Owned vs advisory mismatches (do not conflate)

- Advisory reconstructed XV includes **Calvert-Lewin / Alysson / McGinn / Bogle / Kinsky / Cherki / Mitchell / Diop / B.Fernandes** — neither tracked entry owns that full set.
- **8522487** owns **Barnes + Gabriel + Tavernier + Groß + Dewsbury-Hall + N.Jackson** and does **not** own Wissa/Alysson/Bruno — advisory DCL/Alysson/Bruno moves are not automatic hit instructions; owned Barnes is a live GW18 captain differential if chasing.
- **7337262** already spent **TC**; advisory “no leftover-TC” is moot for that chip; **Truffert suspended GW18** is the live DEF hole to solve from owned resources; **start Barnes** for GW18.

## Falsifiers for live entries before 2026-12-29T18:00:00Z

- Haaland confirmed omitted from Everton squad → move armband on 8522487 before deadline
- Owned hole appears (injury/suspension) that forces a hit independent of the advisory rename
- Alonso clears João Pedro for Ipswich *without* knee setback and an Evanilson owner wants the lock revisited
- Truffert suspension + second DEF flag collapses 7337262’s back line → consider FH only if ≥3 holes
