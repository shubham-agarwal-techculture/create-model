# Phased Development Plan: Multimodal Foundation Model

## 1. Purpose

This plan describes a staged path to build, evaluate, serve, and evolve a from-scratch multimodal foundation model in the few-billion-parameter range, with world-model and embodied-AI capabilities. The model is accessed through familiar OpenAI API usage patterns. This is a roadmap, not a claim that any phase has been completed.

The plan deliberately separates:

- **Stable product interfaces**: API contracts, model identifiers, safety boundaries, data governance, and release procedures.
- **Replaceable research components**: architectures, encoders, tokenizers, objectives, training recipes, alignment methods, and world-model implementations.
- **Evidence gates**: measurable results required before additional compute, data access, deployment, or physical trials are approved.

Research and implementation details will change over time. Do not treat this plan as a frozen technical design. Review it at each phase gate and at least quarterly; preserve prior decisions, results, and compatibility commitments when updating it.

## 2. Scope and planning assumptions

### In scope

- Train model weights from random initialization; do not silently initialize from a third-party foundation-model checkpoint.
- Target **3B–7B active parameters**, with the selected architecture’s active and total parameter counts explicitly reported. A smaller prototype is expected before target scale.
- Develop language, image, audio, video, spatial/action, tool-use, world-model, and embodied-AI capabilities in stages. A capability is not considered delivered until its evaluation gate passes.
- Deliver an HTTP API that supports familiar OpenAI SDK/client patterns by setting a custom base URL and credentials. Document the exact supported endpoints and differences.
- Build data, training, post-training, evaluation, deployment, safety, and operations processes as part of the system, not as afterthoughts.

### Planning assumptions to validate in Phase 0

- Compute, staffing, budget, target deployment environment, data rights, languages, and embodiment platforms are not yet specified.
- Target-scale training may be infeasible until a compute and data budget is approved. No phase should imply that model scale alone guarantees capability.
- Real hardware or robot access is optional. If unavailable, embodied development remains simulation-only and is labeled accordingly.
- Timeline estimates should be made after hardware, team size, data readiness, and acceptance thresholds are known. Use phase exit gates rather than calendar dates as the primary control.

## 3. Program principles

1. **Evidence before scale**: demonstrate correctness and measure throughput on small runs before committing to expensive training.
2. **Rights before ingestion**: do not acquire, ingest, or train on data without documented provenance and permitted use.
3. **Modularity with explicit contracts**: isolate modality encoders, shared backbone, action/world-model modules, serving, and safety enforcement behind typed, versioned interfaces.
4. **No capability by assertion**: distinguish implemented, experimentally measured, production-ready, and unsupported features.
5. **Safety is a release gate**: physical actions are bounded and checked outside the foundation model; simulation results do not prove real-world safety.
6. **Reproducibility**: version model code, data manifests, configuration, tokenizer, checkpoints, and evaluation sets/results.
7. **Backward compatibility**: evolve the OpenAI-compatible API and model behavior deliberately, with contract tests and versioned extensions.
8. **Research openness with promotion controls**: new research can be evaluated in isolated experiments; it reaches a release only after reproducibility, safety, quality, cost, and compatibility review.
9. **Human accountability**: named owners approve data use, high-cost compute, release decisions, and real-world trials.

## 4. Roles and decision ownership

Assign named owners before work begins. One person may own multiple roles on a small team, but each responsibility must be explicit.

| Role | Main accountability |
|---|---|
| Program / product owner | Use cases, priorities, budget, scope, user acceptance, and phase decisions |
| Model architecture lead | Parameter budget, model interfaces, architecture decisions, and research integration |
| Data governance lead | Provenance, rights, privacy, retention, access, and dataset approvals |
| Training infrastructure lead | Compute, distributed training, reliability, checkpointing, and cost observability |
| Post-training / evaluation lead | Instruction tuning, preference data, capability and regression evaluations |
| API / serving lead | OpenAI-compatible API, deployment, compatibility tests, uptime, and client documentation |
| Safety lead | Threat model, safety policies, embodied safety requirements, and release risk assessment |
| Embodiment lead (if applicable) | Simulator/platform integration, calibration, action interfaces, and supervised trials |
| Release approver | Formal go/no-go for pilot and production based on evidence and residual risk |

