# VATE V6 RC1 findings

15 December 2026. Counts include overlapping original findings. Each row has one disposition. CLOSED applies to the stated scope. PARTIAL includes residual engineering work.

| Register | Closed | Partial | Open | Externally blocked |
|---|---:|---:|---:|---:|
| Independent review | 15 | 17 | 0 | 3 |
| Original | 1 | 15 | 0 | 1 |
| Total | 16 | 32 | 0 | 4 |

Evidence paths start at `verification/engineering/`. Named tests use the suffix after test_ in tests/ and passed in final310.xml and final312.xml. Backend paths start at vate/, React files at control-center/v6/. B covers browser.txt. R covers both reference JSON files. W covers both final workflow JSON files. D covers feedback.json. L covers benchmark.json, scale-browser.txt and endurance.json. See docs/Remediation_baseline.md for the earlier wording.

| ID | Issue | Root cause | Change and source | Current evidence | Remaining limitation | Status |
|---|---|---|---|---|---|---|
| EX-01 | Missing general-purpose execution providers (P0) | Only sample dispatch | Rootless, pinned reference worker in isolated.py and provider/worker.py | no_provider_fallback, isolation.txt | Podman unavailable. No general adapter | PARTIAL |
| EX-02 | Sample-specific execution validation (P0) | Template checks preceded dispatch | Separate publications, selected and policy resolution in v5.py and execution.py | no_provider_fallback, isolation_rejection_and_integrity, R | Provider acceptance tracked separately | CLOSED |
| EX-03 | Resource limits (P0) | Limits descriptive | isolated.py requires cgroup v2 and bounds container, output and artifacts | no_provider_fallback, isolation.txt | Kernel enforcement untested. Trusted sample has no hard resource sandbox | PARTIAL |
| EX-04 | Filesystem and network isolation (P0) | Host subprocess trust | isolated.py builds no-mount, network-disabled, read-only container command | no_provider_fallback, R | No live isolation or cleanup certification | PARTIAL |
| EX-05 | Windows process cleanup (P1) | Process trees tied to parent | windows_job.py attaches kill-on-close job from sandbox_demo.py | timeout_terminates_process on Linux only | Native Windows and spawn race check required | EXTERNALLY BLOCKED |
| EX-06 | Interrupted execution recovery (P1) | Only batch-end durability | v5.py commits each trial, ledger.py marks interruptions and quarantines | recover_partial, abrupt_restart, cancel_running_job_and_recover | Child survival after sudden service loss needs host tests | PARTIAL |
| GEN-01 | Independent application runtime validation (P0) | Generated files only collected | scripts/verify_reference.py runs four approved pinned cases separately | R, all four passed twice | In-product execution, independent defect scoring and live inference blocked | PARTIAL |
| GEN-02 | Expanded operation runtime verification (P1) | Advanced operations lacked runtime evidence | plans.py and examples/parcel_lab exercise typed calls, chained requests and browser steps | R, state_change_and_chain_guards | Bounded operation set only | CLOSED |
| GEN-03 | Fixture lifecycle (P1) | Limited provisioning and cleanup | plans.py validates dependencies, verify_reference.py injects ephemeral identity and deletes orders | plans_and_fixtures, R | No general account lifecycle | PARTIAL |
| GEN-04 | Oracle correctness (P1) | Source linkage mistaken for correctness | assessment.py rejects conflicting checks and reports category gaps | oracle_guard_and_cache, bounded_design | Human oracle adjudication required | PARTIAL |
| GEN-05 | Duplicate detection (P1) | Exact equality misses reordered checks | assessment.py canonicalizes headers and checks, flags overlap | model_metrics, oracle_guard_and_cache | No general semantic equivalence | PARTIAL |
| GEN-06 | Model evaluation framework (P1) | No model scorecard | assessment.py aggregates structural validity, rejection, corrections, reach and usage | model_metrics, R | Confirmation is a proxy. Independent semantic labels and office data missing | PARTIAL |
| TR-01 | Full-state checkpoint growth (P1) | Repeated full JSON | v6_history.py compresses checkpoints, graph.py shares revisions | upgrade.txt, L | Full snapshots still grow | PARTIAL |
| TR-02 | Revision graph architecture (P1) | Incomplete links | graph.py persists policy, response, excerpt and test edges with membership | graph_archive_migration, W, B | Checkpoints remain authoritative. Some job state outside graph | PARTIAL |
| TR-03 | Relationship integrity (P1) | Checks stopped at script | workspace.py verifies graph hashes, relationships, foreign project, results and artifact digests | integrity_graph, B, isolation_rejection_and_integrity | Selected revision check, capped diagnostic examples | CLOSED |
| TR-04 | SQLite transaction behavior (P1) | Reads requested writer lock | ledger.py opens read-only transactions after migration | rollback_and_audit, L | Initial migration needs writer | CLOSED |
| TR-05 | Crash consistency (P1) | Unknown mid-write behavior | ledger.py transactions, v5.py incremental commits and restart quarantine | abrupt_restart x6, rollback_and_audit | Process faults only. No disk power-loss simulation | CLOSED |
| TR-06 | Historical source evidence (P1) | Hashes without source context | v5.py retains opt-in filtered excerpts, Discovery.tsx shows availability | oracle_guard_and_cache, history_survives_rescan | Limited to eligible rows, no full reconstruction | CLOSED |
| QL-01 | Feedback mutation breadth (P1) | One change per layer | contracts/feedback-v3.json supplies three per layer | D, W | Sample scope | CLOSED |
| QL-02 | Defect-specific mutation application (P1) | Hardcoded layer patch | sandbox_demo.py verifies exact source and single application on disposable copy | D, nine clean pairs with cleanup | Validity still subject to independent review | CLOSED |
| QL-03 | Explicit defect selection (P1) | Implicit selection only | Quality.tsx and execution.py pair selected IDs, groups or defaults | trial_selection, B, D | Requires matching publication | CLOSED |
| QL-04 | Structured failure classification (P1) | Text could misclassify failure | sandbox_demo.py records phase, exception and line. execution.py checks mapping | feedback_classification, D, W | Equivalent and invalid labels require adjudication | CLOSED |
| QL-05 | Independent holdout evaluation (P0) | Independent evaluator unavailable | v5.py freezes suite and verifies one signed aggregate against current bindings | aggregate_authentication_only, W | No independent score or separation attestation | EXTERNALLY BLOCKED |
| QL-06 | Actual coverage collection (P1) | Counts conflated with behavior | assessment.py splits stages, sandbox_demo.py captures branch and line data | D, W, trial_selection | Per-test validators.py only. Journey denominator uses approved plans | PARTIAL |
| SEC-01 | Deployment security modes (P0) | Implicit workstation trust | access.py requires identity file in engineering mode and denies enterprise | endpoint_registry, managed_scope | Local remains single-user trust | CLOSED |
| SEC-02 | Endpoint authorization (P1) | Route prefix ambiguity | access.py uses registered names and nested router matches | endpoint_registry, managed_scope, access | No external identity assurance | CLOSED |
| SEC-03 | Actual request size enforcement (P1) | Length header trusted | v5.py counts received bytes and checks media and malformed input | boundaries returns 413, 415 and 422 | Application limit only | CLOSED |
| SEC-04 | Audit integrity (P1) | Mutable local timeline risk | ledger.py seals ordered event hashes and prevents ordinary edits | rollback_and_audit, L | No independently stored anchor or rollback protection | PARTIAL |
| SEC-05 | Secret management (P1) | Free text and credentials | v5.py filters known values, plans.py uses references, reference QA checks persisted data | boundaries, unsafe_input_and_missing_assertion, R | Unknown secrets and raw browser traces require sanitized inputs | PARTIAL |
| SEC-06 | Corporate isolation and identity integration (P0) | No trusted corporate boundary | access.py and execution.py deny, contracts/enterprise-authorization.schema.json defines handoff | endpoint_registry, no_provider_fallback | IT integration and authorization outstanding | EXTERNALLY BLOCKED |
| VER-01 | Outdated evidence checker | Historical evidence selected | scripts/check_evidence.py verifies current release files, JUnit, mapping, freeze and feedback | Packaged checker and digest mismatch test | Unsigned inventory | CLOSED |
| VER-02 | Regression breadth | Mostly structural checks | tests/test_engineering.py adds negative, recovery and runtime paths | 135 per interpreter, R, B, D | No native Windows | CLOSED |
| VER-03 | Independent reference application verification | Independent design stopped before execution | scripts/verify_reference.py checks approved hashes, four executions, graph and cleanup | R | Separate QA, no in-product result chain | PARTIAL |
| VER-04 | Abrupt shutdown recovery | Hard stops untested | tests/test_engineering.py exits child at six boundaries | abrupt_restart, recovery.txt | Execution and artifact states staged, no live descendant kill | PARTIAL |
| VER-05 | Sustained performance | Only short latency trials | scripts/endurance.py, benchmark_v6.py and check_scale_browser.py add repeated writes, readers and 10k pagination | L | No multi-day representative office load | PARTIAL |
| F01 | General execution (P0) | Sample coupling | execution.py and isolated.py split authorization | no_provider_fallback, R | See EX-01 | PARTIAL |
| F02 | Revision storage (P1) | Checkpoint-only history | graph.py, ledger.py add immutable SQL edges | graph_archive_migration, L | See TR-01 and TR-02 | PARTIAL |
| F03 | Test generation breadth (P1) | Narrow generation | plans.py adds typed multi-step contracts | R | See GEN-03 | PARTIAL |
| F04 | Semantic grounding (P1) | Unverified expectations | assessment.py and v5.py guard drafts | oracle_guard_and_cache, R | See GEN-04 | PARTIAL |
| F05 | Control Center usability (P1) | Fragmented workflow | control-center/v6 feature screens, integrity and defect selectors | B, L | Human accessibility and usability outstanding | PARTIAL |
| F06 | Independent quality (P0) | Thin feedback and no independent score | execution.py trial pairing, v5.py freeze | D, W | See QL-05 | PARTIAL |
| F07 | Security boundary (P0) | Shared authority | access.py roles and ledger.py seals | managed_scope, rollback_and_audit | See SEC-04 through SEC-06 | PARTIAL |
| G01 | Discovery breadth (P1) | Static limited discovery | v5.py reuses unchanged rows, sandbox_demo.py records final DOM test IDs | oracle_guard_and_cache, W | No general browser crawler, limited OpenAPI syntax | PARTIAL |
| G02 | Environment lifecycle (P1) | Sample-only startup | workspace.py readiness and disposable target review, provider/worker.py startup | state_change_and_chain_guards, R | No general service manager | PARTIAL |
| G03 | Job recovery (P1) | In-process interruption | ledger.py durable states and v5.py progress | cancel_running_job_and_recover, abrupt_restart | Hard-kill orphan qualification pending | PARTIAL |
| G04 | Suite management (P1) | Ad hoc reruns | workspace.py versioned suites, comparison and pinned members | B, three_layers | Broader historic comparison acceptance pending | PARTIAL |
| G05 | Coverage clarity (P1) | Count-based reporting | assessment.py measurements and Reports views | W, D | See QL-06 | PARTIAL |
| G06 | Matched effort study (P1) | Missing matched outcomes | workspace.py matched scopes and effort criteria | study_requires_matching_outcomes, B | Human participants required | EXTERNALLY BLOCKED |
| G07 | Deployment (P0) | Interpreter and pip recovery | scripts/setup_v51.py, v51_runtime.py and OS launchers | install310.log, install312.log, real_pip_recovery, upgrade.txt | Windows and offline office installation pending | PARTIAL |
| G08 | Scale and endurance (P1) | Narrow scale evidence | scripts/endurance.py and benchmark_v6.py | L | See VER-05 | PARTIAL |
| G09 | Backup and retention (P1) | No tested migration path | scripts/workspace_copy.py and workspace.py verify copies, archives and retention | backup_and_retention, B, upgrade.txt | Large archive, Windows restore and compaction unverified | PARTIAL |
| G10 | Release documentation (P2) | Earlier operating instructions | README.md, docs/ENGINEERING.md and docs/Walkthrough.html cover RC1 | B, upgrade.txt and packaged guide checks | Office sign-off separate | CLOSED |
