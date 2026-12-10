# Model evidence run review — composer-2.5:2026-12-10T07:15:00Z

- status: **complete**
- model: Composer 2.5
- observed_at: 2026-12-10T07:15:00Z
- available_at: 2026-12-10T07:15:00Z
- bound_packet_sha256: 65eba1feb8c6f6f9707789e0cbf6533baf9fdffa57ac872e10b8bc6badcd3651
- discovery_sha256: b4889bb306fe586f2f6e44c1a5e92e5b7f0c50b9635b74e07e01bbc9864b221e
- model_run_sha256: 4d43b6961b793f42fc5ba62c9b6173e842df766193309f3445612121eec449c2
- prior_ledger_sha256: a95e304d47185162421648dbe1e532eccabd2674c3563611dc38c1ac3bf0163b
- resulting_ledger_sha256: 30443c05124bac8df270b08c1769372035b28490fdd717f078a740be5e734a97

## Signal capture checks

| check | result |
|---|---|
| Catalogue coverage | 21/21 clubs (100.0%) |
| Coverage gaps | none |
| Watchlist size | 302 players |
| Candidate claims | 1 |
| Accepted claims | 1 |
| Acceptance rate | 100.0% |
| Duplicate claims | 0 |
| Rejected claims | 0 |
| Ephemeral documents hashed | 1 |
| Decision trace | 1 items; 1 linked to claims |
| Accepted statuses | unavailable=1 |
| Review flags | none |

## Accepted ledger signal

| player | status | confidence | expires | derived claim | source |
|---|---|---:|---|---|---|
| player:2026-27:371 | unavailable | 0.94 | 2026-12-16T18:00:00Z | Liverpool injury update: Ryan Gravenberch will continue to be absent with an ongoing heel issue and was not due to train ahead of Porto. | https://www.liverpoolfc.com/news/injury-update-cody-gakpo-ryan-gravenberch-fc-porto |

## Rejected or unresolved signal

No candidates were rejected.

## Decision rationale trace

| boundary | decision | rationale | supporting claims | conflicting claims | confidence | falsifiers |
|---|---|---|---|---|---:|---|
| lane_a_fetch_retry | retry_gravenberch_unavailable_via_injury_update_url | Primary Porto team-news URL timed out during host ephemeral fetch; re-emit Gravenberch unavailable from the same-day injury-update lead already in the discovery artifact. | model:0e59ae5ddea0fbf148dc63eb70fd9ec90af5dde8b62f2d907a163c8f44bcc9d5 |  | 0.90 | Official note clears Gravenberch before Leeds |

## Interpretation

- This is a host audit of model-proposed signal, not an approval or
  claim that the model's underlying football judgement is correct.
- Community and unregistered sources remain briefing-only.
- Raw source bodies are not retained; URLs, derived claims, hashes and
  rejection reasons are the available review record.
