# Phase 0 Plan: Charter, Requirements, and Feasibility

## 1. Phase charter

**Purpose:** Establish whether and how to proceed with a from-scratch multimodal foundation model, and produce approved requirements, constraints, owners, and decision gates for subsequent phases.

**Phase:** 0 of the roadmap in [FOUNDATION_MODEL_DEVELOPMENT_PLAN.md](./FOUNDATION_MODEL_DEVELOPMENT_PLAN.md)

**Status:** In progress; see the [Phase 0 execution record](./PHASE_0_EXECUTION_RECORD.md) for confirmed inputs, blockers, and next actions.

**Primary outcome:** A decision-ready project charter and feasibility assessment. Phase 1 must not make architecture commitments until Phase 0 has defined the use cases, practical resource envelope, modality priorities, and risk constraints.

### In scope

- Clarify the intended product, users, use cases, deployment scope, and success criteria.
- Inventory available compute, people, funding, data sources, operational constraints, and approvals.
- Assess feasibility of a small prototype, an intermediate model, and the 3B–7B active-parameter target.
- Identify data-rights, privacy, safety, security, and embodied-AI constraints before any data ingestion or physical trials.
- Define owners, governance, stop conditions, and transition criteria for Phase 1.

### Out of scope

- Selecting or implementing a model architecture.
- Acquiring or ingesting training datasets.
- Starting a large training run or committing to a vendor/compute purchase.
- Claiming any model capability or benchmark result.
- Issuing physical actions or authorizing robot trials.

## 2. Phase principles

1. **Requirements before design:** resolve what the system is for before selecting model components.
2. **Evidence-based feasibility:** estimates must show assumptions, ranges, and uncertainty.
3. **No silent commitments:** unknowns are recorded with an owner, deadline, and impact.
4. **Rights before data:** identify sources and permitted use; do not copy, ingest, or process restricted data during this phase.
5. **Safety before embodiment:** simulator, hardware-in-the-loop, and physical-trial scopes are distinct approval levels.
6. **Capability honesty:** distinguish desired features from feasible first-release requirements.
7. **OpenAI usage patterns:** API goals should describe standard SDK/client usage with a custom base URL and credentials, while avoiding unsupported claims of full OpenAI service parity.
8. **Stage investment:** approve only the next phase’s work when its prerequisites are met; do not assume target-scale training is funded.

## 3. Entry criteria

Phase 0 has no technical prerequisites. At kickoff:

- Appoint a decision-making product/project owner.
- Identify who can approve budget, data use, compute purchases, security exceptions, and release risk.
- Establish where project records and decisions will be stored.
- Agree on a review cadence and how blockers are escalated.

If these owners cannot yet be named, list the roles as unassigned and treat approval-dependent work as blocked.

## 4. Workstreams

### Workstream A — Use cases, users, and product scope

**Objective:** Define the high-value jobs the system should perform and avoid an unbounded “all current model capabilities” scope.

**Activities**

- Identify primary user groups, accessibility and language needs, environments, and expected expertise.
- List candidate use cases across text/code, image, audio, video, tools, world modeling, and embodied interaction.
- For each use case, specify:
  - User goal and operating environment.
  - Inputs, expected outputs, and any tools or actions.
  - Error consequences and acceptable human oversight.
  - Frequency, interaction length, latency, throughput, and availability needs.
  - Whether the use case is required for the first release, later release, or explicitly out of scope.
- Rank use cases by user value, feasibility, safety risk, data readiness, and evaluation measurability.
- Define non-goals and prohibited or deferred use cases.
- Define whether the system is internal-only, private beta, public API, open-weight release, or some combination.

**Output:** `phase-0/use-cases-and-scope.md`

**Done when:** There is a ranked list of initial use cases, non-goals, users, deployment assumptions, and an identified owner for each acceptance criterion.

### Workstream B — Requirements and acceptance criteria

**Objective:** Convert product goals into testable requirements that inform Phase 1 and later evaluation.

**Activities**

- Create requirements for capability, context length, supported languages, latency, throughput, deployment, privacy, safety, availability, and cost.
- Separate requirements into:
  - Must-have for prototype.
  - Must-have for first usable release.
  - Longer-term research goals.
  - Explicitly deferred or excluded requirements.
