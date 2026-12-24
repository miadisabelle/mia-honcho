# 01 · Reverse-engineer

## A · Creative intent already visible

A person asks what was agreed in a ceremony and can return to continue the question. The Wheel keeps records and evidence, while Honcho can recall meaning from those records. A personal circle and an episode's main circle already give those relationships different homes. [Miadi circle memory](https://github.com/jgwill/Miadi/blob/40622d4f/lib/memory-conversations.ts) · [Wheel person and episode circle definitions](https://github.com/jgwill/medicine-wheel/tree/884327d/src/community-identity/src)

## B · Where a question goes

| Entry | Reach today |
| --- | --- |
| [Circles home](https://github.com/jgwill/Miadi/blob/40622d4f/app/api/circles/memory/route.ts) | “Mine” is a seat-based selection of ceremonies, optionally narrowed to named circles. It can include episode and personal circles. |
| [Ceremony](https://github.com/jgwill/Miadi/blob/40622d4f/app/api/ceremony/%5Bid%5D/memory/route.ts) | Starts at a ceremony. It also supports circle, subject and seat-based reach; a continued conversation keeps its opening reach kind. |
| [Author's Desk](https://github.com/jgwill/Miadi/blob/40622d4f/app/api/ncp/desk/%5Bepisode%5D/memory/route.ts) | Defaults to readable ceremonies with the resolved episode path; it also offers deliberate circle and “mine” reach. |
| [Agent visibility](https://github.com/jgwill/Miadi/blob/40622d4f/lib/ceremony-access.ts) | Certain reading routes can use a scoped service relation and the circle's answer to agent readers. The memory route uses the ordinary ceremony read rule. Seeing a circle, asking memory and speaking are separate permissions. |

Each Miadi memory route sends a resolved ceremony allowlist through the Wheel. The Wheel also keeps the memory conversation. Prior turns, companion exchanges, and the visibility of saved answers matter independently of filtering a fresh provider query. [Miadi memory conversations](https://github.com/jgwill/Miadi/blob/40622d4f/lib/memory-conversations.ts) · [Wheel memory server](https://github.com/jgwill/medicine-wheel/blob/884327d/lib/memory.ts)

## C · What the provider already does

- `@medicine-wheel/memory` resolves reach and reads canonical Wheel records. `@medicine-wheel/honcho` is the server-side provider. Each Wheel instance configures one Honcho workspace for both projection and provider recall. The projection queues failures and resends from the stored record. [Memory contract](https://github.com/jgwill/medicine-wheel/tree/884327d/src/memory) · [Projection](https://github.com/jgwill/medicine-wheel/blob/884327d/lib/honcho-projection.ts)
- The wrapper maps a ceremony to a session and preserves speaker and source identifiers. It uses the first linked ceremony for a beat today, with cycle or standing-session fallbacks. Diary entries can land in an episode session. Those existing destinations record useful history alongside records that will need review before any replay. [Honcho wrapper](https://github.com/jgwill/medicine-wheel/blob/884327d/src/honcho/src/index.ts)
- The wrapper already confines message search by session and uses a session allowlist for dialectic and representation where supported. Shared-workspace peer representations still accumulate from participation across sessions. Honcho's named scopes derive their own scoped view; the session allowlist path recalls explicit conclusions only. [Wheel `askWithin`](https://github.com/jgwill/medicine-wheel/blob/884327d/src/honcho/src/index.ts) · [Honcho 3.2.2 scope semantics](https://github.com/miadisabelle/mia-honcho/blob/17ddeae5/docs/v3/documentation/features/advanced/scopes.mdx)

## D · What can grow from this

The source record already knows the place that held it. Carrying that relation into storage and derived memory lets an agent continue personal work in its owner's circle and shared work in an episode without blending their histories. A deliberate multi-circle question can use authorized evidence from several places without creating a new standing profile.

## E · What to preserve

Keep the Wheel canonical, the stable ceremony-session identity, source attribution, a non-blocking write path with retry, and server-computed access checks. Keep a meaningful empty response when reach is empty and a confined record-search path when reasoning is unavailable. [Memory provider rationale](https://github.com/jgwill/Miadi/blob/40622d4f/packages/honcho/AGENTS.md)

## F · Deployment and evidence

The editing branch is `deploy/eury-8133`, observed at [`17ddeae5`](https://github.com/miadisabelle/mia-honcho/tree/17ddeae5). A read-only host check on 2026-12-23 saw the running Docker services and Honcho OpenAPI 3.2.2 with scope endpoints. The deployment notes describe the historical trusted-network configuration in [`deploy/eury.md`](../../deploy/eury.md). Provisioning private memory requires a verified service authentication boundary. The [checked-in key route](../../src/routers/keys.py) supports workspace, peer and session claims. The documented behavior of newer Honcho releases needs a version-specific check before it becomes a dependency. This pass inspected service metadata and repository source. Corpus placement, deployed credential enforcement and retrieval quality remain acceptance work for the implementation pass.