No single model metric or benchmark score substitutes for the release approver’s documented risk decision.

## 5. Phase overview and dependencies

| Phase | Name | Depends on | Primary outcome |
|---|---|---|---|
| 0 | Charter and feasibility | None | Approved requirements, resource envelope, and stop conditions |
| 1 | Architecture and system contracts | Phase 0 | Versioned model, data, action, and API contracts |
| 2 | Data governance and supply chain | Phase 0 | Approved data sources and auditable ingestion pipeline |
| 3 | Training/evaluation platform | Phases 0–1 | Reproducible, observable small-scale training platform |
| 4 | From-scratch vertical-slice prototype | Phases 1–3 | End-to-end tiny model training, checkpoint, and serving proof |
| 5 | Modality foundations | Phases 2–4 | Tested modality pipelines and initial representations |
| 6 | Multimodal foundation pretraining | Phases 2–5 | Target-scale base model or approved intermediate scale |
| 7 | Grounding and world model | Phases 5–6 | Measured temporal/action-conditioned prediction capabilities |
| 8 | Instruction tuning and alignment | Phase 6; selected Phase 7 features | Usable assistant behavior with safety and regression evidence |
| 9 | Embodied AI and action interfaces | Phases 1, 7, 8 | Simulator or controlled-platform behavior behind safety controls |
| 10 | OpenAI-compatible API and product serving | Phases 1, 4, 8 | Client-usable API, tested and documented |
| 11 | System evaluation and release readiness | Phases 7–10 | Independent evidence, risk decisions, and release candidate |
| 12 | Limited pilot and operations | Phase 11 | Monitored deployment and incident/rollback readiness |
| 13 | General availability or approved release | Phase 12 | Approved stable service or model release |
| Continuous | Research intake and model evolution | Any phase | Controlled experiments and compatible, evidence-based upgrades |

Some workstreams can progress in parallel, but target-scale training, deployment, and real-world trials remain gated on their relevant prerequisites.

## 6. Detailed phases

### Phase 0 — Charter, requirements, and feasibility

**Objective:** Decide what will be built, for whom, within what constraints, and whether the target scale is feasible.

**Work**

- Confirm target users, prioritized use cases, deployment settings, supported languages, latency/context targets, privacy requirements, and release intent.
- Inventory available accelerators, memory, interconnect, storage, network, serving hardware, and compute budget.
- Identify datasets and their licenses, consent status, permitted uses, retention limits, and geographic restrictions. Do not ingest data during discovery.
- Define embodied platforms and classify whether work is simulation-only, hardware-in-the-loop, or physical trials.
- Estimate model parameter count, training examples/tokens by modality, FLOPs, memory, storage, throughput, wall-clock time, inference cost, staffing, and major dependencies. Give assumptions and uncertainty ranges.
- Compare at least a practical prototype, an intermediate model, and the 3B–7B target. Define what capability each can realistically validate.
- Establish baseline threat model, high-level safety boundaries, and privacy/security requirements.
- Set project stop conditions, escalation path, change control, and approval thresholds for compute and data.

**Deliverables**

- Product/requirements brief with priorities and measurable acceptance criteria.
- Feasibility and resource estimate, including fallback scope.
- Initial risk register, stakeholder map, and decision log.
- Phase plan with named owners and approval gates.

**Exit gate**

- Product owner approves use cases and priorities.
- Technical lead demonstrates a resource-backed path or formally recommends a reduced target.
- Data and safety leads identify no unowned blocker to proceeding with architecture design.
- Budget, access, and approval authorities are named.

