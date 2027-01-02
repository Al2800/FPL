# Model evidence run review — composer-2.5:2027-01-02T07:30:00Z

- status: **complete**
- model: Composer 2.5
- observed_at: 2027-01-02T07:30:00Z
- available_at: 2027-01-02T07:40:00Z
- bound_packet_sha256: 65eba1feb8c6f6f9707789e0cbf6533baf9fdffa57ac872e10b8bc6badcd3651
- discovery_sha256: 7831ee30dd79920a0ecbf7c3748312154c0cf8445e39f66d58cab05bc5a5b76f
- model_run_sha256: 8fd71e738a9ac464b827139071680de11fc8734e4e5612f780c5ea68b7fced13
- prior_ledger_sha256: 98621dc4952c82d57b39647aaa7147bcdcfb133d2e980fe59e645befbf2a60c5
- resulting_ledger_sha256: 23a2fd8d0d8d439f0b61f8076d9021e331aca871e1b4c8996c181bbe06c5fae8

## Signal capture checks

| check | result |
|---|---|
| Catalogue coverage | 21/21 clubs (100.0%) |
| Coverage gaps | none |
| Watchlist size | 294 players |
| Candidate claims | 2 |
| Accepted claims | 2 |
| Acceptance rate | 100.0% |
| Duplicate claims | 0 |
| Rejected claims | 0 |
| Ephemeral documents hashed | 2 |
| Decision trace | 1 items; 1 linked to claims |
| Accepted statuses | available=1, doubtful=1 |
| Review flags | none |

## Accepted ledger signal

| player | status | confidence | expires | derived claim | source |
|---|---|---:|---|---|---|
| player:2026-27:480 | available | 0.93 | 2027-01-06T18:00:00Z | Morgan Gibbs-White was named Nottingham Forest captain and started in support of Liam Delap in the published Newcastle team news. | https://www.nottinghamforest.co.uk/news/2026/december/30/team-news---glasner-makes-three-changes-at-st--james--park/ |
| player:2026-27:336 | doubtful | 0.90 | 2027-01-06T18:00:00Z | Noah Okafor started and scored Leeds' opener in the 3-1 win over Everton, then was substituted in the second half as Farke managed returning attackers. | https://www.leedsunited.com/en/news/full-time-report-as-leeds-united-blow-everton-away-in-stellar-first-half |

## Rejected or unresolved signal

No candidates were rejected.

## Decision rationale trace

| boundary | decision | rationale | supporting claims | conflicting claims | confidence | falsifiers |
|---|---|---|---|---|---:|---|
| okafor-retry | Retry Okafor as minutes_role doubtful after available/started_match failed supersession; skip stale Chelsea Palestra URL outside discovery | Host rejected available recovery without full negative supersession; FT report supports managed minutes rather than a clean available recover. | model:a8d0832e55b47908cb8c3d694622bbe6151de485152b3c2a5f0003a824e4554d |  | 0.88 | Farke confirms Okafor nailed 90' for GW20 |

## Interpretation

- This is a host audit of model-proposed signal, not an approval or
  claim that the model's underlying football judgement is correct.
- Community and unregistered sources remain briefing-only.
- Raw source bodies are not retained; URLs, derived claims, hashes and
  rejection reasons are the available review record.
