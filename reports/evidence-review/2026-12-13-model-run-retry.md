# Model evidence run review — composer-2.5:2026-12-13T07:35:00Z

- status: **complete**
- model: Composer 2.5
- observed_at: 2026-12-13T07:35:00Z
- available_at: 2026-12-13T07:40:00Z
- bound_packet_sha256: 65eba1feb8c6f6f9707789e0cbf6533baf9fdffa57ac872e10b8bc6badcd3651
- discovery_sha256: 0d63df0f8d057dcf1467defeffcc83d7a1cdc5443d2251a38bbd8fb9a7db2b03
- model_run_sha256: 77ddd8ad578423b2013e0708fd8dce5b8dfda7821eac2bfb106e3f7d9575118e
- prior_ledger_sha256: f622eb98c2add81991074b982ce1e85183424e105648bdb130f166c4aa117f88
- resulting_ledger_sha256: 883d6a5c145983859f42760722a6790af13ca978a9f052122e177f9d789eda6b

## Signal capture checks

| check | result |
|---|---|
| Catalogue coverage | 21/21 clubs (100.0%) |
| Coverage gaps | none |
| Watchlist size | 270 players |
| Candidate claims | 3 |
| Accepted claims | 3 |
| Acceptance rate | 100.0% |
| Duplicate claims | 0 |
| Rejected claims | 0 |
| Ephemeral documents hashed | 3 |
| Decision trace | 1 items; 1 linked to claims |
| Accepted statuses | available=1, unavailable=2 |
| Review flags | none |

## Accepted ledger signal

| player | status | confidence | expires | derived claim | source |
|---|---|---:|---|---|---|
| player:2026-27:204 | unavailable | 0.90 | 2026-12-20T11:00:00Z | Thomas Frank said Tyrick Mitchell still has a minor knee issue and would miss the Jagiellonia match. | https://www.cpfc.co.uk/news/first-team/team-news-thomas-frank-ahead-of-jagiellonia/ |
| player:2026-27:514 | available | 0.84 | 2026-12-20T11:00:00Z | Roberto De Zerbi confirmed Mathys Tel is working with the group and available for selection for Hull City. | https://www.tottenhamhotspur.com/news/1270778/team-news-tel-back-in-the-frame-latest-on-odobert-and-xavi |
| player:2026-27:204 | unavailable | 0.88 | 2026-12-20T11:00:00Z | Crystal Palace team news states Tyrick Mitchell did not travel to Poland for the Europa League tie due to injury. | https://www.cpfc.co.uk/news/first-team/team-news-frank-makes-changes-as-palace-return-to-european-action-jagiellonia/ |

## Rejected or unresolved signal

No candidates were rejected.

## Decision rationale trace

| boundary | decision | rationale | supporting claims | conflicting claims | confidence | falsifiers |
|---|---|---|---|---|---:|---|
| lane-a-retry-mitchell-tel | Retry CPFC Mitchell and Spurs Tel with Dec 10 afternoon published_at inside 72h gate | Primary discovery dropped midnight Dec 10 timestamps; Mitchell PL hub 403'd; Tel watchlist-only. | model:b6e0130540a2687ce3cbd23bd15b93b2fac6bbc86ceb1ca98912a920ddefe6d9, model:cf2eee46db25a9a56c7876d320c749744bd8dd8f6112bc2bf8e1c478c2812fe0 |  | 0.80 | CPFC pages cookie-wall; Tel supersession failure |

## Interpretation

- This is a host audit of model-proposed signal, not an approval or
  claim that the model's underlying football judgement is correct.
- Community and unregistered sources remain briefing-only.
- Raw source bodies are not retained; URLs, derived claims, hashes and
  rejection reasons are the available review record.