**Do not proceed if:** data use rights are unclear, target compute has no credible source, critical safety ownership is absent, or core requirements conflict.

### Phase 1 — Architecture, interfaces, and compatibility contract

**Objective:** Choose an architecture that can evolve without coupling the whole system to a single research choice.

**Work**

- Compare decoder-only/shared-backbone designs and modality-specific encoders/adapters; justify the selected baseline against data and compute constraints.
- Allocate parameters by module; state total and active parameters and the accounting method. Define dense or mixture-of-experts behavior if applicable.
- Define typed tensor/message contracts for text, images, audio, video, timestamps, spatial states, actions, tool calls, and uncertainty.
- Define how modality alignment, missing inputs, invalid frames, asynchronous streams, and variable-length inputs are represented.
- Define world-model inputs/outputs, state representation, action conditioning, rollout horizon, prediction target, and uncertainty output.
- Define model-serving separation: inference backend, request normalization, API protocol adapter, policy/safety checks, and platform-specific adapters.
- Specify OpenAI-compatible contract: base URL, credentials, model identifiers, required endpoints (`/v1/models`, `/v1/chat/completions`, `/v1/responses`), streaming semantics, and optional capability endpoints. Mark extensions and unsupported endpoints explicitly.
- Define stable API behavior independently of internal architecture. Add versioning rules for extensions and deprecation.
- Create architecture decision records (ADRs), diagrams, interface schemas, and tensor-shape examples.

**Deliverables**

- Architecture and parameter-budget ADR.
- Versioned modality, action, tool, and API schemas.
- API compatibility matrix draft and error/streaming conventions.
- Security boundaries and trust-boundary diagram.

**Exit gate**

- Each critical module has an owner, an interface, and a test strategy.
- Architecture fits Phase 0 resource assumptions or updated estimates are approved.
- OpenAI client usage can be described without requiring a proprietary SDK for supported endpoints.
- Safety controller and model-action boundary are explicit.

### Phase 2 — Data governance, acquisition approvals, and pipeline

**Objective:** Establish lawful, traceable, privacy-conscious datasets and repeatable processing before training.

**Work**

- Create source inventory with source owner, provenance, license/permission, consent status, allowed purpose, geographic limits, retention, and redistribution restrictions.
- Review copyright, privacy, sensitive data, biometrics, and personal information risks. Define access controls, retention, deletion, and audit process.
- Design immutable dataset manifests, versioning, lineage, train/validation/test splits, and contamination/leakage checks.
- Build ingestion, format validation, deduplication, quality filtering, sampling, annotation, and redaction workflows.
- Define modality-specific quality checks: image integrity/resolution, audio decoding and alignment, video timestamp integrity, spatial/action units/calibration, and text language/encoding.
- Define human review and escalation for ambiguous rights, unsafe content, quality issues, and sensitive data. Automated filtering is not the sole safeguard.
- Establish least-privilege storage, encrypted transfer, secret handling, and privacy-aware logs.
- Approve separate evaluation data sources and ensure no training leakage.

**Deliverables**

- Approved data-source register and dataset cards.
- Reproducible data pipeline and manifests.
- Data quality, privacy, deletion, and access-control tests.
- Evaluation-set separation and contamination plan.

**Exit gate**

- Every training source has an approved permitted-use record.
- A sample dataset can be regenerated from a pinned manifest.
- Deletion and access review procedures are tested.
- Evaluation holdouts are isolated and their use restrictions are documented.

**Do not proceed if:** rights, consent, retention, or sensitive-data handling is unresolved for any source.

### Phase 3 — Training and evaluation platform

**Objective:** Build trustworthy training infrastructure before model scale makes failures expensive.

**Work**

