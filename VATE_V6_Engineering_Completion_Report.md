# VATE V6 engineering completion report

**6.0.0rc1 • 15 December 2026 • Local evaluation only**

VATE passed both Linux regression suites, three consecutive clean three-layer runs per interpreter, and the sample escaped-defect improvement cycle. Four pinned generated tests also ran successfully against a second application in a separate disposable QA environment. An approved independent execution environment inside VATE remains unavailable. Enterprise acceptance is on hold.

## Finding dispositions

| Register | CLOSED | PARTIAL | OPEN | EXTERNALLY BLOCKED |
|---|---:|---:|---:|---:|
| Independent review | 15 | 17 | 0 | 3 |
| Original F and G findings | 1 | 15 | 0 | 1 |
| All 52 rows | 16 | 32 | 0 | 4 |

These registers overlap. **36 rows remain unresolved.** PARTIAL includes outstanding engineering work, including release blockers. EXTERNALLY BLOCKED is reserved for rows whose disposition depends on external qualification. Eight external acceptance procedures also affect partially implemented rows. See Findings_Closure_Matrix.md for sources, tests and remaining risks and Requirements_Traceability_Matrix.md for product scope.

## What passed

| Check | Observed result |
|---|---|
| Original dev2 rerun | 118 passed on 3.10.12 in 88.94 s and 118 on 3.12.16 in 84.75 s. Baseline only |
| Linux 3.10.12 RC1 | 135 passed, zero failures, errors or skips in 96.17 s. Two deprecation warnings |
| Linux 3.12.16 RC1 | 135 passed, zero failures, errors or skips in 92.14 s. One deprecation warning |
| Linux lifecycle | Clean setup and repeat setup on both runtimes, retained sentinel, pip check and two healthy startup and shutdown cycles each. Startup samples 716 and 585 ms on 3.10, 620 and 715 ms on 3.12 |
| Upgrade | Four prior checkpoint digests and a reviewed publication preserved on dev2 migration and unchanged rescan. Stale POSIX startup marker recovered |
| Control Center | TypeScript and Vite build succeeded. Chromium 158.0.8127.0 visited ten workspaces at 390 px without horizontal overflow. Sample scan, decisions, publication, 3/3 clean execution, selected feedback, integrity, effort timer and ZIP download passed |
| Independent browser design | Keyboard navigation, new project, manual case, review, publication, saved suite, download, blocked execution, graph and archive/restore passed. Twenty axe checks across ten screens and two themes reported zero selected WCAG violations. Human assessment pending |
| Sample qualification | Three consecutive runs per interpreter, each covering Unit, API and UI. All nine results per runtime passed. Saved approvals, source digests, generated script hashes, mandatory step and assertion mappings, baseline bindings and frozen selections checked |
| Reference runtime | Two Unit scripts, one HTTPX sequence and one Playwright journey passed on each interpreter. Four decisions, 27 mapped steps and 29 assertion nodes. Source unchanged, disposable orders and workspace removed. Screenshot, trace and XML digests recorded |
| Feedback | Nine paired trials on 3.12, three changes per layer, all clean sides passed. Eight detections, one escape. Separate workflow on both interpreters strengthened the welcome assertion, required fresh approval and detected the same previously escaping change |
| Safety and recovery | Project and role denials, invalid request handling, stale publication and artifact checks, cancellation, process timeout, interrupted results, rollback, tamper detection and quarantine exercised. No unapproved publication, project leak or unauthorized source change observed in these checks |

Automated review actors exercise approval enforcement. They cannot grant human sign-off. The reference sequence exercised boundary and exception behavior, an async method, authenticated create, get, replace, patch and delete, missing identity and missing resource, response-derived values, invalid and valid UI input and control state. VATE generated and reviewed the publications using a controlled model contract. A separate script verified their bytes before executing them. Its runtime results are outside the product ledger. The model success field correctly remains unavailable. No office inference or independent holdout score is claimed.

## Phase gates and remaining engineering work

