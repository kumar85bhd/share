# VATE V6 requirements traceability

RC1 • 15 December 2026. This map covers approved scope. The [finding register](Findings_Closure_Matrix.md) expands individual gaps. The [original V6 register](docs/V6_MATRIX.md) retains prior IDs. Evidence filenames below are relative to verification/engineering. Named tests passed in both final JUnit files. Acceptance by the customer remains pending.

| Phase and requirement | Implementation | Verified evidence | Outstanding boundary |
|---|---|---|---|
| 0 • Python floor, locks, pip repair, startup and shutdown | requirements.lock, scripts/setup_v51.py, scripts/v51_runtime.py, OS wrappers | install310.log, install312.log, test_real_pip_recovery, upgrade.txt | Windows and managed offline hosts |
| 1 • Responsive ten-workspace desktop and mobile UI | control-center/v6, control-center/build | build.log, browser.txt, scale-browser.txt | User and assistive technology acceptance |
| 1 • Project separation, access and transactional jobs | vate/access.py, ledger.py, graph.py | test_managed_scope, test_endpoint_registry, test_rollback_and_audit | Enterprise identity and long-term audit |
| 2 • Local and remote repositories, requirements and rescans | vate/v5.py, Discovery.tsx, Projects.tsx | test_independent_project_and_model_contract, test_oracle_guard_and_cache | Office Git and complex projects |
| 2 • Unit, route, OpenAPI and UI evidence, registry and history | vate/v5.py, sandbox_demo.py, graph.py | test_evidence_and_registry_invalidation, final312-workflow.json | Limited syntax and sample-only runtime test IDs |
| 3 • Shared endpoint, grounded positive, negative and boundary generation | vate/v5.py, assessment.py | test_bounded_design, test_model_metrics, reference310.json | Real model, semantic evaluation and wider duplicate detection |
| 3 • Draft, edit, decide, retire, reapprove and block stale publication | vate/v5.py, Scenarios.tsx | test_previous_oracles_require_review, test_three_layers, browser.txt | Human decision quality |
| 4 • Pytest, HTTPX and Playwright generation, data dependencies and script export | vate/plans.py, workspace.py, contracts, control-center/v6 | test_plans_and_fixtures, test_state_change_and_chain_guards, reference312.json, browser.txt | General fixture provisioning and additional frameworks |
| 4 • Exact approval, step, assertion and publication bindings | vate/v5.py, graph.py | both final workflow JSON files, test_unsafe_input_and_missing_assertion, scripts/check_evidence.py | Automated review fixtures do not constitute office approvals |
| 5 • Policy, isolation, monitoring and controlled execution | vate/execution.py, isolated.py, sandbox_demo.py, provider | test_no_provider_fallback, isolation.txt, both final workflows | Live independent provider and corporate approval |
| 5 • Cancellation, timeout, restart, partial records and cleanup | vate/ledger.py, v5.py, windows_job.py | test_cancel_running_job_and_recover, test_timeout_terminates_process, test_abrupt_restart | Live parent death and Windows |
| 5 • Named suites, comparison, failure inspection, rerun and downloads | vate/workspace.py, control-center/v6 | browser.txt, test_three_layers | Wider historical comparison trials |
| 6 • Feedback selection, escape, strengthening and reapproval | contracts/feedback-v3.json, vate/execution.py, Quality.tsx | feedback.json, both final workflow JSON files | Sample-only feedback |
| 6 • Frozen, independently evaluated suite | vate/v5.py, contracts/v6-openapi.json | test_aggregate_authentication_only, test_three_layers | External score and attestation |
| 6 • Requirement to evidence, proposal, scenario, test, approval, script, result and defect | vate/graph.py, workspace.py, control-center/v6/features.tsx | test_integrity_graph, test_graph_archive_migration, browser.txt | Full independent execution chain |
| 6 • Matrix, impact, audit, exports, coverage and effort | vate/assessment.py, v5.py, workspace.py | browser.txt, test_study_requires_matching_outcomes, feedback.json | Whole-app coverage and human study |
| 7 • Installation regression, recovery, scale, archive and restore | scripts/workspace_copy.py, benchmark_v6.py, endurance.py, tests | final310.xml, final312.xml, benchmark.json, endurance.json, test_backup_and_retention | Multi-day, platform and external acceptance |
| 7 • Release evidence, guides and walkthrough | scripts/check_evidence.py, docs, manifest.json | Extracted distribution integrity check | Unsigned local evidence |