- Pin dependencies and record licenses; establish secure build and artifact provenance.
- Implement experiment configuration validation, seed management, run tracking, and model/data/config version binding.
- Implement distributed training primitives appropriate to selected hardware, precision, parallelism, optimizer, scheduling, and checkpointing.
- Add resumable training, integrity checks, checkpoint retention, worker-failure recovery, and controlled artifact access.
- Instrument throughput, accelerator utilization, memory, data-loader health, numerical stability, storage, network, and cost.
- Implement a clean evaluation runner with immutable test sets, metric versioning, structured results, and failure-case capture.
- Add small tests for tokenization, data masks, tensor shapes, loss values, gradient flow, checkpoint save/reload, and deterministic behavior.
- Establish compute quotas, approval workflow, alerting, and automated stop conditions for runaway or unhealthy jobs.

**Deliverables**

- Reproducible training/evaluation templates.
- Monitoring dashboards and runbooks.
- Checkpoint and artifact lifecycle policy.
- Smoke tests and fault-recovery test results.

**Exit gate**

- Repeated small runs reproduce expected behavior within defined numerical tolerances.
- Training can resume from a checkpoint and pass integrity checks.
- Metrics and costs are visible per run.
- A deliberately failed worker or data input is surfaced rather than silently ignored.

### Phase 4 — From-scratch vertical-slice prototype

**Objective:** Prove the complete technical path on a tiny model and public or otherwise approved sample data.

**Work**

- Implement tokenizer and minimal backbone with random initialization.
- Run one forward/backward pass for text, then add a small approved modality sample using the Phase 1 contracts.
- Train a tiny model far enough to demonstrate learning on a narrow, measurable task; do not imply general capability.
- Save, load, and serve a checkpoint through the API adapter.
- Verify one standard OpenAI SDK request, one streaming request, and one error response against the prototype API.
- Validate resource accounting and compare observed throughput/memory with estimates.
- Record limitations and identify bottlenecks before any scale-up.

**Deliverables**

- Small runnable configuration and sample-data instructions.
- Prototype checkpoint or reproducible recipe, source code, and experiment record.
- API contract test results and client examples.
- Updated scale estimates based on measured hardware performance.

**Exit gate**

- End-to-end training, checkpoint reload, inference, and API serving work from documented instructions.
- Core tests pass and model initialization is verified as from scratch.
- No unsupported API feature is silently accepted as successful.
- Product and technical owners approve the next scale experiment.

### Phase 5 — Modality foundations and representation validation

**Objective:** Validate each modality pipeline independently before large-scale joint pretraining.

**Work**

- Implement and evaluate text/code tokenization and multilingual coverage.
- Implement image, audio, video, and spatial/action encoders or representations selected in Phase 1.
- Verify timestamp alignment, modality markers, masks, padding, truncation, and mixed-modality batching.
- Train modality modules from scratch where required by the from-scratch scope; document any external non-model infrastructure separately.
- Build small, licensed benchmark slices for modality-specific learning and data quality.
- Compare representation choices on task quality, memory, throughput, alignment, and serving latency.
- Evaluate each modality’s out-of-distribution behavior and missing/noisy input handling.

**Deliverables**

- Versioned modality modules and data transforms.
- Representation decision records and small-scale measurements.
- Modality quality dashboards and regression tests.

**Exit gate**

- Each in-scope modality has a reproducible data-to-model path and measurable baseline.
- Alignment and masking tests pass for mixed inputs.
- Resource estimates are updated and approved for joint pretraining.
- Unsupported modalities are explicitly deferred rather than represented as available.

### Phase 6 — Multimodal foundation pretraining and scale-up

**Objective:** Train the base model in controlled scale steps, progressing only when measurements justify each increase.

**Work**

- Establish curriculum and data-mixture weights with explicit sampling rationale and per-modality token/example counts.
- Begin with an intermediate scale; monitor loss curves, modality balance, gradient health, data quality, throughput, and cost.
- Use a scaling experiment to compare validated model sizes and data mixtures; do not extrapolate without recording uncertainty.
- Train the target 3B–7B active-parameter model only after compute, data, and staffing gates pass.
- Evaluate checkpoints on held-out capability, robustness, contamination, and regression suites at pre-agreed intervals.
- Preserve optimizer state/checkpoints and all source manifest/configuration references necessary for resumption or audit.
- Stop or roll back on data-rights issue, instability, severe modality regression, unexplained metric anomalies, or budget breach.

