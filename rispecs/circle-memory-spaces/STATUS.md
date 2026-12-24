# Status · 2026-12-23

| Surface | Evidence |
| --- | --- |
| Current Factory wiring | Person and episode circle bindings and ceremony reach come from Miadi `40622d4f` and Wheel `884327d`. The provider uses a deployment workspace. The first pass inspected Honcho `17ddeae5` and observed OpenAPI 3.2.2. [Reverse-engineering](./01-reverse-engineer.md) |
| Specification review | Model `ProviderPlacementReview` v0.1.0 ran all eight documented cases with `smcx decide` 0.1.9. All eight replays matched the recorded outcomes and rule numbers. The runner made zero engine calls. The Stateloom system check and recall sequence replay passed. The model expects a steward ruling in each case. [Review and cases](./03-provider-placement-review.spec.md#model-replay-cases) |
| Pilot and decision | The current evidence routes to `hold`. Both placement candidates await synthetic deployment evidence. A shared provider workspace awaits an applicable custody decision. Placement and production admission are held by the stewards. [Honcho #4](https://github.com/miadisabelle/mia-honcho/issues/4) |
| Implementation | Proposed on the deployment branch with a companion PR. The published additions are specifications and drawings. [Miadi PR #1402](https://github.com/jgwill/Miadi/pull/1402) |

Model checksum for the replay above

`37e70b3af7a28afebd9f40abe94f1ae9ef291fad32722666aa5c636dccb8f2a5`
