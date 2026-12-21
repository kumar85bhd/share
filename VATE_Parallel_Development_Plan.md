# VATE — Parallel office development plan
21 December 2026 | Two bounded workstreams | Implementation authorization after planning gates

## 1. Decision and objective

Proceed with two parallel OMP activities: A redesigns Projects; B improves Discovery's information architecture end to end (backend and frontend). Both must deliver a demonstrably simpler human workflow on the latest office version. The existing extraction and evidence assets are valuable; organize and connect them rather than discarding them. No separate product, graph database, new RAG service or new inference model is authorized.

The current office source is authoritative. Prior screenshots are useful design evidence, not proof of the current repository state. Do not start from an older external RC or silently overwrite in-flight office updates.

## 2. First checkpoint (owner + both sessions)

1. Let the existing Discovery improvement activity reach a stable commit or explicitly agreed recoverable checkpoint. Preserve uncommitted user work.
2. Capture current branch/commit, dirty state, migration status, dependency lock, baseline test identities/results, known failures and UI screenshots. Back up the office database using approved workflow; never use live office data for destructive tests.
3. Confirm actual project components, shared API/contracts/client, routes, shell, styles, migrations and Discovery-to-Scenario interfaces. Agree ownership and a common baseline. No new admin/user roles.
4. Use two Git branches and separate worktrees from that baseline (e.g. vate/projects-ux and vate/discovery-ia; choose actual office names). Separate ports, test databases, artifact output and local execution configs. Ensure no secret files or corporate source snapshots are committed/exported. No concurrent migration against the same database.
5. Both sessions return their A0/B0 plans and stop for office owner approval. Resolve overlapping changes before implementation. If isolation is impossible, sequence only conflicting portions; do not have two agents edit one worktree simultaneously.

## 3. Ownership and tasks

| Area | Owner | Boundary |
|---|---|---|
| Projects portfolio/create/overview | A | Own project components, local styles and project UI tests; reuse current project APIs |
| Discovery model/read projections, extraction/evidence improvements | B | Own Discovery services/contracts/migrations/tests; additive compatibility |
| Discovery views, map, review UI | B | Own Discovery components, tests and local styles |
| Shared navigation, project context, global tokens, shared API client, dependency lock | Integration owner | Coordinate one change at a time; neither agent independently rewrites shared files |
| Scenario inputs and traceability | B proposes, integration owner approves | Maintain old consumers; only additive adapter/contract work necessary for correct handoff |
| Independent pipeline evaluation | Separate evaluation session | Frozen benchmark/evaluator, same adapter and baseline comparisons; no solution leakage |
| Execution, approvals, publication, global model setup, reports | Existing functionality | Preserve; fix only direct regression introduced by this change |

Each workstream must list exact files it expects to touch at planning gate. Shared files require agreed edits or a small integration patch. Never change the whole application to achieve these two targeted tasks.

## 4. Office prompts

### OMP session A — paste this
> Act as VATE Product UX Engineer. Follow the supplied Projects Workspace Redesign and Parallel Development Plan. Inspect the latest approved office baseline and return A0: current behavior and gaps, existing APIs, precise file ownership, proposed layout, acceptance criteria, and checkpoint/test plan. Do not modify code until I approve A0. After approval, implement A1–A3 in your separate worktree using real persisted data, preserve all existing features, and report evidence at each gate. Do not edit Discovery or shared contracts without coordination. Keep changes compact and recoverable; stop rather than expanding scope.

### OMP session B — paste this
> Act as VATE Principal Test Engineering Architect and Discovery UX Engineer. Follow the supplied Discovery Information Architecture and Parallel Development Plan. Inspect the latest office implementation and reconcile with existing Discovery improvements before proposing changes. Return B0: actual extraction/evidence pipeline, backend contracts, counts and overlap definitions, discovered quality gaps, file ownership, migration/compatibility plan, screen structure, measurable gates and expected inference budget. Do not modify code until I approve B0. After approval, implement B1 then B2 then bounded B3 in your own worktree, with real persisted evidence and a reviewable capability/use-case structure. Preserve scenario/execution consumers and prior approvals; no new infrastructure or benchmark-specific hardcoding. Stop if gate fails or model budget requires approval. Report real results and checkpoints.

