# Model evidence run review — composer-2.5:2026-12-22T07:01:56Z-retry

- status: **complete**
- model: Composer 2.5
- observed_at: 2026-12-22T07:01:56Z
- available_at: 2026-12-22T08:05:00Z
- bound_packet_sha256: 65eba1feb8c6f6f9707789e0cbf6533baf9fdffa57ac872e10b8bc6badcd3651
- discovery_sha256: 93d161427faf91c13bfec4360d79137042e25aa54c34247a379a5ef197848003
- model_run_sha256: a8d3345b9a36fb152eeaa11c980575aba120a0f8bea7cbfdee7407700a2c7a62
- prior_ledger_sha256: 636e88099306d0afb061cceac6f6406b65b9fda65cc2df28dfc780f4609839c7
- resulting_ledger_sha256: 617a563d19b399a0c85d8a8c86e4d7ec889a56683aaad33cbbfadb9f2fefd40c

## Signal capture checks

| check | result |
|---|---|
| Catalogue coverage | 21/21 clubs (100.0%) |
| Coverage gaps | none |
| Watchlist size | 340 players |
| Candidate claims | 31 |
| Accepted claims | 6 |
| Acceptance rate | 19.4% |
| Duplicate claims | 25 |
| Rejected claims | 0 |
| Ephemeral documents hashed | 10 |
| Decision trace | 2 items; 2 linked to claims |
| Accepted statuses | available=3, doubtful=2, unavailable=1 |
| Review flags | none |

## Accepted ledger signal

| player | status | confidence | expires | derived claim | source |
|---|---|---:|---|---|---|
| player:2026-27:399 | available | 0.92 | 2026-12-26T11:00:00Z | Official City team news lists Rayan Cherki in the starting XI versus Hull City on 19 December. | https://www.mancity.com/news/mens/manchester-city-v-hull-city-team-news-and-tactics-63933283 |
| player:2026-27:411 | available | 0.94 | 2026-12-26T11:00:00Z | Official City team news lists Erling Haaland in the starting XI versus Hull City on 19 December. | https://www.mancity.com/news/mens/manchester-city-v-hull-city-team-news-and-tactics-63933283 |
| player:2026-27:259 | available | 0.93 | 2026-12-26T11:00:00Z | Official Ipswich team news lists Issa Diop in the starting XI versus Brighton on 20 December. | https://www.itfc.co.uk/news/2026/december/20/team-news---brighton---hove-albion--a-/ |
| player:2026-27:371 | unavailable | 0.93 | 2026-12-26T11:00:00Z | Official Liverpool availability page reiterates Ryan Gravenberch remains out with a tricky heel/boot pain issue and is not training with the group. | https://www.liverpoolfc.com/news/liverpools-injury-list-suspensions-and-availability |
| player:2026-27:356 | doubtful | 0.86 | 2026-12-26T11:00:00Z | Iraola said Virgil van Dijk is improving and close, with Hull a possible target, after missing recent matches with a knee issue. | https://www.liverpoolfc.com/news/liverpools-injury-list-suspensions-and-availability |
| player:2026-27:165 | doubtful | 0.86 | 2026-12-26T11:00:00Z | Xabi Alonso named Joao Pedro among the substitutes versus Aston Villa and said he is ready but match fitness is still to prove little by little after a long thigh absence. | https://www.chelseafc.com/en/news/article/xabi-alonso-on-joao-pedros-return-and-why-cole-palmer-doesnt-start?ssoc=1 |

## Rejected or unresolved signal

No candidates were rejected.

## Decision rationale trace

| boundary | decision | rationale | supporting claims | conflicting claims | confidence | falsifiers |
|---|---|---|---|---|---:|---|
| lane-a-claim-selection | Retry: keep JP as doubtful (bench return / match fitness unproven) instead of available; admit Diop started_match; retain suspension + injury outs; skip Van Hecke/Tonali/DCL/Caicedo/Semenyo available | First pass rejected JP available with recovery must supersede every unresolved absence or doubt. Prefer doubtful for minutes uncertainty after long absence. | model:6295f600f86f95178909037740d05ba7a636ba3faff8833fcb4d9180b383d344, model:3a632ead24e731ee0e6357d8bd5d8ab905809fbeb755e0fa5e05dee2869af476, model:19c9e6b8c5e2098166aaee7cf50c91c05d6f91128124e03ec78cc55ee1fd8d04, model:92cb5a0d3674c2a532e1b92f2b7df2a34bf0c36a8d089b5e2f4aeab80854d4c9, model:084af9d910e0b9f8d5d4f327bfbe7b20540ddad24956ba2a2dc665eb20789f57, model:a6ad8225ab904d6d2519822e293b327a541d6b54e2850970c6dc2be1a74aa89e, model:2e60a9f3faad83545dd84c8c7bb9991f0197711268a37b1da74d6d499316e0dc, model:fb5b92e56c2b49db084c485f2f368a73106d138ed7cbc0efb453f6f4694eac8e, model:3b854b69fb6757c4893ca3f6d54671d6b0a2e23eae02e6deb44e796671f8df27, model:740da5b95153e493ac2fc8ce36585e198d8223791316c6f8dcf001ea7c532c49 |  | 0.88 | Alonso starts JP and clears full minutes; host still rejects Diop started_match |
| wissa-replacement-hold | Keep Wissa unavailable for GW17; hold Calvert-Lewin without DCL available re-emit | PL suspension list still lists Wissa for GW17. | model:3b854b69fb6757c4893ca3f6d54671d6b0a2e23eae02e6deb44e796671f8df27 |  | 0.88 | Wissa ban overturned |

## Interpretation

- This is a host audit of model-proposed signal, not an approval or
  claim that the model's underlying football judgement is correct.
- Community and unregistered sources remain briefing-only.
- Raw source bodies are not retained; URLs, derived claims, hashes and
  rejection reasons are the available review record.
