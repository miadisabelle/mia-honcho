# 03 · Provider placement review

[System](./circle-memory-spaces.sysdf.json) · [Decision drawing](./provider-placement.dmdf.json) · [Shared specification](./circle-memory-spaces.spec.md). This review uses [RISE 2.5.1's Weaverbird guidance](https://github.com/jgwill/llms-txt/blob/77f691edc56756f180f223948039ac9a787e53f4/llms-rise-framework.txt#weaverbird).

## Desired outcome

Stewards can see which storage candidates have enough evidence to review, the rule that brought each candidate forward, and who holds the placement decision. Personal and episode memory earn their own trusted continuity through the same observable tests.

## Current reality

The ancestry and read-only observations are in [Reverse-engineering](./01-reverse-engineer.md). The workspace-per-space design is the reference proposal. Authenticated service reach, both candidates' pilot results and any permission to use a shared provider workspace are still unverified or undecided for this proposal.

## Evidence the decision reads

| Input | Evidence required for a passing or permitted value |
| --- | --- |
| `service_boundary` | An evidence record for the exact build, deployment policy and route inventory. A scoped service identity works on each intended route. Unauthenticated requests, the wrong identity and an out-of-space request receive no protected data on REST, MCP, or any legacy and maintenance path within the deployment boundary. The deployment steward signs the assessment. |
| `workspace_pilot` | The workspace-per-space candidate passes every case below, with records and derivation placed in the correct workspace and normal provider credentials confined to the intended workspace. Administrative and restore access are verified under their own stewardship rules. |
| `named_scope_pilot` | The named-scope candidate passes the same cases, with derivation confined to the correct named scope and unscoped operations unreachable under normal app or agent authority. The record shows exactly which checks are provided by Honcho and which are enforced by the Wheel on the version being evaluated. |
| `shared_workspace_policy` | `allowed` requires an explicit, recorded custody decision from the stewards for the affected kinds of space. State which service identities can administer a provider workspace containing several spaces. Record `undecided` when approval is absent. |

The three evidence inputs use `passed`, `failed` or `unverified`. Missing, stale or partial evidence is `unverified`. Each receipt names the candidate, version, policy and data fixture revision, test date, result and its steward. The review uses evidence from an isolated synthetic realm.

## Shared pilot cases

Use invented personal and episode circles. Give each one two ceremonies and a distinct expected answer to the same question. Seat one of the same people and the same agent in both places. Give one caller access to only one ceremony in each place, another access to both in one place, and a third no access. Mark expected source records before running.

| Case | Passing observation |
| --- | --- |
| Place and identity | The same question about the next commitment citing a personal or episode context returns the corresponding answer and Wheel source. Aliases of the same owner resolve to one identity. Distinct owners with the same display label get distinct spaces. |
| Derivation and restricted reach | After the provider finishes derivation, scoped recall can combine authorized evidence from two ceremonies. With one of those ceremonies withheld, the answer, representation, citation and prompt context each omit both its raw material and conclusions that need it. Deliberate multi-space reach synthesizes only evidence read independently in each authorized space. |
| Authority and fallback | An actor with one safe ceremony can retrieve it and receives the documented result when the provider cannot confine reasoning. A caller with no authorized reach receives no sources, counts, conversation material or scope metadata about inaccessible records. Test each intended route and credential class from the service-boundary inventory. |
| Change in authority | Remove one grant after an answer, a conversation share and a cache entry exist. Within the very next request the affected saved turn and evidence are withheld. Other scopes remain available under their own current grants. |
| Write, backfill and recovery | A restart or retry produces one eligible projection for a source revision. Conflicting ownership and withdrawn material stay excluded. Restore and rollback preserve those exclusions. During pending derivation, explicit limited or unavailable status distinguishes it from a successful empty search. |
| Efficacy and cost | Reviewers approve a measurement budget before the pilot. Record time from projection to useful recall, the expected sources found, and latency and cost for scoped and wider recall against authorized Wheel record search. Each option must meet the budget and show zero outside-reach facts and sources in these cases. |

Record actual outputs and the evidence receipt for each case. Treat an out-of-reach fact, source or retained derivative as a failed case even when the rest of the answer is accurate.

## Decision and creative advancement scenario

An operator completes a pilot and enters the version-pinned evidence statuses. The decision drawing holds review when the service boundary is unverified or failed. It sends each eligible candidate to review and sends both to comparison only when stewards permit a shared provider workspace. The stewards read the receipts, discuss evidence and operating cost, and record a ruling in [Honcho #4](https://github.com/miadisabelle/mia-honcho/issues/4). The drawing keeps that authority as a separate person's decision. A review route confers no operating authority.

### Model replay cases

The following inputs exercise the decision table. Each replay matched the listed outcome and rule. Every case leaves the placement ruling with the stewards.

| Service boundary | Workspace pilot | Named-scope pilot | Shared workspace policy | Review route | Rule |
| --- | --- | --- | --- | --- | --- |
| unverified | unverified | unverified | undecided | `hold` | 1 |
| failed | passed | passed | allowed | `hold` | 1 |
| passed | passed | failed | undecided | `review_workspace` | 3 |
| passed | passed | passed | forbidden | `review_workspace` | 3 |
| passed | failed | passed | undecided | `hold` | 5 |
| passed | unverified | passed | allowed | `review_named_scope` | 4 |
| passed | passed | passed | allowed | `compare_candidates` | 2 |
| passed | failed | failed | allowed | `hold` | 5 |
