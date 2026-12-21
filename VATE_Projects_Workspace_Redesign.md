# VATE — Projects workspace redesign
Office implementation brief | 21 December 2026 | Workstream A

## OMP instruction

Read this document and the accompanying Parallel Development Plan. Work from the latest approved office VATE checkpoint, not an older downloaded RC. First inspect the current Projects UI, project API, navigation, settings and persistence. Report the current features, actual file ownership, remaining gaps, intended screen structure and regression plan. Stop at the planning gate for owner approval. Once approved, implement A1–A3 incrementally in the Projects branch/worktree. Do not edit Discovery internals; coordinate shared changes through the integration owner.

## A. Goal

Make Projects a professional project portfolio and entry point to the test-engineering workflow. The user should create or reopen a project, see its current progress and immediately know what to do next. It is not a settings dump or a technical inventory. This is a refinement of existing functionality, not a replacement product.

## B. User experience

### Portfolio (default Projects screen)
- Clear title, search by project name, meaningful filters (e.g. active/archived, workflow status if supported), sort by last updated/name; primary New project action.
- Table/list with project name, repository/source summary, latest stage/status, last updated, next action. Use compact, readable human labels. Only show quantities that are reliable from persisted data.
- Clicking a project opens its overview; row action menu contains existing edit/archive/restore operations where appropriate. Destructive actions retain confirmation and backup behavior. Do not introduce a permanent creation form alongside the list.
- Responsive empty state guides creation or existing demo project. Distinguish no results from no projects; loading/error/retry states retain context.
- No UUIDs, long hashes, full filesystem paths, agent names, prompt/token counters or duplicate summary tiles by default.

### New project
Use a concise modal or dedicated route (choose based on existing conventions and accessibility). Required: project name and repository/source information as supported today; optional description and requirements source. Progressive disclose advanced options and validate each relevant field inline. Keep requirements genuinely optional. If existing workflows need repository import/clone and source verification, expose actionable feedback without changing authorization. Retain local/GitHub/corporate Git paths already supported. Close/cancel without creating unintended projects; guard duplicate submission. After successful creation open project overview. Do not start an expensive scan automatically unless current behavior mandates it and user explicitly accepts.

Do not ask for the global LLM model, API key, execution provider or application startup as prerequisites to create a project. Keep existing global LLM Settings. Application runtime URLs and interpreter/test-data references belong in relevant execution/project environment settings, never approval of scenarios.

### Selected project overview
Proposed layout (adapt to the actual codebase):
- Header: project name, compact source label, status, project switcher/back, primary context-sensitive next action.
- Workflow strip: Project setup → Discovery → Scenario review → Automation → Execution → Results, using existing actual stage names where they differ. Highlight current stage and blockers. Approved stages are not implied by counts of raw artifacts. Links navigate to the actual workspace, scoped to the active project.
- Main panel: concise summary of source revision, optional requirements, most recent discovery, reviewed understanding/scenarios, script/run state and recent changes, where supported by existing data.
- Secondary project sections: Overview, Source, Requirements, Environment/Execution settings, History. Use existing setting paths; do not duplicate multiple editable versions of one field. Hide rarely used controls in appropriate detail panels.
- For no discovery: “Scan source”; existing discovery needs review: “Review application understanding”; reviewed scope: “Open Scenarios”; approved cases pending code: “Generate automation”; approved scripts pending run: “Run approved tests”; etc. These are examples, not hard-coded status assumptions; map to actual workflow and explain blockers.
- Show changed source or stale downstream artifacts honestly. Viewing/reopening a project never changes its version or approvals.

### Design standards
Use one enterprise design language with Discovery: aligned header/content grid; consistent spacing, typography, buttons, status semantics, focus states, tables and drawers. Primary action obvious. Avoid unnecessary nested cards, large ornamental banners, decorative step numbers, long scrolling with unrelated controls, and information repeated in several panels. Keyboard navigation, visible focus, readable contrast, accessible field errors and usable layouts at 1366×768 and 1920×1080, existing light/dark themes and narrow widths. Preserve platform's established navigation pattern; no unnecessary new UI library.

## C. Data and contracts
Prefer existing project API and storage. Derive stage/state from actual latest stable persisted records; do not manufacture “progress %” or duplicate counts from incomplete data. If existing summary API is inadequate, propose a small backward-compatible aggregate with project identity, name, display source, last updated, stage, state, next action, reason and optional revision/staleness metadata. Distinguish absent, unknown, stale and zero. Use project-scoped queries and existing permissions; no new role system. Shared API client or route changes need integration-owner agreement. Do not persist new project status solely to support a UI label.

## D. Implementation gates

| Gate | Change | Evidence required |
|---|---|---|
| A0 | Inspect latest repo and agree design/file boundaries | Current screen captures, baseline commit/test counts, proposed layout, API reuse and exact modified files |
| A1 | Portfolio, create/reopen flow | Real project list and create/edit behavior; no default form clutter; no requirement/LLM prerequisites |
| A2 | Project overview, next action, settings navigation | Project-specific links, actual status and staleness, source and history preserved |
| A3 | Polish, regressions | Browser walkthrough and regression on own worktree, accessibility and responsive checks, merge-ready commit |

Record findings after each gate. Avoid unrelated refactors and stop on unexpected data-loss, permission, shared-contract or workflow regressions.

## E. Acceptance tests

- PRJ-01: Default Projects shows portfolio, not long creation form. Search, sort/filter and no-match state work.
- PRJ-02: Create a valid local-source project without requirements, runtime URL or model selection; reopen after reload.
- PRJ-03: Optional requirements attach/update using existing workflow; remote repository options and validation preserved.
- PRJ-04: Invalid source/error recoverable, cancel and duplicate-submit do not create unintended projects.
- PRJ-05: Two separate projects show their own real discovery/scenario/run states and navigation; no cross-project data.
- PRJ-06: Correct next action for new project, completed scan, pending review, approved case and execution states; unknown/stale/blocked data clearly indicated, no invented progress.
- PRJ-07: Existing project settings, archiving/restoration (if present), source revision/history and approvals retained.
- PRJ-08: Global model settings stay global; user need not perform routine CLI operations or assume admin role.
- PRJ-09: Browser screenshots at 1366×768/1920×1080 and narrow width in supported themes; no horizontal overflow hiding primary controls; keyboard and focus checked.
- PRJ-10: Existing regression identities preserved; no new failures or unexplained skips; frontend production build passes; tests exercise actual persisted API data, not merely mocked cards.

Return: baseline/HEAD, changed files, acceptance matrix with actual evidence, screenshots with sensitive values hidden, regression summaries, open gaps, and exact merge/rollback instructions. Do not mark office/production acceptance automatically.

## F. Scope boundary
No LLM evaluation, no new Discovery extraction, no Scenario generation refactor, no deployment/security-policy redesign. No requirement to redesign every workspace. Record future improvements in backlog. The shared design proposal is based on reviewed screenshots and earlier approved decisions, not a source-code audit of the latest office state; reconcile against the actual repo before editing.
