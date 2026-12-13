# Model evidence run review — composer-2.5:2026-12-12T07:25:00Z

- status: **degraded**
- model: Composer 2.5
- observed_at: 2026-12-12T07:25:00Z
- available_at: 2026-12-12T07:25:00Z
- bound_packet_sha256: 65eba1feb8c6f6f9707789e0cbf6533baf9fdffa57ac872e10b8bc6badcd3651
- discovery_sha256: e4522d7acf965534d13ce5ba110d1d8c4a25eb15bfc91fd0cc67991576103a75
- model_run_sha256: cfdbd6c1f3634bf85c647dd23c73f2e4dbbc6958ff17f8f41627d7428b3962e9
- prior_ledger_sha256: 7a2f1261476b7c0ec4ad040f5b35d43a1bf50f7ad09790c8eb4bbe1a7182a107
- resulting_ledger_sha256: 8481cb7b5d937ae882c9a91dd73d6a9dfc1076e1dfc60b503d4ae8091231b636

## Signal capture checks

| check | result |
|---|---|
| Catalogue coverage | 21/21 clubs (100.0%) |
| Coverage gaps | none |
| Watchlist size | 45 players |
| Candidate claims | 6 |
| Accepted claims | 4 |
| Acceptance rate | 66.7% |
| Duplicate claims | 0 |
| Rejected claims | 2 |
| Ephemeral documents hashed | 3 |
| Decision trace | 1 items; 1 linked to claims |
| Accepted statuses | available=1, doubtful=1, unavailable=2 |
| Review flags | model_candidates_rejected |

## Accepted ledger signal

| player | status | confidence | expires | derived claim | source |
|---|---|---:|---|---|---|
| player:2026-27:204 | unavailable | 0.95 | 2026-12-13T18:00:00Z | Confirmed Palace XI v Jagiellonia: Tyrick Mitchell has not travelled to Poland due to injury and is not in the matchday squad. | https://www.cpfc.co.uk/news/first-team/team-news-frank-makes-changes-as-palace-return-to-european-action-jagiellonia/ |
| player:2026-27:165 | unavailable | 0.95 | 2026-12-19T18:00:00Z | Xabi Alonso: João Pedro will train more next week and will not be ready for Chelsea’s trip to Manchester City. | https://www.chelseafc.com/en/news/article/xabi-alonso-confirms-chelsea-team-news-for-manchester-city?ssoc=1 |
| player:2026-27:200 | available | 0.94 | 2026-12-17T18:00:00Z | Alonso: Maxence Lacroix is looking fit and is in the squad for Manchester City after hamstring absence. | https://www.chelseafc.com/en/news/article/xabi-alonso-confirms-chelsea-team-news-for-manchester-city?ssoc=1 |
| player:2026-27:19 | doubtful | 0.86 | 2026-12-14T18:00:00Z | Arteta says Zubimendi has returned to training and thinks he will be available, but there is one more session to assess who is in best condition to be involved vs Bournemouth. | https://www.arsenal.com/news/arteta-gives-injury-update-on-saka-and-zubimendi-abGAj3b0CMad |

## Rejected or unresolved signal

| candidate | player | claim | reasons |
|---|---|---|---|
| candidate:7ca6e3c953db80d56dddeafea2c4704e | player:2026-27:200 | Premier League Matchweek 15 predicted line-ups: Maxence Lacroix will return to the Chelsea matchday squad versus Manchester City. | ephemeral source fetch failed for https://www.premierleague.com/en/news/4790314: HTTP Error 403: Forbidden |
| candidate:b167b95492250ad86ece9da440c2b520 | player:2026-27:165 | Premier League Matchweek 15 predicted line-ups note: Chelsea’s João Pedro remains out for the trip to Manchester City. | ephemeral source fetch failed for https://www.premierleague.com/en/news/4790314: HTTP Error 403: Forbidden |

## Decision rationale trace

| boundary | decision | rationale | supporting claims | conflicting claims | confidence | falsifiers |
|---|---|---|---|---|---:|---|
| lane-a-retry-fetch-failures | Retry Mitchell/João Pedro/Lacroix/Zubimendi via fetchable URLs; leave PL-hub 403 claims briefing-only | Host UA 403 on premierleague injury hub and 500 on Chelsea without ssoc blocked Wissa/E.Le Fée refreshes and Chelsea claims. Retry uses CPFC, PL predicted line-ups, and Chelsea ?ssoc=1. Zubimendi emitted as doubtful to avoid available-supersession rejection. | model:57ff165b74ad750f365c07c405e3b58d4cd395aba6c579aa935bc8892bbc7f93, candidate:b167b95492250ad86ece9da440c2b520, candidate:7ca6e3c953db80d56dddeafea2c4704e |  | 0.80 | Chelsea ssoc still 500; PL predicted line-ups 403 |

## Interpretation

- This is a host audit of model-proposed signal, not an approval or
  claim that the model's underlying football judgement is correct.
- Community and unregistered sources remain briefing-only.
- Raw source bodies are not retained; URLs, derived claims, hashes and
  rejection reasons are the available review record.
