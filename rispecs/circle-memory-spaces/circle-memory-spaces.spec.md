# 03 · Circle memory spaces

Proposed for review in [mia-honcho #4](https://github.com/miadisabelle/mia-honcho/issues/4) and [Miadi #1401](https://github.com/jgwill/Miadi/issues/1401). [System](./circle-memory-spaces.sysdf.json) · [Placement](./memory-placement.erdf.json) · [Lifecycle](./space-lifecycle.smdf.json) · [Recall sequence](./ask-within-a-space.sqdf.json) · [Placement decision](./provider-placement.dmdf.json). The provider contract is intended for [`@medicine-wheel/honcho`](https://github.com/jgwill/medicine-wheel/tree/884327d/src/honcho) and [`@medicine-wheel/memory`](https://github.com/jgwill/medicine-wheel/tree/884327d/src/memory).

Capability addresses in the Wheel registry

- `miadi-capability://jgwill/medicine-wheel/package/@medicine-wheel/honcho`
- `miadi-capability://jgwill/medicine-wheel/package/@medicine-wheel/memory`

## Desired outcome

Each Factory person and episode has an independently addressable memory space. Each can support conversation continuity and grounded inference, even when the same people and agents work in both places. The person or agent can tell which place answered and follow authorized evidence back to the Wheel.

## Current reality

People and episodes already have separate circle bindings. Retrieval already carries a ceremony allowlist. The Wheel's configured Honcho workspace covers projection and recall for the deployment. [Reverse-engineering](./01-reverse-engineer.md)

## 1 · Identity and placement

A **memory space** is a Factory concept. Its identity is the tuple of Factory deployment or tenant, space kind and canonical owner reference. Backend names are opaque and resolved server-side.

| Kind | Canonical anchor | What belongs |
| --- | --- | --- |
| Person | Stable Wheel person ID. The main circle uses `person_id` and `person_role: main`. | That person's main circle and any additional circle explicitly bound to the person space. A ceremony about someone in a different circle stays with its own circle. |
| Episode | Canonical Chronicle episode identity. Resolve the current authoritative episode path against the Chronicle. | Its main circle (`episode_path`, `episode_role: main`) and explicitly episode-bound circles or episode records with confirmed provenance and consent. |
| Other circle or unresolved | Canonical circle and ceremony references, or an unresolved placement entry | Preserve current authorized Wheel-native access. Additional provider spaces need an explicit ownership decision. Missing, ambiguous, conflicting or unbound private records stay outside the new provider paths. |

A rename, episode renumbering or aliased path must resolve to the same registered space when the Chronicle confirms continuity. The numeric episode label, display name, peer, source string and last-used workspace are insufficient evidence. If no stable episode key is available, persist an authoritative binding and aliases before enrolling that episode. Conflicting anchors go to steward review.

The Wheel assigns one owning space for an eligible record from its canonical context. A source with several ceremony links needs an unambiguous owning ceremony. Any later reuse across spaces requires a separately authorized share or transfer with provenance and a destination access policy. One ceremony maps to one session within its owning space. A person's peer identity remains stable within the space, including across its ceremonies. The same peer ID in two backend workspaces refers to independent provider memory.

## 2 · Authorization and recall

Miadi derives the caller and execution place from authenticated identity and trusted Factory records. The Wheel accepts resolved scope and authority from a trusted host and enforces space placement and the final ceremony allowlist at the provider boundary. Equivalent policy applies to agent tools and any other exposed route. Scope is the intersection of the intended space, explicitly requested reach, current permissions and confirmed record placement. Empty reach has an empty response. Unverified authority or an unsupported boundary produces a refusal or a scoped and clearly labeled Wheel-native record result.

A person's or episode's selection does not confer access by itself. For people, apply current ceremony rights and circle agreements. For agents, apply an explicit memory-read authorization in the active context in addition to the relevant seat or currently valid delegation, the circle's agent-reader policy and any restrictions on underlying records. Recheck on each operation, including for agent identities with a seat assigned through a person. A shared credential, administrator role, public episode page, public circle listing, or identity mentioned as a peer is insufficient by itself for private memory. Define audited service and steward access explicitly.

Apply the same reach to ask, search, context, representation, conclusions, write-back, citations, agent prompt context and saved or cached recall. Derived data inherits its evidence's access requirements. Whole-space representation and inference are eligible only when all evidence they may use is within current reach. With narrower reach, use proven session-constrained reasoning or authorized record retrieval. If none is available, return an explicit unavailable state. Logs and receipts carry opaque identifiers and operational status; content telemetry requires its own authorization.

“Mine”, subject, and other deliberately broader queries resolve to an explicit set of allowed sessions in each space. A supported wider query reads each space independently and can synthesize only from its separately authorized, attributable results. It creates no shared peer representation. A continuation or a retry keeps its original space selection and can use only prior material still authorized for its reader. A saved or shared answer carries the access requirements of the evidence it used, including uncited reasoning input; use a fresh, confined answer when those requirements cannot be established.

## 3 · Provider and host contract

**Proposed reference placement.** Use an authenticated Honcho workspace per person or episode space, resolved by the Wheel. Use an isolated test realm for staging. The deployment steward confirms provisioning, least-privilege service credentials, network reachability, REST and MCP policy, key rotation, backups and recovery on the installed version before admitting private data. Only the trusted provider layer holds provider credentials. Authenticate and confine alternate routes, including legacy and maintenance surfaces. A workspace name supplies data placement; enforcement depends on authenticated access and route policy.

**Alternative to evaluate.** Native Honcho named scopes can provide their own derived view and attach sessions asynchronously. This is an option if the installed version, authenticated service boundary, access to unscoped operations, derivation and revocation all meet the same acceptance cases. The checked-in key API and current upstream documentation differ in their advertised claim kinds. Verify the key claims on the exact release before selecting this option. Record the resource cost for both placements, including workspace provisioning, derivation lag, search and reasoning quality, and bounded fan-out for “mine”. The provider choice remains with the deployment and Wheel maintainers after a synthetic pilot. [Honcho scopes on the branch](../../docs/v3/documentation/features/advanced/scopes.mdx) · [Current key API](https://honcho.dev/docs/v3/api-reference/endpoint/keys/create-key)

The [placement review](./03-provider-placement-review.spec.md) specifies the evidence both candidates must provide, the review route and the stewards' ruling.

Projection and provider reads must share the placement registry. A successful projection records the canonical source reference and revision, destination, session and idempotency identity. Before delivery or replay, check that the routing version and current consent still admit the record. A stale receipt results in review or re-resolution with current policy. Retries remain safe across interruptions and do not write a second copy. Return lag or availability distinctly from a lack of relevant evidence. The Wheel stays authoritative for writes and searchable source records.

## 4 · Historical data and revocation

1. Restrict access to the legacy provider corpus and inventory source, binding and consent metadata under steward control. Separate confidently placed records from ambiguous records in the migration inventory.
2. Rebuild eligible records from the canonical Wheel with provenance and idempotent receipts. Derive fresh summaries, embeddings, representations and conclusions inside each destination. Hold records of unknown origin or permission for steward review. Keep consent withdrawals from being replayed.
3. Reconcile counts and exclusions per space and session, await derivation readiness, then run the synthetic positive and negative cases. Admit spaces individually once both access controls and retrieval quality pass.
4. On loss of access, withdrawal, or corrected placement, cut affected recall immediately. Invalidate saved and cached evidence access, stop retries, and reconcile provider data and dependent artifacts under the approved retention policy before reopening any affected reach. Backups and restores must preserve those restrictions and recheck withdrawn material before serving.
5. On rollback, pause affected provider projection and reads and continue with currently authorized Wheel records where safe. Keep mixed legacy inference disabled throughout rollback. Compare receipts and permissions before resuming.

The lifecycle marks space activation separately from the eligibility of each record. A ready space can have quarantined or delayed records when those records cannot contaminate its approved reach.

## 5 · Creative advancement scenarios and acceptance

**Personal and episode continuity.** In a synthetic fixture, Person A, Person B, Episode X and Episode Y each have distinct evidence. A shared speaker and agent appear in both A and X. Ask the same ambiguous question from A and X. A names only A's agreement, X names only X's, both cite the correct Wheel source, and each can continue within its space after a restart. Independent episodes with matching short labels and personal and episode aliases resolve to the intended stable space.

**Bounded collaboration.** An agent authorized for A and X asks separately from each context. Retrieval produces the correct context and provenance. Drop the agent's grant to A while its prior personal answer and a projection retry exist. The agent can still recall X; it cannot recall A or replay A's prior answer, cached prompt, citation or queued write through that revoked grant. A direct human seat is evaluated under current policy. Testing includes old, empty, forged and over-budget reach, and both the application and service/tool routes. A provider service job with independent authority re-evaluates record consent under that authority.

**Migration and failure.** Replay a proper record twice, a record with conflicting anchors, a deliberately withdrawn record and a record whose derivation is pending. Verify one eligible projected copy, visible pending status, confinement throughout, and intentional omission of uncertain or withdrawn material. Unsupported scoped reasoning, loss of a backend and rollback produce safe and distinguishable results.

**Recall efficacy.** For the synthetic fixture, capture per-space projection lag, time to first useful answer, source accuracy and multi-space query cost. Compare to authorized Wheel search and the current session-allowlist path. Require correct source presence and zero outside-scope facts or citations in the fixture. Maintainers set numeric latency and cost budgets from the pilot evidence before rollout.