**Deliverables**

- Base-model checkpoints and exact training manifests.
- Training run reports, resource/cost measurements, and loss/evaluation curves.
- Model/data cards and known-limitations register.
- Scale-up decision and residual risk record.

**Exit gate**

- Training completes to approved criteria with reproducible artifacts.
- Evaluations demonstrate progress over baselines on intended capabilities without unacceptable regressions.
- Parameter counts and compute claims are independently checked.
- A checkpoint is selected for grounding and post-training; it is not yet a production-ready assistant.

### Phase 7 — Cross-modal grounding and world-model development

**Objective:** Add and measure temporal, spatial, and action-conditioned prediction, avoiding unsupported claims of causal or physical understanding.

**Work**

- Train alignment/grounding on approved paired and interleaved data with timestamps, objects, events, and spatial labels where valid.
- Implement selected world-model approach: next-state/observation prediction, latent dynamics, or another documented method.
- Train action-conditioned transitions and multi-step prediction using data with reliable action/state provenance.
- Define uncertainty outputs and evaluate calibration, rollout degradation, rare events, and out-of-distribution states.
- Compare open-loop prediction, closed-loop replanning, and observation refresh; establish supported horizons.
- Use simulator datasets where appropriate and separately label synthetic/simulated versus real observations.
- Test counterfactual claims only when the dataset and design support valid interventions; otherwise do not claim causal prediction.

**Deliverables**

- Versioned world-model module and training recipe.
- One-step and multi-step evaluation suite.
- Uncertainty and failure analysis.
- Capability statement specifying supported horizons and conditions.

**Exit gate**

- Predictions beat documented baselines on defined holdouts.
- Uncertainty and failure modes are reported, not hidden by aggregate scores.
- Multi-step error and action-conditioning limits are quantified.
- No causal or real-world claims exceed the evidence.

### Phase 8 — Instruction tuning, post-training, and alignment

**Objective:** Turn the selected base checkpoint into a useful assistant while preserving capability and safety.

**Work**

- Create supervised instruction data across supported text and multimodal tasks, with source and quality review.
- Add tool calling and structured outputs using typed schemas, strict validation, and explicit observation of tool results.
- Select preference optimization or other alignment methods based on documented data, objective, compute, and evaluation.
- Add refusal, uncertainty, privacy, prompt-injection, and safety training appropriate to stated use cases.
- Tune voice/streaming behavior only if included in the capability scope.
- Keep high-risk physical actions outside free-form language execution; action requests go through the separate bounded action interface.
- Evaluate over-refusal, under-refusal, factuality, tool errors, reward hacking, multilingual performance, and base-capability regressions.

**Deliverables**

- Versioned post-training datasets and recipes.
- Candidate instruction/alignment checkpoints.
- Safety and regression evaluation reports.
- Model card draft and behavior specification.

**Exit gate**

- Post-training improves intended tasks against the base checkpoint and baselines.
- Safety and capability regressions are within approved thresholds.
- Tool/action schema validation and refusal/abstention behavior pass focused tests.
- Preference-data provenance and label quality are documented.

### Phase 9 — Embodied AI and action integration

**Objective:** Evaluate perception-to-action behavior under controlled, platform-specific boundaries.

**Work**

- Begin with a simulator and define platform-specific state/action schema, coordinate frames, units, calibration, rate limits, and valid ranges.
- Keep a separate safety controller between model proposals and actuators; implement emergency stop, timeout, stale-state rejection, and operator override.
- Test failure cases: sensor loss, delayed observations, malformed outputs, out-of-range action, network interruption, collision constraints, and unexpected environment changes.
- Progress through simulation, hardware-in-the-loop, and only then supervised low-risk physical trials when separately authorized.
- Record interventions, constraint violations, task success, recovery, reproducibility across seeds, and sim-to-real gap where measured.
- Require qualified human supervision and applicable institutional/legal review for physical tests.

