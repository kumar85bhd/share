# VATE — Discovery information architecture and UX
Office implementation brief | 21 December 2026 | Workstream B

## OMP instruction
Read this brief and the Parallel Development Plan. Inspect the latest office VATE code and current in-flight Discovery changes first. Return B0 assessment and a concrete milestone plan; stop before modifying code until owner approval. Implement only agreed deltas, one gate at a time in a separate worktree. Reuse the current graph/extractors, persisted results, model adapter and scenario contracts as far as possible. This is not a new RAG or knowledge-graph project.

## 1. Problem and target outcome

Discovery is a technical extraction AND application understanding stage. Current screenshot review suggests that useful facts exist but fragmented labels and flat lists overwhelm human review. For a small demo, screenshots showed counts such as 20 targets, 12 capabilities, 25 proposed requirements, 111 functional-analysis items, 108 behavior items and 40 awaiting confirmation; one understanding job took roughly 981 seconds. These are displayed counts from a prior checkpoint: verify definitions, overlapping categories and actual current runtime. Do not set a hard target number of capabilities/requirements or optimize for artificially low counts.

The human should be able to answer:
1. What does this application do?
2. What are its business capabilities and user workflows?
3. What rules, requirements, implementation facts and uncertainties support those workflows?
4. Which Unit/API/UI surfaces are linked? Where is evidence missing?
5. Is the understanding sufficiently reviewed to proceed to Scenarios?

Keep low-level details available on demand, not discarded. Discovery must not silently declare source behavior to be intended correct behavior or generate approved tests. A route, function or validation branch is not automatically a business requirement.

## 2. Target information hierarchy

Application
  → Domain/group (optional, only when useful)
    → Capability (a meaningful business or technical responsibility)
      → Use case/workflow (actor/goal, trigger, main steps, observable outcomes)
        → Requirements/business rules/observed behaviors
          → Technical evidence (UI route/events, API endpoints, service/functions, existing tests)

This is a navigation hierarchy, not a rigid tree. The underlying evidence model is many-to-many: one capability has multiple workflows; a workflow spans multiple layers; one requirement can map to multiple workflows/functions/endpoints; shared components can support several requirements; standalone Unit/API behavior is legitimate. A component can remain unassigned with a clear reason. Never manufacture UI or API mappings just to fill columns. Domain/group is not mandatory for small projects.

Two entry paths converge:
- **Top-down (requirements available):** preserve supplied document statements and IDs → identify capabilities/use cases and relevant implementation → distinguish implemented, partial, conflicting, missing or unresolved evidence → reviewer confirms scope. Preserve unimplemented requirements; do not drop them because code lacks a match.
- **Bottom-up (source-only):** deterministic extraction → resolve technical links across layers → assemble bounded connected evidence → infer capability/use case and observed rules → clearly label candidate intent as unconfirmed → human validates/corrects before intended requirement approval. Missing requirement documents must never prevent discovery.

Both paths preserve existing tests as evidence, not proof of correctness or full coverage. Keep user-provided, inferred, observed and reviewer-approved assertions distinct.

## 3. Logical contracts (adapt current schema, no duplicate database)

At B0 map existing types, IDs, relations and API calls onto this logical contract. Extend only missing behavior. Do not rename existing contracts blindly. Persist normalized records or derive a stable versioned read projection from existing records. All stored or returned entities are scoped to a project and source/discovery revision.

| Logical entity | Required logical fields |
|---|---|
| Discovery snapshot | project_id, snapshot_id, source_revision/hash, requirements revision if present, extractor/contract version, processing state, created_at, staleness, coverage/gap summary |
| Capability | stable_id, name, concise purpose, optional group, workflow refs, evidence refs, review state |
| Use case/workflow | stable_id, capability refs, title, actor/goal when known, trigger, preconditions, ordered steps (where evidenced), expected/observed outcomes clearly distinguished, alternative branches, requirement/rule refs, evidence refs, gaps, review state |
| Requirement/rule | stable_id, human-readable label, statement, provenance (provided/inferred/observed), intent status (unconfirmed/confirmed/conflicting etc.), review state, references to source requirement and evidence, linked workflows |
| Technical component | stable_id, kind (UI/API/function/service/existing test/etc.), human-readable label, locator/symbol/route, source evidence refs, status |
| Evidence | immutable ref, source snapshot, path, symbol or selector/document location, line/span when valid, content hash or equivalent existing integrity check, origin/type, extraction method |
| Relationship | source and target IDs, type, evidence refs, origin (deterministic/inferred/manual), resolution status (verified/candidate/unresolved/conflict), direction semantics |
| Review decision | entity/revision, decision, reviewer identity per existing single-user flow, reason for rejection, optional approval note, timestamp, supersession/history |
| Gap | category, impacted entity/layer, plain-language explanation, resolution action, blocking/non-blocking designation with rationale |