| Phase | Implemented and checked | Gate disposition |
|---|---|---|
| 0 | Locks, pip repair, lifecycle and upgrade | PARTIAL. Linux verified. Windows, corporate mirrors and offline installation pending |
| 1 | Ten workspaces, SQLite graph, durable jobs and themes | PARTIAL. Full snapshots remain, human accessibility and usability pending |
| 2 | Repository inventory, reuse by hash, opt-in excerpts, registered routes and final sample DOM identifiers | PARTIAL. Complex OpenAPI, dynamic applications and credentialed Git need wider validation |
| 3 | Structural oracle checks, duplicate normalization, correction attempts, review and model measurements | PARTIAL. Semantic equivalence, reviewer ground truth and office model evaluation remain |
| 4 | Typed Unit, HTTPX and Playwright plans, mapping, reviewed fixtures and export | PARTIAL. Generalized fixture provisioning and teardown remain |
| 5 | Trusted sample, partial results, interruption recovery and restricted reference adapter | PARTIAL. No live rootless provider, Windows process-tree proof or corporate execution |
| 6 | Selectable feedback, structural classification, graph integrity, aggregate import, measurement and timing | PARTIAL. Independent evaluation and matched study outstanding. Coverage has limited denominators |
| 7 | Both Linux regressions, browser, migration, concurrency and package checks | PARTIAL. External platform, security and user acceptance gates remain |

All eight phases have engineering evidence. None has full external release acceptance. The incremental regression selections recorded 29, 36, 38 and 45 passes during stages 1–4. The final engineering module recorded 17 passes including six abrupt-exit boundaries. An early authorization check exposed a nested-router mismatch. Explicit endpoint matching fixed the designer and foreign-project paths. Other recovery cases stage running records before process exit. Live worker descendants after a hard parent kill still need qualification. The remaining test warnings concern Starlette TestClient and OpenTelemetry compatibility.

## Performance and limits

The 10,000-case synthetic dataset yielded project, graph and matrix p95 response times of 57.36, 129.97 and 97.56 ms over 25 requests each. Three commits took 685, 317 and 322 ms. SQLite grew to 16,330,752 bytes. Process peak RSS was 110,608 KiB. A queued cancellation was acknowledged in 10.19 ms. Five cached browser transitions to 75-row pages took 101.77–152.25 ms. These are local measurements.

The 60.27-second exercise completed 282 revisions and 1,720 read cycles. In a separate 300.52-second run, six real publications plus synthetic 64 KiB payloads sustained 1,326 commits and 6,911 concurrent reader cycles. Integrity passed. Peak RSS increased from 55,728 to 69,580 KiB, disk from 531,539 to 177,171,539 bytes and CPU time totaled 133.926 seconds. This growth warrants retention and checkpoint redesign before large deployments. These exercises do not establish multi-day stability.

The measured Unit trial covered 6/12 statements and 1/6 branches of validators.py. Coverage is per trial. API targets, approved journeys and observed behavior counts are distinct from whole-application source coverage. The feedback score describes known changes only.

## Release decision

| Use | Decision | Required boundary |
|---|---|---|
| Trusted local Linux evaluation | GO | Authorized, sanitized data and explicitly enabled unchanged sample |
| Office sample evaluation | CONDITIONAL GO | Approved workstation, browser, dependencies and role assignments. Windows is a test target |
| Independent design and export | CONDITIONAL GO | Authorized local input and human review. Separate disposable QA evidence only |
| Independent execution through VATE | HOLD | Qualify pinned reference image, controllers and cleanup |
| Corporate execution | NO-GO | Keep disabled until IT authorizes and verifies a real provider |
| Enterprise deployment | NO-GO | Resolve P0/P1 gaps, external identity, protected audit, independent scoring and human acceptance |

No rootless Podman provider was available. The alternative namespace probe failed with operation not permitted and the Landlock ABI probe was unavailable. Command construction and denial checks cannot establish containment. The sample runs as trusted code. Other release risks include the Windows job-assignment race, heuristic secret filtering, unanchored local logs, full-state growth and incomplete independent result lineage.

Use docs/OFFICE_ACCEPTANCE.md for owner-specific steps, evidence and decision criteria. See docs/ENGINEERING.md for deployment and migration. Current logs, JUnit, workflow records, browser checks, performance data, release manifest and reproduction instructions are under verification/engineering. Earlier evidence remains historical. Run python scripts/check_evidence.py on a clean extraction. The inventory is unsigned. No approval to deploy or claim productivity savings follows from this report.
