# VATE V6 release readiness

**HOLD for production and office deployment.** Development build 6.0.0.dev1, 14 December 2026. The safe scope is local engineering evaluation using the bundled sample on a suitable workstation. No formal phase sign-off or enterprise security clearance has been recorded. January 3, 2027 remains a target.

## What ran

| Linux runtime | Tests | Failures | Skips | Clean runs on the revised sample suite |
|---|---:|---:|---:|---:|
| Python 3.10.12 | 106 | 0 | 0 | 3 of 3 |
| Python 3.12.16 | 106 | 0 | 0 | 3 of 3 |

These are the same tests on two runtimes. Both include legacy end-to-end tests and opt-in V6 acceptance checks. The sample suite comprised one Unit boundary, one API readiness check and one UI login and display-name check. Each final baseline run passed all three checks. Separate tests passed the negative plans. The runs used a test reviewer identity. The saved manifests contain three approvals per final suite with no missing mappings. The test suite rejected unapproved revisions, cross-workspace source selection and modified scripts. Source digests matched before and after execution. These observations apply to the tested cases and cannot prove universal absence of leakage, unauthorized changes or vulnerabilities.

The unchanged UI passed a redirect-only test. Removing the welcome name also passed that weak test. VATE blocked immediate republication of the revised draft. After the automated decision and new publication, the stronger assertion caught the identical change. The revised UI and the Unit and API tests each detected one controlled feedback defect. No independent holdout score or measured productivity improvement is claimed.

## Gate evidence

| Phase | Implementation and verified evidence | Remaining release condition |
|---|---|---|
| 0 • Partial | Linux setup, pip recovery, hashed dependency lock, start, health, stop and repeated install. See install310.log, repeat.log and browser.txt. | Windows native install and approved browser distribution. Managed browser download returned HTTP 403 here. The default system launcher lacked its binary. Tests used provisioned Chromium 158.0.8127.0. |
| 1 • Partial | Compiled Vite React/TypeScript interface, 10 workspaces, light/dark control, project SQLite history and workers. Browser flow and 390 px navigation passed. | Extended accessibility, hard shutdown and migration trials. Full snapshots can grow substantially. |
| 2 • Partial | Sample and independent postage example. All seven expected static targets were found. Local rescans, stale checks and project isolation were exercised. | Corporate repository and authorized remote Git, unsupported-stack coverage, incremental discovery and live evidence probes. |
| 3 • Partial | OpenAI-compatible wire fixture validated three plans and rejected four invalid or duplicate proposals. Review, revision, rejection gates and model settings exist. | Internal endpoint, AI fidelity and corrections. A fixture response is not a live model evaluation. |
| 4 • Partial | Deterministic Python, HTTPX and Playwright publication, hashes, step spans, assertions, downloads, collection through sample execution and ZIP reports. | Complex fixtures, import resolution, broad protocol coverage and collection outside the authorized sample. |
| 5 • Partial | Controlled subprocesses, real job counters, cancellation, timeout, selected rerun, restart-state recognition, JUnit, screenshots and traces. | Native Windows cleanup, headed browser, target branch measurement, abrupt crash recovery and approved execution isolation. |
| 6 • Partial | Paired feedback in all layers, escaped-defect loop, audit, matrix, freeze, authenticated aggregate import and effort timers. Evidence-check output verifies script, patch and run hashes. | Independent holdout detections, evaluator sign-off, equivalent-quality time study including review and correction. |
| 7 • Partial | Two regression XML reports, V6 browser run, independent handwritten reference application checks and a local 10,000-record benchmark. | Real office app lifecycle, Windows, security, sustained load and witnessed human acceptance. |

No phase is marked accepted. The reference app received separate handwritten Unit, HTTP and browser checks. VATE scanned that project, generated and published three scripts using a controlled model contract fixture and correctly denied their execution. Its end-to-end generated workflow remains blocked.

## Release blockers and risk

1. Corporate execution isolation lacks IT approval. Keep custom, edited, independent and model-generated test execution disabled. The demo process harness is not a corporate sandbox.
2. No authorized internal endpoint, corporate application or authorized remote Git credential was available. An external evaluator must supply independently assessed aggregate results for all three layers. The generator never required access to the private catalog.
3. Windows, headed browser behavior, offline installation and office security assessment remain unverified. There is no basis for declaring zero unresolved high or critical defects. Operator identity is local, data protection depends on OS controls, and audit immutability does not withstand a privileged local writer.
4. Engineering gaps include limited static analysis, one case per scenario, partial environment diagnostics, no automatic model correction loop, incomplete legacy-to-V6 migration, and no enforced retention policy. The coverage metric counts requirement links, not semantic completeness.
5. No actual matched manual and AI-assisted productivity study was available. Timer functionality and model latency capture are implemented. A valid comparison needs real human sessions under matching acceptance criteria.

## Evidence index

Within the repository see verification/v6/README.md, evidence-check.txt, regression310.xml, regression312.xml, workflow310.json, workflow312.json and browser.txt. The detailed mapping is in docs/V6_MATRIX.md. Earlier prototype records are historical only. Linux headless checks used a separately provisioned Chromium executable from @sparticuz/chromium. The browser is not bundled. The test logs include upstream deprecation warnings.

The local benchmark used 25 requests per resource and 10,000 synthetic drafts. The matrix p95 changed from 699.98 ms to 71.75 ms after direct JSON responses and digest reuse. Project metadata p95 was 80.17 ms and list p95 was 8.55 ms in the repeat run. These host-specific measurements do not establish production latency.