**Deliverables**

- Simulator and/or platform adapter with typed API and test suite.
- Hazard analysis, safety-controller evidence, and operations checklist.
- Trial protocol and incident/rollback procedure.
- Honest simulation-versus-real capability description.

**Exit gate**

- All action outputs are independently validated before execution.
- Safety controller and emergency stop tests pass.
- Physical trials, if any, have explicit approval and supervision.
- No unsupervised high-consequence control is enabled.

### Phase 10 — OpenAI-compatible API and serving system

**Objective:** Make supported model capabilities accessible through familiar OpenAI API patterns and production-grade serving controls.

**Work**

- Implement a stable HTTP API adapter with model listing, Chat Completions, and Responses support as selected in Phase 1. Add embeddings/audio/image/realtime endpoints only when the corresponding feature is delivered and tested.
- Support standard OpenAI SDK/client configuration with a custom base URL and credentials; do not require a proprietary client for supported operations.
- Implement and test non-streaming and Server-Sent Events streaming, finish reasons, tool calls, usage reporting, cancellation, and errors.
- Define multimodal payload support for each endpoint. Keep spatial/action/video extensions explicitly versioned and documented.
- Implement authentication, authorization, rate limits, input size limits, timeouts, concurrency controls, safe error responses, and secret-safe logs.
- Separate serving protocol from model backend so architecture changes do not break the public API.
- Add OpenAPI specification, SDK and curl examples, compatibility matrix, versioning/deprecation policy, and runbooks.
- Load-test latency, throughput, memory, cost, backpressure, and failure recovery. Do not log raw user multimodal content by default.

**Deliverables**

- API implementation, OpenAPI spec, examples, compatibility matrix, and deployment configuration.
- Contract tests against chosen official OpenAI SDK versions and protocol fixtures.
- SLOs, dashboards, security controls, and operational runbook.

**Exit gate**

- Every claimed endpoint and behavior passes contract tests.
- Standard client usage works by changing base URL and credentials only, apart from the model identifier where required.
- Unsupported parameters/endpoints return clear documented errors.
- Streaming, cancellation, authentication, rate limiting, and overload behavior are verified.

### Phase 11 — System evaluation and release readiness

**Objective:** Independently assess quality, safety, robustness, operational readiness, and known limitations.

**Work**

- Freeze the release candidate, data/model/config identifiers, and evaluation plan.
- Run capability, fairness, robustness, privacy, security, API compatibility, cost, and load evaluations.
- Perform red-team testing for prompt injection, tool abuse, information leakage, unsafe action proposals, and overreliance.
- Use human evaluation for capabilities not adequately captured by automated metrics.
- Report aggregate results and representative failure cases with confidence intervals/sample counts where appropriate.
- Review third-party licenses, notices, data redistribution rules, model card, API docs, and deployment controls.
- Record residual risk and mitigations; establish public/internal limitations and support escalation.

**Deliverables**

- Release evaluation report and risk assessment.
- Model card, data documentation, API compatibility matrix, and release notes.
- Signed release decision with unresolved risks and approvers.

**Exit gate**

- All pre-registered critical thresholds pass or receive an explicit approved exception.
- No unresolved critical security, privacy, data-rights, or physical-safety issue remains.
- Rollback, incident response, and monitoring are operationally tested.
- Release approver authorizes a limited pilot.

### Phase 12 — Limited pilot and operational learning

**Objective:** Validate the system with a restricted audience and realistic load while maintaining rollback capability.

**Work**

- Limit users, rate, modalities, tool access, and/or use cases according to residual risk.
- Monitor privacy-preserving telemetry, latency, failures, cost, abuse, user reports, and safety incidents.
- Collect structured feedback without retaining raw inputs unless explicitly permitted and necessary.
- Triage incidents, reproduce bugs, and separate model issues from data, API, and infrastructure issues.
- Compare pilot evidence with release assumptions; retrain or adjust only through versioned changes and regression tests.
- Maintain rollback to the prior candidate and communicate material limitations.