## 5. Incremental execution and stop conditions

| Sequence | A | B | Exit condition |
|---|---|---|---|
| 0 | A0 baseline + layout | B0 baseline + data contract | Owner agrees both plans, file ownership and tests |
| 1 | A1 portfolio/create | B1 normalized model/evidence read projection + actual quality gaps | Real project flow works; evidence integrity/revision/consumer tests pass |
| 2 | A2 project overview | B2 capability-centered Discovery UI | Human review of demo app and source-only/requirements workflows; actual navigation correct |
| 3 | A3 polish/tests | B3 small optional map + regression | Responsive, no clutter, working table fallback, no fake data |
| 4 | Merge A, then B (recommended if A changes fewer shared contracts) | Rebase/merge with owner coordination | Combined smoke, migration, build, all baseline regressions and independent evaluation |
| 5 | Office UAT | Office UAT | One complete end-to-end demo, acceptance recorded; remaining engineering/external blockers honest |

Estimated effort is provisional: A 0.5–1.5 engineering days, B 2–4 days after inspection; do not treat these as commitments. B1/B2 are core. If visualization threatens core delivery, defer global view, retain at least a practical focused workflow view if feasible. No arbitrary deadlines that override quality gates.

Stop at a failed gate, restore correctness before proceeding. Stop for owner approval before new dependencies, destructive migration, expanded LLM calls, scope creep, change of model or new architecture. Capture current state in local work-state file after each gate: commit, modified paths, completed checks, actual output, open blockers, next smallest task, commands and rollback. Keep reports concise; session-limit recovery must not require re-auditing the whole product.

## 6. Regression and evidence expectations
- Run baseline existing suite and relevant focused tests per gate, preserving regression identities. Compare actual before/after counts, no unexplained failures/skips. No blanket weakening of tests.
- Use existing Windows and Linux Python compatibility; report native Windows checks only if run. Build React/TypeScript and test real browser UI. Do not bypass office policy.
- Use two separate test projects and fresh/upgrade storage fixtures. Preserve prior approvals, publication, run artifacts, source snapshots, traceability, test data and audit history.
- Demo from first-time project creation through Discovery in source-only and requirements-present modes, human review, transition to existing Scenarios and approved automation/execution where authorized. AUT remains owner-started. No actual corporate execution implied by a UI walkthrough.
- Separate evaluator reruns Phase 3 with identical frozen references, adapter version and inputs, recording new SHA and comparability gaps. Compare with measured baseline, not a new hand-tuned reference. Do not feed private reference answers to the generator.
- Keep offline evaluator and LLM qualification kits unchanged. Model semantics and downstream inference not established by passing extraction/retrieval tests alone.

## 7. Integration sign-off
Integration owner checks diff ownership, contract compatibility, storage migration/rollback and CI on merged checkpoint. Generate one office candidate, version/checksum, concise change log and acceptance matrix with PASS/FAIL/PARTIAL/NOT RUN and evidence. Owner approves before office rollout; security/Windows/independent evaluation gates remain separately tracked if pending. Next phase only after Discovery is useful and trustworthy: Scenario Engineering quality, merging/composing related scenarios and test-layer coverage. Do not reopen execution-provider architecture as part of this scope.

## 8. Decisions and open items
Recommended architecture and file split are proposed, not claims about current office implementation. Exact APIs, component names, data semantics, performance targets and implementation schedules must be confirmed at A0/B0. Optional diagrams must be grounded in same reviewed data. The owner can authorize smaller scope if actual code already satisfies requirements.