Illustrative relationship types (reuse equivalents): capability_contains_workflow, workflow_relates_to_rule, requirement_maps_to_workflow, UI_triggers_event, UI_calls_API, API_invokes_function, function_calls_function, test_exercises_component, evidence_supports_assertion, conflicts_with. For uncertain links, retain candidate state; unresolved relation need not have a fabricated target. Relationships must be evidence-backed and traceable; semantic similarity alone is not proof of a technical call chain. Evidence can be shared without merging distinct requirements.

Review state and evidence confidence must be orthogonal: observed/verified source facts can still represent defects; inferred business intent is not approved automatically. Keep observed behavior separate from desired outcome, especially when requirements and code conflict.

### API/view contract
Reuse existing endpoints or introduce the smallest additive compatible read interface:
- Discovery overview: snapshot state, source/requirements mode, meaningful counts with definitions, current review summary, actionable gaps, next action.
- Capability/workflow list: search, filter, grouping, page/cursor; display-friendly labels and counts, not full source payload.
- Selected capability/workflow: steps, rules, mapped layers, review state, evidence summaries, unresolved/conflicting links.
- Evidence detail and relationship neighborhood: scoped to selected item and revision, lazy loaded, bounded pagination, source locator and authorization checked.
- Review mutation: existing combined workflow where applicable; explicit valid revision, selected records, decision, reason required only on rejection; reject stale edits, support batch review only of eligible items.
- Scenario handoff: selected reviewed scope, immutable revision/ref IDs, rules with intent status, observable outcomes, technical targets, available and missing evidence, provenance. Preserve existing consumers/adapters. No scenario approval implied by Discovery review.

Avoid inventing HTTP paths or migrations at planning time. Report exact current routes/schema and proposed compatible additions. Validate project scope, revision consistency, referential integrity, no dangling verified edges, and clear semantics for empty/unknown/stale/partial. Never return secret values in evidence or client payload. No unrestricted repo reads, no new permissions.

## 4. Pipeline improvements — evidence first

### B1.1 Understand current pipeline
Inventory source scanners, framework support, UI route/JSX/event/API call resolvers, backend route/function graph, existing test recognition, requirements parser, context builder, agent contracts, review/audit fields, storage and scenario consumers. Capture actual inputs/outputs and timing of each stage. Use the prior evaluation to prioritize, but verify current gaps. A graph existing in storage is insufficient if the model receives only a flat list of facts.

Prior independent office evaluation baseline (reported at e967d23; benchmark-specific, not a new audit of latest code): 22/29 matched components, 16/26 matched relationships, 14/14 backend facts, 2/2 test components under existing scoring limits, zero matched UI event and UI request edges reported, 0/4 UI journeys, 13/16 structural paths. Clarify granularity mismatches and denominator before comparison. Missing frontend evidence is a priority. Actual transmitted LLM input was not verified in that baseline; reconstructed context is not proof.

### B1.2 Normalize and connect
- Reuse deterministic framework-aware evidence; address actual missing frontend route, guard/redirect, JSX binding, event handler and API-call links supported by source (e.g. handler to request to endpoint to service). Preserve backend working links and existing-test links; separate static evidence from runtime observations.
- Group by responsibilities and connected behavior, not by code filename, endpoint count or isolated inventory row. Use source anchors and resolved edges to build coherent candidate workflows. Keep cross-layer links, accessory technical operations, orphan facts and unresolved references visible.
- Use deterministic identity/normalization and exact duplicate detection first. For potential semantic duplicates, compare actor/goal, trigger, rule/outcome, evidence and relevant graph neighborhood. Shared name or endpoint alone is insufficient. Semantic merge candidates need validation, and human review if ambiguous.
- Consolidate equivalent labels (“Health”, “Health Operation” etc.) only where the same behavior is supported. Login UI, credentials validation and authentication API might belong under one Authentication capability, but different outcomes/rules (invalid credentials vs valid session vs protected-route redirect) must remain distinguishable. Keep distinct low-level Unit test targets/checks.
- Maintain alias/supersession mapping from original item/ID, all source references, links and review history. Approved records never mutate silently; incompatible changes create new revisions and stale dependent artifacts.
- Do not hide genuinely missing capabilities or flatten exceptions just to lower counts. Report exact-dedup count, semantic merge candidates, accepted/rejected merges, unclassified facts and unresolved edge counts with examples.