- Define measurable thresholds or a method and owner for setting them when evidence is not yet available.
- Define what “OpenAI API-compatible” means for this project: preferred SDKs/languages, standard endpoint patterns, streaming, tools, multimodal payloads, and compatibility tolerance.
- Identify dependencies among requirements and flag contradictions (for example, latency versus context size or cost versus modality breadth).
- Define acceptance evidence for each capability, including when human evaluation is required.

**Output:** `phase-0/requirements-register.md`

**Done when:** Critical requirements have a priority, owner, verification method, and acceptance threshold or an explicitly tracked decision.

### Workstream C — Compute, infrastructure, and budget inventory

**Objective:** Determine whether a credible training and serving path exists at prototype, intermediate, and target scale.

**Inventory**

- Accelerator model/count, memory, interconnect topology/bandwidth, availability, and permitted utilization.
- CPU, RAM, local and shared storage, checkpoint bandwidth, networking, data transfer, and backup/retention.
- Cloud/on-prem constraints, account limits, procurement lead time, location/data residency, and security controls.
- Intended inference hardware, quantization allowance, target concurrency, and serving availability.
- Compute budget, accelerator-hours, cloud budget, power/cooling constraints, and staffing.
- Existing training frameworks, cluster scheduler, observability, secret management, and artifact registry.

**Estimate scenarios**

Estimate three distinct scenarios:

1. **Prototype:** smallest model and narrow task set that validates the from-scratch training and serving path.
2. **Intermediate:** scale sufficient to test key architecture, data mixture, and capability assumptions.
3. **Target:** proposed model in the 3B–7B active-parameter range with a justified modality scope.

For each scenario estimate:

- Parameter count, sequence/context assumptions, training tokens/examples per modality, and number of passes.
- Training FLOPs and accelerator-hours with method and uncertainty range.
- Peak memory, checkpoint size, checkpoint frequency, storage, data-loader throughput, and network requirements.
- Expected wall-clock range, failure/restart allowance, and cost estimate using current approved pricing or internal rates.
- Inference memory, expected throughput/latency range, concurrency assumptions, and serving cost.
- Staffing and specialized expertise required.

Use formulas and measured hardware benchmarks where available. A rough dense-transformer estimate may use `training FLOPs ≈ 6 × parameter_count × training_tokens` as an initial order-of-magnitude estimate, but must be adjusted for architecture, sequence length, attention implementation, multimodal compute, sparsity, optimizer, and utilization. State clearly that an estimate is not a vendor quote or a training result.

**Output:** `phase-0/compute-and-budget-assessment.md`

**Done when:** A reviewer can reproduce the assumptions and see a credible resource path, fallback, and approval threshold for each scenario.

### Workstream D — Data source readiness and rights triage

**Objective:** Find out whether suitable and usable data could exist without collecting or ingesting it yet.

**Activities**

- Make a high-level inventory of potential sources by modality, scale, owner, provenance, and access route.
- For each candidate, identify known license/permission, consent status, permitted purpose, geographic limits, retention, redistribution restrictions, and unresolved questions.
- Identify data coverage needs and likely gaps by language, domain, accessibility, and modality.
- Identify sensitive-data risks including personal information, biometrics, location, children’s data, proprietary data, and robotics logs.
- Identify evaluation-set availability and contamination risks separately from training data.
- Classify sources: potentially approved for review, unresolved, prohibited, or unavailable.
- Identify who can conduct formal legal/privacy review in Phase 2.

**Restrictions during Phase 0**

- Do not download, scrape, copy, upload, or ingest candidate datasets.
- Do not use data with unclear rights, consent, or permitted purpose.
- Do not put private examples or credentials in planning artifacts.
- Do not treat public availability as permission for model training or redistribution.

**Output:** `phase-0/data-readiness-and-rights-triage.md`

**Done when:** There is a source inventory and a path to formal approval for any source proposed for Phase 2; unresolved data availability is reflected in feasibility estimates.

### Workstream E — Safety, privacy, security, and responsible-use scoping

**Objective:** Identify risks early enough to constrain use cases, architecture, data, and deployment.

**Activities**

