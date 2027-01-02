# Model evidence run review — composer-2.5:2027-01-01T07:30:00Z

- status: **complete**
- model: Composer 2.5
- observed_at: 2027-01-01T07:30:00Z
- available_at: 2027-01-01T07:40:00Z
- bound_packet_sha256: 65eba1feb8c6f6f9707789e0cbf6533baf9fdffa57ac872e10b8bc6badcd3651
- discovery_sha256: 637e6dde3dd2c7162b2f4c5d90455741f268a9c976c4c3f638adba38678ac745
- model_run_sha256: 06baff543f45bc50c456b7e2bc1ade06f8b6ac2da2d286a3fe0cd69282186eba
- prior_ledger_sha256: 1dcb5dbbc9c8bcbf8422f49027eb60aa9abc1ecc695a4fa444ca3c5ad58d951c
- resulting_ledger_sha256: 15fcc5e10b014c3cc0f8e783bfb57d40fb59a6acf6afbe08a08d4b95aa0cdf05

## Signal capture checks

| check | result |
|---|---|
| Catalogue coverage | 21/21 clubs (100.0%) |
| Coverage gaps | none |
| Watchlist size | 94 players |
| Candidate claims | 26 |
| Accepted claims | 7 |
| Acceptance rate | 26.9% |
| Duplicate claims | 19 |
| Rejected claims | 0 |
| Ephemeral documents hashed | 13 |
| Decision trace | 4 items; 4 linked to claims |
| Accepted statuses | available=3, doubtful=3, unavailable=1 |
| Review flags | none |

## Accepted ledger signal

| player | status | confidence | expires | derived claim | source |
|---|---|---:|---|---|---|
| player:2026-27:54 | doubtful | 0.88 | 2027-01-04T18:30:00Z | Villa pre-match notes said João Gomes served the final game of his two-match suspension against Liverpool, ending the ban window without confirming an immediate restart. | https://www.avfc.co.uk/news/2026/december/29/prematch-team-news-for-liverpool-encounter/ |
| player:2026-27:579 | available | 0.93 | 2027-01-04T18:30:00Z | Ronald Araujo was restored to the Liverpool starting XI at Aston Villa after serving a one-match suspension at Hull. | https://www.liverpoolfc.com/news/team-news-confirmed-liverpool-line-up-v-aston-villa |
| player:2026-27:336 | doubtful | 0.82 | 2027-01-04T18:30:00Z | Farke said there are late decisions on Noah Okafor’s first start after injury and other returning players ahead of Everton. | https://www.leedsunited.com/en/news/late-calls-to-be-made-admits-daniel-farke-ahead-of-everton-clash |
| player:2026-27:335 | doubtful | 0.86 | 2027-01-04T18:30:00Z | Daniel Farke said Anton Stach must be managed over the next two weeks after his rib issue, with medical staff preferring he did not train the day after his Hull cameo. | https://www.leedsunited.com/en/news/late-calls-to-be-made-admits-daniel-farke-ahead-of-everton-clash |
| player:2026-27:366 | available | 0.93 | 2027-01-04T18:30:00Z | Florian Wirtz was recalled to the Liverpool starting XI at Aston Villa as confirmed in official team news. | https://www.liverpoolfc.com/news/team-news-confirmed-liverpool-line-up-v-aston-villa |
| player:2026-27:337 | unavailable | 0.95 | 2027-01-04T18:30:00Z | Daniel Farke said he hopes to have everybody available for Everton aside from long-term absentee Brenden Aaronson. | https://www.leedsunited.com/en/news/leeds-united-vs-everton-team-news-key-stats-and-everything-you-need-to-know |
| player:2026-27:346 | available | 0.92 | 2027-01-04T18:30:00Z | Leeds’ Everton preview recounts Dominic Calvert-Lewin’s early penalty in the 5-0 win at Hull City, confirming he started that Yorkshire derby. | https://www.leedsunited.com/en/news/leeds-united-vs-everton-team-news-key-stats-and-everything-you-need-to-know |

## Rejected or unresolved signal

No candidates were rejected.

## Decision rationale trace

| boundary | decision | rationale | supporting claims | conflicting claims | confidence | falsifiers |
|---|---|---|---|---|---:|---|
| chip-path | Prefer TC Haaland GW19 (TOT H) if first-half TC remains; hold BB/FH/WC without ≥3 locked holes | GW19 is the first-half chip-expiry deadline (2027-01-01T18:30:00Z). Official City preview schedules Maresca’s injury press on 1 Jan without naming a Haaland omission. Reconstructed XV bench (Mitchell/Cherki/Diop) is not a ≥3-starter BB case; Lane B BB-over-TC applies only when the bench is playing. | model:7faad2c755211dfda0659d41b52d7a51991a05083971071975de67312e01f5e3, model:4591c3b2fe9a1c26bb767547f24064dc1e82bf2bc3eccb7072db98167994c22f |  | 0.86 | City omit Haaland from Spurs matchday squad; ≥3 locked holes appear before 18:30Z; Entry-specific playing bench makes BB > TC |
| jp-evanilson | Keep Evanilson; do not reverse João Pedro lock | Alonso again framed Ipswich as managed late minutes rather than a cleared start, while Evanilson started at Palace. | model:c201aef82466f98c9c698e88acafc831ccabd9062f54d30dd357e4ff96a6af9e, model:7faad2c755211dfda0659d41b52d7a51991a05083971071975de67312e01f5e3 |  | 0.90 | JP starts 60′+ vs Newcastle without knee setback; Evanilson injured/omitted vs Villa |
| alysson-mid | Hold Alysson XI after bench-only Liverpool return; keep McGinn | Official Villa team news returned Alysson only to the bench versus Liverpool; McGinn started. FPL a/100% and ep_next 6.0 support the hold without upgrading to available. | model:beb5e410545742d5d4dfdf13797d85ef941afe5498092f3ad3829291bb6a6d3a, model:c6cbb44920359651ef2531759d01dd1d1d98cfd2c65af0c3f3f6ab82242b4ce5, model:02340e01b96338c90715d94e0ce84a366262e6c89829041491573d6af982bc48 |  | 0.86 | Alysson ruled out again; Prolonged blanks with McGinn yellow crisis |
| dcl-fwd | Hold Calvert-Lewin; do not reverse to Wissa | Official Leeds preview reconfirms Calvert-Lewin’s Hull start/penalty; Wissa remains ep_next 0.3 on bootstrap. | model:e3453964b5249d49ae9678c565077822285dfe0de25cafa008609ef5b48a64f6 |  | 0.88 | DCL injured/omitted vs Everton; Wissa nails 60′+ haul |

## Interpretation

- This is a host audit of model-proposed signal, not an approval or
  claim that the model's underlying football judgement is correct.
- Community and unregistered sources remain briefing-only.
- Raw source bodies are not retained; URLs, derived claims, hashes and
  rejection reasons are the available review record.