### B1.3 Connected context and model role
Prefer existing deterministic graph/traversal plus relevant code/requirement spans. Select the connected neighborhood of a target workflow, include cross-file edges, relevant source and business conditions, and enough UI behavior to derive a meaningful purpose. Supply a bounded typed output contract. Include provenance and evidence reference IDs; validate all returned refs and semantics. Missing evidence should result in an explicit gap, not invented source facts. Reject/hold invalid or unsupported model output.

Prior controlled pipeline exercises showed that full repository text can be low relevance while structurally complete paths can still omit critical business rules. Therefore measure both technical connectivity and business evidence sufficiency. Prior reported model comparison suggests connected context can improve use-case completeness while increasing latency; GPT-OSS is a provisional Analyst candidate only, not a blanket replacement for all agents. Reuse existing global model settings and existing qualified task routing; no new models or platform changes. Capture actual model input metadata (safe, approved/redacted), selected refs, omitted evidence and reasons, budget, model/prompt version, number of calls, duration, retries and validation failures. Don't log secrets or send unauthorized code. Use hashes/IDs and safe aggregate diagnostics where content retention is not permitted.

Avoid per-item hallucination-inducing requirements mandates, excessive repeated full-code calls and unbounded repair loops. Bound inference per agreed pilot; compare cached/reused and changed revision behavior. If evidence cannot fit the budget, segment by meaningful workflow and mark missing context. Cache by project/source/requirements/extractor/model/prompt version as appropriate; avoid stale reuse. Record time by extraction, context prep, inference and persistence/review projection. Investigate reported 981s with actual measurements; do not promise a latency target without baseline. No automatic extra inference merely to switch tabs, expand evidence or render a diagram.

## 5. UX — one understandable default

Use consistent Projects design language and the current application shell. Discovery is a workspace with a compact project header/current snapshot and a primary next step. Suggested views (adapt to existing navigation, consolidate rather than add more controls):
1. **Overview** — scan state/revision, high-level app understanding, meaningful capabilities/workflows, review completion and actionable gaps. Primary action based on actual state: Scan source, Review understanding, Retry failed stage or Continue to Scenarios. Progress stage names in plain words; do not expose model internals.
2. **Application Understanding** — capability list/grouped tree on left or above; selected capability/workflow detail with description, main flow, business rules, outcomes, supporting layers and review status. Filter/search by capability, workflow, review and layer. Show only meaningful primary information; preserve selection when switching views.
3. **Requirements & Rules** — provided requirements separate from source-derived observations and inferred proposals, with evidence links and conflicts/unknowns; concise list/details and review actions. Avoid a duplicated unstructured table of every technical fact.
4. **Technical Inventory** — Unit/API/UI subfilters (plus other technical kinds where existing), searchable/paginated; component labels and mapped workflows. Source path, selector, signature, raw identifiers, full snippets, edge provenance and diagnostic data are expandable side details, not landing content.
5. **Review & Gaps** — compact actionable queue: missing or contradictory evidence, unconfirmed intent, ambiguous merge, incomplete workflow mapping, failed extraction, stale snapshot. Show what can be reviewed now and how to resolve gaps. Bulk confirm eligible items; allow correction/rejection and reason only on rejection. Never approve unseen conflicting or unsupported inferred intent by default.

Use integrated detail panel/drawer rather than endless accordion nesting, clear breadcrumbs, consistent review badge semantics, visible filter counts with definition, empty state, loading/error/cancel/retry when supported, and a clear distinction between no evidence and no functionality. Keep selected snapshot and scope visible when stale/partial. Avoid duplicate lists and multiple competing primary actions.