- Define user populations, misuse scenarios, high-impact contexts, and reliance risks.
- Identify privacy, retention, data residency, access, logging, deletion, and telemetry requirements.
- Identify security concerns for model weights, training pipelines, API credentials, tools, retrieval, and deployment.
- Establish preliminary safety boundaries for tools and physical action.
- For embodied AI, define whether Phase 0 assumes simulation-only, hardware-in-the-loop, or a future supervised physical program.
- Identify hazards requiring an independent controller, operator approval, emergency stop, or exclusion from scope.
- Identify regulatory, institutional, insurance, and geographic reviews that may be required.
- Define who owns risk acceptance and how incidents or concerns will be escalated.

**Output:** `phase-0/initial-risk-register.md`

**Done when:** Critical risks have an owner, initial mitigation direction, review gate, and stop/escalation trigger. This is an initial scoping exercise, not a safety certification.

### Workstream F — Team, governance, and dependencies

**Objective:** Make accountability and execution prerequisites visible.

**Activities**

- Assign accountable owners for product, architecture, data governance, training infrastructure, post-training/evaluation, API/serving, safety, embodiment (if applicable), and release approval.
- Identify team capacity and skill gaps in distributed training, multimodal data, post-training, inference serving, evaluation, privacy/security, and robotics.
- Identify procurement, access, compute, data-review, and legal dependencies.
- Define decision rights and approval thresholds for budget, data, high-risk experiments, physical trials, and release.
- Define issue/risk tracking and architecture decision record processes.
- Set a review cadence and escalation route.

**Output:** `phase-0/ownership-and-dependencies.md`

**Done when:** No critical deliverable or approval has an unknown owner without an explicit blocker.

## 5. Requirement intake template

Use one row per requirement. Do not leave empty cells for high-priority items; use `Unknown` plus owner and due date.

| Field | Description |
|---|---|
| ID | Stable requirement identifier |
| Requirement | Clear statement of needed behavior or constraint |
| Category | Product, model, data, API, safety, privacy, security, operations, or legal |
| Priority | Must for prototype / must for first release / later / excluded |
| User or stakeholder | Who needs it |
| Acceptance criterion | Observable pass/fail condition or process to set one |
| Verification method | Test, evaluation, audit, human review, or operational measurement |
| Owner | Accountable person/role |
| Dependencies | Other requirements or approvals |
| Status | Open / in progress / accepted / blocked / deferred |
| Assumptions and notes | Evidence, uncertainty, and rationale |

## 6. Project inputs to collect

Complete these with project owners. The values below are currently unspecified and must not be invented.

### Product and API

- Organization/project owner: `[name]`
- Primary use cases, ordered by priority: `[list]`
- Intended users and deployment settings: `[list]`
- First release scope and non-goals: `[list]`
- Supported languages/locales: `[list]`
- API deployment model: `[managed service / self-hosted / both]`
- OpenAI-compatible SDK languages and versions to test: `[list]`
- Required endpoints and interaction patterns: `[Chat Completions / Responses / tools / streaming / multimodal / other]`
- Authentication, tenancy, rate limits, privacy defaults, and retention: `[requirements]`
- Target context, latency, throughput, availability, and cost: `[targets]`

### Model and data

- Target active and total parameter range: `[range and accounting definition]`
- Prototype and intermediate model targets: `[targets]`
- Modality scope by release: `[text / image / audio / video / spatial-action]`
- Candidate data-source inventory and rights status: `[sources/status only; no ingestion in Phase 0]`
- Data governance, legal, privacy, and security contacts: `[owners]`
- Training and evaluation language/domain coverage: `[targets]`

### Infrastructure and governance

- Available accelerators and topology: `[hardware]`
- Storage, networking, cluster, and serving infrastructure: `[details]`
- Compute/budget envelope and approval limit: `[amount or accelerator-hours]`
- Staffing and skill availability: `[roles and capacity]`
- Deployment geography and data residency: `[requirements]`
- Embodiment platform and trial scope: `[none / simulation / HIL / supervised physical]`
- Decision approvers and release owner: `[names/roles]`
- Required external reviews: `[legal / privacy / security / institutional / regulatory]`

## 7. Feasibility assessment method

### 7.1 Capability-to-resource mapping

For each use case, record:

