# Live entry decision input — 2026-12-27

- observed_at: 2026-12-27T07:00:48Z
- model: Composer 2.5
- season: 2026-27
- next deadline: GW18 **2026-12-29T18:00:00Z**
- GW17 **is_current** (in progress; COV–CHE / MUN–NFO / CRY–ARS still to play); GW18 **is_next**
- scope: public entries 8522487 and 7337262
- governing method: `docs/plan.md`; official FPL entry data is authoritative for completed squads, picks, transfers and scoring; dated club sources are authoritative for availability evidence
- account writes: false
- decision state: live_faithful_degraded
- companion advisory: `reports/strategy-research/2026-12-27.md` (reconstructed 15 is **not** either owned squad)
- ledger tip: `5c99697138102544c24211e71e688b13875a294f8eaa30e6a2ff5c130a1e504f`

## Executive decision

**Haaland arm (8522487):** Public GW17 picks show **Haaland (C)** / Gibbs-White (VC) / Barnes / Tavernier / Groß / Dewsbury-Hall / Gabriel / De Cuyper / Van Hecke / Verbruggen / N.Jackson with Evanilson + Castagne + van Ewijk on the bench. Live snapshot morning of 27 Dec: history total **999** / OR ~**1.86m** / GW17 event_pts **68** (in progress) / **0 transfers** / bank **£0.5m** / **active_chip=none**. Into GW18: prefer **Haaland (C)** vs EVE (A); keep a live VC who starts if Haaland is omitted (Gibbs-White or owned attacker); **do not auto-fire leftover TC** on Everton away despite first-half chip expiry after GW19; this entry **does not own Wissa** so advisory DCL hold is not an automatic hit instruction; refuse Semenyo chase; do not dump Evanilson solely for João Pedro transfers-in buzz while JP start remains TBD (`model:92e20ecb…`); monitor owned attackers vs advisory Alysson flag — this entry does **not** own Alysson.

**No-Haaland arm (7337262):** Public GW17 picks show **Tavernier (C)** / Isak (VC) / Palmer / Anderson / Rice / De Cuyper / Guéhi / Gabriel / Verbruggen / Evanilson / N.Jackson with Barnes + Truffert (suspended) + Van Hecke on the bench. Live snapshot: history total **925** / OR ~**4.38m** / GW17 event_pts **39** (in progress) / **0 transfers** / bank **£0.6m** / **TC already used on Isak GW15**. Into GW18: avoid chasing advisory Haaland/Alysson/DCL names with hits unless an owned hole appears; **Truffert is suspended GW18** per PL list — plan DEF cover from owned options; hold FH/BB/WC; no second TC available.

## Entry snapshots (FPL API, morning of 2026-12-27)

| entry | overall pts | OR | GW17 pts (live) | GW17 transfers | bank | chips used | GW17 (C)/(VC) |
|---|---:|---:|---:|---:|---:|---|---|
| 8522487 | 999 | ~1.86m | 68 | 0 | £0.5m | none | Haaland / Gibbs-White |
| 7337262 | 925 | ~4.38m | 39 | 0 | £0.6m | 3xc GW15 (Isak) | Tavernier / Isak |

## Owned vs advisory mismatches (do not conflate)

- Advisory reconstructed XV includes **Calvert-Lewin / Alysson / McGinn / Bogle / Kinsky / Cherki / Mitchell / Diop** — neither tracked entry owns that full set.
- **8522487** owns **Barnes + Gabriel + Tavernier + Groß + Dewsbury-Hall + N.Jackson** and does **not** own Wissa/Alysson — advisory DCL/Alysson moves are not automatic hit instructions.
- **7337262** already spent **TC**; advisory “no leftover-TC” is moot for that chip; **Truffert suspended GW18** is the live DEF hole to solve from owned resources.

## Falsifiers for live entries before 2026-12-29T18:00:00Z

- Haaland confirmed omitted from Everton squad → move armband on 8522487 before deadline
- Owned hole appears (injury/suspension) that forces a hit independent of the advisory rename
- Alonso starts João Pedro 60′+ and an Evanilson owner wants the lock revisited
- Truffert suspension + second DEF flag collapses 7337262’s back line → consider FH only if ≥3 holes