### Example: illustrative demo authentication (verify against actual source)
Capability: Authentication
- Sign in with valid credentials → authenticated state → home page; evidence might include login form/event, login endpoint and credential validation function.
- Invalid sign-in → understandable error, no authenticated session; separate expected outcome pending intent confirmation if source-only.
- Protected home access without session → redirect to login if actual route guard supports it; otherwise show a gap.
- Sign out → session cleared and navigation changes if evidenced.
An associated Unit/API/UI map is a set of supported links, not three mandatory test cases per workflow. A shared rule can support several workflows. Existing UI clicks and a backend health endpoint should not be represented as unrelated duplicate business requirements. These examples are design illustrations, not verified claims about office demo code.

## 6. Optional visuals (practical first phase)

The interactive concept should become a genuine optional in-app view powered by the same normalized Discovery data; do not create static demo-only artwork or an independent editing system.

**Default:** accessible list/detail with business-readable summary. Add a “Flow”/“Map” toggle at selected capability or use case; deliver this focused diagram in B3 after the P0 core gates; owner may explicitly defer it if it threatens core stability. A broader global map is optional backlog. Two useful perspectives:
- Workflow flow: observed trigger → steps/decision → outcomes, with evidence-linked UI/API/function labels on demand. Use directional arrows only when order/relationship is evidenced; if sequence unknown, label it as relationship view, not a false workflow.
- Local relationship map: selected requirement/capability/workflow in focus, directly related UI/API/Unit components and relevant rules, including candidate/unresolved links distinguished visually and textually. Click/focus node opens existing detail drawer; layer filters and focus/expand supported where useful.

Optional application-level overview of capability groups can show counts and support click-to-drill-in, not every method/node. For a large app, default to selected scope, bounded first-hop links, grouping, filters and explicit “show more”; do not try to layout every code entity. Preserve accessible keyboard/list fallback with equivalent evidence and relationships. No model call for rendering, no new graph database/BPMN engine, no graph editor, no standalone visualization application. Use existing frontend primitives; propose any extra library with size/security/office install rationale and approval. First demonstrate on a small demo and a larger synthetic view fixture; ensure labels are readable, absent links are honest and switching modes retains selection.

## 7. Review and version gates
- Technical extraction finishes with source revision, completeness warnings and reproducible evidence; partial scan is not a successful full scan.
- Application understanding references the extracted snapshot; reviewer can confirm observed understanding or correct it. Provided requirement stays authoritative as supplied, but intended behavior still needs review where contradictory. Source-derived behavior is explicitly marked, not automatically a normative requirement.
- Readiness for scenario design is based on reviewed scope and relevant supported outcomes, not full repository perfection. Selected scopes with missing material evidence should be blocked or explicitly held for review; nonblocking orphans remain visible. Continue with reviewed supported subset if existing governance permits. Explain blockers and missing layers.
- Rescan semantics: retain unchanged stable identities and review history where evidence/revision semantics permit; flag changed evidence and stale dependent cases/scripts. Preserve old snapshots and immutable approvals, no destructive replacement. Reopening UI, sorting, viewing diagram or refreshing status creates no revision. A new meaningful source/requirement/interpretation revision is handled by existing versioning. Preserve rejection and reapproval policies.
- Discovery does not generate scenarios/scripts or require runtime URL to approve understanding. Scenario stage consumes reviewed evidence, decides composition of related cases (e.g. successful login + verify home + logout), and supports combined scenario/case approval. Execution remains separate and AUT owner-managed.

## 8. Acceptance gates and test strategy

| Gate | Work | Required output |
|---|---|---|
| B0 | Inspect current code and reconcile already delivered changes | Exact differences, actual contracts and timing, baseline outputs, ownership plan, migration compatibility, pilot budget, stop for approval |
| B1 | Connected evidence, normalization/classification and versioned projection | Real source-only and requirements-present fixture results, provenance integrity, dedup decisions, unresolved gaps, unchanged existing consumers; independent metric exports if available |
| B2 | Default capability-centered UI, requirement/rule/technical details, review and handoff | Browser demonstration with real persisted demo state; supported scope can be reviewed and opened in existing Scenario flow; core acceptance passed |
| B3 | Focused interactive map, scale/fallback and UX polish | Evidence-backed map in selected context; if broad map deferred, document why; responsive UI and regression, no extra inference on render |
| B4 | Integration and independent comparison | Same frozen benchmark/adapter, before/after comparison with actual revision and comparable metrics; no hardcoding or answer leakage; owner signs scope |