| Use case | Modalities | Model capability needed | Data readiness | Prototype evidence | Target-scale need | Main risks |
|---|---|---|---|---|---|---|
| `[use case]` | `[modalities]` | `[capability]` | `[status]` | `[test/eval]` | `[why scale may matter]` | `[risks]` |

Avoid assuming that increasing parameter count solves missing data, weak labels, poor interfaces, or unmeasurable requirements.

### 7.2 Scenario comparison

| Scenario | Model size | Included modalities | Training scope | Serving assumption | Estimated compute/cost | Evidence gained | Decision |
|---|---|---|---|---|---|---|---|
| Prototype | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | End-to-end correctness and bottlenecks | `[proceed/revise]` |
| Intermediate | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | Architecture/data scaling evidence | `[proceed/revise]` |
| Target | 3B–7B active parameters (proposed) | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | Intended product capabilities, subject to evaluation | `[fund/phase/reduce]` |

Each estimate must state: assumptions, confidence range, data volume, training-token/example mix, utilization assumptions, restart allowance, storage, inference load, and cost basis. Document what evidence could materially change the estimate.

### 7.3 Feasibility outcomes

At the end of Phase 0, select one outcome:

- **Proceed as scoped:** target is supported by credible compute, data, staffing, evaluation, and governance plans.
- **Proceed with reduced scope:** prototype or intermediate model is feasible; target-scale work waits for a new gate.
- **Proceed with conditions:** specific owners/actions and deadlines must be met before Phase 1 decisions or Phase 2 data review.
- **Pause:** a critical dependency (funding, rights review, compute, safety ownership) is unresolved.
- **Stop:** the use case, risk, resource requirements, or value proposition does not justify proceeding.

## 8. Risk and assumption register

Track risks and assumptions separately. A risk is a potential adverse event; an assumption is an unverified belief used in planning.

| ID | Type | Description | Likelihood / impact | Owner | Mitigation or validation | Trigger / due date | Status |
|---|---|---|---|---|---|---|---|
| R-01 | Risk | Target-scale training may exceed available compute/budget | `[TBD]` | `[owner]` | Costed scenarios and measured prototype throughput | Before Phase 1 sign-off | Open |
| R-02 | Risk | Rights-cleared data may be insufficient for one or more modalities | `[TBD]` | `[owner]` | Source inventory and formal Phase 2 review | Before any ingestion | Open |
| R-03 | Risk | API compatibility scope may exceed serving resources | `[TBD]` | `[owner]` | Prioritize endpoints and test client patterns | Before Phase 1 API contract | Open |
| R-04 | Risk | Embodied use cases may require safety/regulatory controls not yet staffed | `[TBD]` | `[owner]` | Define simulation-first scope and approval path | Before action-interface design | Open |
| A-01 | Assumption | A from-scratch prototype can run on available or approved hardware | `[confidence]` | `[owner]` | Inventory hardware and benchmark later | `[date]` | Unvalidated |

Add project-specific entries; do not treat these examples as confirmed findings.

## 9. Phase 0 deliverables

Create and review the following artifacts, using the repository’s chosen documentation layout:

1. `phase-0/project-charter.md` — purpose, scope, users, non-goals, governance.
2. `phase-0/use-cases-and-scope.md` — ranked use cases and release phasing.
3. `phase-0/requirements-register.md` — measurable requirements and ownership.
4. `phase-0/compute-and-budget-assessment.md` — resource scenarios and formulas.
5. `phase-0/data-readiness-and-rights-triage.md` — source inventory and unresolved rights questions; no raw data.
6. `phase-0/initial-risk-register.md` — safety, privacy, security, legal, operational risks.
7. `phase-0/ownership-and-dependencies.md` — responsible roles, access, approvals, and dependencies.
8. `phase-0/phase-0-decision-record.md` — outcome, conditions, stop criteria, and sign-off.

These are planned deliverables, not evidence that the underlying work has already been completed. Keep cost, capability, and schedule values clearly marked as estimates until measured or approved.

## 10. Phase 0 execution sequence