**Deliverables**

- Pilot operating report and incident log.
- Updated risk register, SLO review, and prioritized fixes.
- Recommendation to expand, continue, or stop.

**Exit gate**

- Pilot meets reliability and safety targets over an agreed observation window.
- Incidents and user reports are resolved or accepted with documented mitigation.
- Expansion has an explicit new approval; pilot success does not automatically authorize unrestricted use.

### Phase 13 — General availability, publication, or approved release

**Objective:** Expand only to the release scope approved by governance and operational evidence.

**Work**

- Publish or deploy immutable artifacts and checksums, model/API versions, documentation, support ownership, and known limitations.
- Communicate endpoint support and behavioral differences clearly; do not imply full OpenAI service parity.
- Monitor SLOs, cost, safety reports, model drift, and dependency/data policy changes.
- Maintain a documented vulnerability and incident response process.
- Define deprecation, migration, and end-of-life policies for model versions and API extensions.
- Schedule periodic re-evaluation and retraining decisions.

**Deliverables**

- Approved release, release notes, model card, API documentation, and operations plan.
- Monitoring, support, incident, and rollback ownership.
- Version lifecycle and deprecation schedule.

**Exit gate**

- Ongoing operation has funded ownership, tested recovery, and a route to report problems.
- Public claims match verified capability and compatibility evidence.

## 7. Continuous research intake and extensibility process

Future research may change architectures, training objectives, datasets, inference methods, safety techniques, and serving patterns. Incorporate it through a repeatable process rather than ad hoc changes to a production model.

### 7.1 Research intake

For each proposed change, create a short research proposal containing:

- Research claim and source/date; distinguish peer-reviewed, preprint, internal, and anecdotal evidence.
- Target capability and why it matters to project requirements.
- Proposed component/interface affected and whether the change is reversible.
- Required data rights, compute, dependencies, hardware, and staff.
- Expected quality, latency, memory, cost, safety, and compatibility impact.
- Baselines, metrics, experiment design, and a clear falsification criterion.
- Risks, failure modes, and fallback plan.

Do not treat publication or benchmark prominence as proof that a method will improve this model.

### 7.2 Experiment lanes

Maintain three controlled lanes:

1. **Exploration:** isolated, low-cost experiments; no production data or physical actions unless separately approved.
2. **Candidate:** reproducible comparison against the current baseline using frozen data/configs and pre-registered metrics.
3. **Release:** only after evaluation, safety, cost, API, and governance gates; promoted with a new immutable version.

Research code should not enter the serving path until interfaces, failure modes, dependency/security review, and test coverage are acceptable.

### 7.3 Promotion criteria

A research change can be promoted only when:

- The experiment can be reproduced from versioned code, data manifest, configuration, and checkpoint.
- It improves a predeclared target metric or produces a justified tradeoff approved by the owner.
- It does not violate critical safety, privacy, rights, fairness, or reliability constraints.
- It passes regression suites across modalities, supported API endpoints, tool use, and serving behavior affected by the change.
- Its compute/inference cost, memory, latency, and operational burden fit approved budgets.
- Model/API documentation, model card, compatibility matrix, and rollback procedures are updated.
- The responsible owners approve promotion and record known limitations.

If evidence is inconclusive, retain the experiment as research; do not silently replace the release baseline.

### 7.4 Architecture for change

- Keep modality adapters, world-model heads, action adapters, retrieval/memory services, and API protocol handling modular behind versioned interfaces.
- Preserve a stable API layer while permitting internal model upgrades. Use explicit API extensions for capabilities that do not map cleanly to standard OpenAI request shapes.
- Version tokenizers, schemas, model weights, training recipes, data manifests, and serving adapters independently where compatible.
- Maintain an evaluation harness that can compare old and new checkpoints on the same frozen suite.
- Keep a current stable release and a separate candidate channel; support rollback and, where possible, side-by-side shadow evaluation.
- Use migrations for incompatible representation changes; do not reinterpret old checkpoints or logs with new schemas silently.