### Acceptance matrix
- DISC-01: Source-only project scans without requirement document. Human-readable capabilities/use cases and inferred intent distinguished from code fact.
- DISC-02: Provided requirements map many-to-many to evidence; unmapped/conflicting/missing requirements remain visible. No generated requirement silently replaces supplied text.
- DISC-03: Connected UI event/route/guard/request, API and Unit/service paths supported by source; independent Unit/API operations without UI remain legitimate. Missing/dynamic edges flagged; verified links have evidence anchors.
- DISC-04: Duplicate labels consolidate only with equivalent meaning and supported context; contradictory outcomes, conditions and distinct branches retained. Each original source ref and audit record remains reachable.
- DISC-05: Representative demo capability list can be reviewed without opening technical inventory. Capability, use case, requirement/rule and evidence distinctions clear; counts reconcile with actual categories.
- DISC-06: Source evidence accessible on demand with correct file/symbol/span/snapshot; unknown/stale refs fail closed; no cross-project access or secret disclosure.
- DISC-07: Review queue, individual and eligible-bulk confirmation/correction/rejection work; reason mandatory only for rejection; conflicts/unsupported intent not silently approved; revision checks enforced.
- DISC-08: Real existing Scenarios receives reviewed scope, linked technical targets, supported outcomes, evidence and gaps; no regression in generation/publication approval; no URL asked for Discovery review.
- DISC-09: Rescan unchanged and changed source tested; preserve old approvals/scripts/runs and history, show stale dependent scope, no duplicate revisions on read-only interactions.
- DISC-10: Optional focused map is driven by actual persisted data and shows only supported relationships plus clearly marked uncertainty. Click/details and filters usable; equivalent list fallback; unrelated facts not shown as part of sequence. No new inference on switching.
- DISC-11: UI has readable default screen at 1366×768 and 1920×1080, narrow-width behavior and supported themes; loading/empty/error/retry states; no raw IDs, source blobs or long code paths by default. Search/filter/pagination and keyboard access work.
- DISC-12: Large synthetic fixture (e.g. at least hundreds of components; agree exact representative size at B0) proves scoped list/query and map do not render unbounded graph; measure actual time and payload size, no fabricated benchmarks.
- DISC-13: Compare extraction/relationship/context completeness, irrelevant/duplicate context and missing business evidence to independent frozen evaluation on both apps. Benchmark-specific desired targets: 29/29 component matches, 26/26 relationship matches, 4/4 UI journeys, preserve 14/14 backend and existing-test baseline. Report partials and granularity limitations. These targets are not guarantees of general model quality. If an unresolved gap remains, holder documents impact and owner decides acceptance; do not change reference to force pass.
- DISC-14: Timing and inference cost evidence before/after on same source and configuration, actual prompt/context budget and validation results. No claims of improvement if not measured, no new repeated calls for UI navigation.
- DISC-15: All prior regression identities retained, frontend production build, migration/fresh DB, two project isolation, approved existing workflows preserved; Windows/Linux tested where available and unverified items reported.

Use representative real code from existing demo and a second independent/synthetic fixture with provided requirements, source-only counterpart, missing UI path, conflict, duplicate aliases, shared service, standalone Unit/API and changed source. Test actual end-to-end persistence and real browser rather than only JSON/visual mocks. Independent evaluator owns frozen gold references; export actual pipeline stages using approved adapter without altering evaluator semantics. Do not give frozen expected answers to development model.

## 9. Deliverables and reporting
At each gate: work-state checkpoint commit, changed files, commands, exact pass/fail/skip, actual evidence with secrets hidden, accepted/unresolved gaps and next scope. At B4: compact before/after screenshots of demo default and selected workflow map, actual capability/use-case/evidence counts and definitions, representative mappings and missing evidence, independent comparison, measured time and model usage, migration/rollback, acceptance matrix. Stop before new infrastructure, unrelated scenario redesign or enterprise security/production approval. Exact latest office implementation not inspected by this brief; confirm current behavior and contract at B0.