1. **Kickoff:** appoint decision owners; agree on recordkeeping, review cadence, and approval thresholds.
2. **Scope interviews:** gather user needs and candidate use cases; define non-goals.
3. **Requirements draft:** rank capabilities, constraints, and acceptance evidence.
4. **Resource inventory:** obtain written hardware, compute, budget, staffing, and serving assumptions.
5. **Data-rights triage:** inventory candidates and route uncertainties to the appropriate reviewer; do not ingest.
6. **Risk review:** assess privacy/security, tool use, world-model claims, and embodiment scope.
7. **Scenario analysis:** compare prototype/intermediate/target pathways with uncertainty ranges and fallbacks.
8. **Cross-functional review:** resolve conflicts and assign all critical open items.
9. **Go/no-go meeting:** select one feasibility outcome and record conditions, approvers, and next actions.
10. **Transition to Phase 1:** hand off approved requirements and constraints; track unresolved assumptions in the Phase 1 plan.

Parallelize stakeholder interviews and inventory gathering where possible. Delay irreversible choices until their dependencies are understood.

## 11. Phase 0 exit criteria

Phase 0 is complete only when each item is satisfied or has an explicit, approved exception:

- [ ] Product owner, technical owner, data/privacy owner, safety owner, and release approver are named.
- [ ] Primary use cases, users, non-goals, and first-release scope are documented and ranked.
- [ ] Critical requirements have owners and measurable acceptance criteria or a due-dated decision.
- [ ] Hardware, compute, storage, serving, budget, and staffing assumptions are documented.
- [ ] Prototype, intermediate, and target-scale scenarios have transparent estimates and uncertainty ranges.
- [ ] Data-source candidates are inventoried with rights questions; no unapproved data was ingested.
- [ ] Data, privacy, security, safety, and embodiment risks have owners and escalation triggers.
- [ ] OpenAI-compatible API expectations and target client patterns are recorded at a product-requirement level.
- [ ] Embodiment scope is explicitly none, simulation-only, hardware-in-the-loop, or potential supervised physical trial.
- [ ] Dependencies, approval gates, stop conditions, and fallback scope are documented.
- [ ] A feasibility outcome is selected and approved.
- [ ] Phase 1 entry information is available or unresolved items are accepted with owners and impact.

**Decision:** `Proceed / Proceed with conditions / Pause / Stop`

**Conditions / exceptions:** `[list with owner and due date]`

**Approvers and date:** `[names / roles / date]`

## 12. Stop and escalation conditions

Pause affected work and escalate if any of the following occurs:

- No accountable owner can approve project spend, data use, or safety risk.
- Data rights or permitted use cannot be established for a proposed source.
- Compute estimates exceed the approved envelope without an authorized fallback.
- Sensitive data, credentials, or restricted information appear in planning artifacts.
- The requested use case creates unacceptable safety, privacy, or legal risk without a viable mitigation.
- A physical-trial expectation appears without qualified safety ownership and approval.
- Critical requirements are mutually incompatible and no stakeholder accepts a trade-off.

Pausing one workstream does not authorize bypassing its gate by relabeling the activity.

## 13. Phase 0 work tracking template

Use the project issue tracker if available. Each item must have:

| Field | Value |
|---|---|
| Task ID / title | `[e.g. C2 — Inventory approved accelerator capacity]` |
| Owner | `[name/role]` |
| Dependency | `[task ID or none]` |
| Status | `Not started / In progress / Blocked / Done` |
| Evidence/artifact | `[path or link]` |
| Acceptance check | `[observable completion condition]` |
| Open question or risk | `[description or none]` |

Do not mark an item done based only on an informal discussion; link the recorded evidence or decision.

## 14. Decisions still requiring project input

The following are currently unspecified and should be resolved through Phase 0:

- What is the primary product goal and which user group should be served first?
- Which capabilities are mandatory for the first release versus long-term research?
- Where will training and inference run, and what compute/budget is available?
- Which languages, data sources, and evaluation domains are in scope?
- What deployment, privacy, data retention, and API authentication model is required?
- Which official OpenAI SDK languages/client versions should be tested for API compatibility?
- Is embodied AI intended for simulation only, a specific robot platform, or a later supervised program?
- Who has authority to approve data, compute spend, risk exceptions, and release?
- What is the target timeline and what staffing is committed?

Do not fill these with guesses in implementation. Record project-approved answers or named assumptions in the Phase 0 decision record.