### 7.5 Review cadence

- Review new research opportunities during a regular technical review (monthly or quarterly, based on team capacity).
- Reassess assumptions, compute availability, data rights, threat model, and API/client expectations at every phase gate.
- Trigger an out-of-cycle review after a serious incident, material legal/policy change, major vulnerability, or evidence that core capability claims are invalid.
- Record decisions, rejected alternatives, and revisit conditions in ADRs.

## 8. Cross-cutting workstreams

These are continuous and must not be postponed until the final release.

### Data and governance

- Maintain provenance and rights records as datasets evolve.
- Enforce retention/deletion and least privilege.
- Keep validation/test data separate and audit contamination risk.
- Track coverage gaps and limitations by modality, language, and relevant user context.

### Safety, privacy, and security

- Maintain threat model, privacy review, safety case, and incident-response playbook.
- Secure model weights, API keys, training credentials, and logs.
- Test prompt injection and tool/action boundaries after meaningful model or serving changes.
- Treat embodied actions as safety-critical; the model is not a trusted actuator controller.

### Quality and reproducibility

- Use versioned experiment tracking, immutable artifacts, test fixtures, and CI for code/interface checks.
- Maintain separate tests for unit correctness, training smoke tests, capability evaluation, API contracts, security, and load behavior.
- Do not conflate CI success with model capability validation.

### API and operations

- Keep SDK examples and API contract tests current with the compatibility matrix.
- Publish supported endpoint/parameter behavior and explicit differences from OpenAI-hosted systems.
- Avoid raw user-input logging by default; document any opt-in diagnostic collection.
- Track SLOs, cost per request, error rates, queueing, and rollback readiness.

## 9. Program-level decision gates

At each major gate, the decision record must include:

- What was built and which exact versions were used.
- Tests and evaluations run, sample sizes, baselines, and measured outcomes.
- Resource use and forecast variance.
- Data/rights and safety status.
- Unresolved failures and their severity.
- Whether to proceed, repeat, reduce scope, pause, or stop.
- Named approvers and date.

**Automatic pause triggers** include: uncertain data rights; unexpected sensitive-data exposure; critical security vulnerability; repeated training instability; unexplained metric or data shifts; material budget breach; action-boundary bypass; safety incident; or API compatibility regression affecting supported clients.

## 10. Initial milestone order

The first implementation sequence should be:

1. Complete Phase 0 inputs and feasibility estimates.
2. Approve Phase 1 architecture, modality scope, and OpenAI-compatible API contract.
3. Approve initial datasets and build governance pipeline in Phase 2.
4. Build training and evaluation foundations in Phase 3.
5. Complete a from-scratch tiny vertical slice in Phase 4.
6. Use measured prototype results to revise target-scale compute, timeline, and staffing.
7. Validate modality foundations before joint pretraining.
8. Scale pretraining only after data, compute, quality, and safety gates pass.
9. Add world-model and embodied features as separately measured capabilities.
10. Complete post-training, API contract tests, system evaluation, and limited pilot before broader release.

Do not skip the prototype and evidence gates because the long-term target is a larger model.

## 11. Completion criteria

The program is complete for a particular release only when:

- The specific model and release scope are identified by immutable version.
- Training and post-training claims are supported by traceable artifacts and records.
- Data sources and permitted use are documented.
- Capability and safety evaluations are completed against declared thresholds.
- OpenAI-compatible behavior is proven for the endpoints and clients claimed as supported.
- Unsupported features and known limitations are clear to users.
- Deployment, monitoring, incident response, and rollback have named owners.
- Future improvements can be evaluated and promoted without silently changing API contracts, data use, or safety boundaries.
