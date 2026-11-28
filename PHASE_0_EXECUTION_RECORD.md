# Phase 0 Execution Record

## Status

**Overall:** In progress — blocked on project inputs required for a credible feasibility decision.

**Current recommendation:** Continue requirements and feasibility planning only. Do not approve target-scale training, acquire or ingest data, commit compute spend, or authorize physical trials based on this record.

**Last updated:** 2026-11-28

**Related documents**

- [Phase 0 plan](./PHASE_0_CHARTER_AND_FEASIBILITY_PLAN.md)
- [Overall development roadmap](./FOUNDATION_MODEL_DEVELOPMENT_PLAN.md)
- [Phase 1 plan](./PHASE_1_ARCHITECTURE_AND_CONTRACTS_PLAN.md)

This record captures the facts currently provided by the project owner. It does not claim that feasibility analysis, legal review, data approval, or a release decision has been completed.

## 1. Confirmed project intent

| Topic | Current understanding | Status |
|---|---|---|
| Project goal | Build a new multimodal foundation model from scratch, including pretraining and post-training | Confirmed as intent |
| Model scale | Few-billion-parameter target; the project documents use 3B–7B active parameters as the planning range | Target only; not yet feasibility-approved |
| Modalities and capabilities | Multimodal, with world-model and embodied-AI goals; exact first-release scope is not chosen | Broad goal confirmed; prioritization open |
| API access | Users should access the model using familiar OpenAI API patterns | Confirmed as product requirement |
| Initial API detail | Official SDK-compatible use is desired; specific SDK languages, endpoint requirements, and deployment details are unknown | Partially specified |
| Embodiment | Simulation-only is the current planning baseline; no physical platform or trial has been specified | Provisional scope |
| Primary users/use cases | Not provided | Blocked |
| Compute and budget | Not provided | Blocked |
| Training data | No sources, licenses, consent status, or data inventory provided | Blocked |
| Owners and schedule | Not provided | Blocked |

The broad capability goal is not a commitment that all modalities or embodied features will be included in the first usable release. Phase 0 must prioritize them before architecture and cost are locked.

## 2. Provisional charter

### Objective

Assess whether a from-scratch, few-billion-parameter multimodal model with world-model capabilities can be built and served within the project’s actual compute, data, staffing, safety, and budget constraints.

### Candidate first-release boundary

Not yet approved. The project owner has stated a broad multimodal goal but has not selected which capabilities are mandatory for the first release. Text, image, audio, video, tools, world-model prediction, and simulator interaction must be ranked before estimating the first-release training mixture and acceptance criteria.

### API product requirement

The API should follow familiar OpenAI SDK/client patterns, with a configurable service base URL and credentials. The initial compatibility targets (SDK language/version, required endpoints, streaming, tools, and multimodal inputs) remain to be confirmed. No claim of full OpenAI service parity is made.

### Embodied-AI boundary

Use simulation as the planning baseline. Physical platforms, hardware-in-the-loop tests, and real-world trials are not authorized or planned by this record. Any future physical trial requires a separate hazard review, qualified ownership, explicit approval, an independent safety controller, and supervised test protocol.

## 3. Current requirements register

| ID | Requirement or decision | Priority/status | Verification or next step |
|---|---|---|---|
| P0-01 | Model weights are trained from random initialization; no third-party foundation-model checkpoint is silently used | Core constraint | Preserve as a requirement in Phase 1 architecture and training plans |
| P0-02 | Target scale is in the few-billion range, currently expressed as 3B–7B active parameters | Target; feasibility unverified | Define parameter accounting and resource estimate after compute inputs arrive |
| P0-03 | System is multimodal and intended to include world-model and embodied-AI capability | Broad goal; release scope unranked | Prioritize use cases and modalities; define measurable capability tests |
| P0-04 | Users access supported model operations with OpenAI-compatible API usage patterns | Must-have product direction | Select SDKs/endpoints and compatibility tests |
| P0-05 | Initial embodied-AI work is simulation-only unless separately reviewed and approved | Provisional safety boundary | Confirm simulator/task scope; do not initiate physical trials |
| P0-06 | Training data must have documented rights and permitted use | Must-have governance constraint | Inventory sources; no acquisition or ingestion approved in Phase 0 |
| P0-07 | Compute, budget, staffing, and timeline must be estimated before target-scale commitment | Blocking requirement | Collect hardware, cost limits, team capacity, and schedule |
| P0-08 | Every claimed capability must have an evaluation method and acceptance threshold | Must-have release discipline | Define thresholds after use cases are prioritized |

## 4. Feasibility findings

### Target scale

**Finding:** Not currently assessable. Accelerator type/count, memory, interconnect, availability, training budget, storage, and staffing are unknown. No honest training-time, cost, or feasibility estimate can be made from parameter count alone.

**Decision:** The 3B–7B range remains a target, not an approved training commitment. A feasibility estimate requires at least:

- Hardware/cluster inventory and expected utilization.
- Target modality scope, training token/example estimates, context/sequence assumptions, and training schedule.
- Storage, checkpointing, data throughput, and restart allowance.
- Budget or accelerator-hour ceiling and current cost basis.
- Expected inference deployment hardware, traffic, latency, and concurrency.
- Named training and operations owners.

### Prototype

**Finding:** A from-scratch prototype is a sensible early milestone, but its hardware feasibility is also unverified because no compute has been reported.

**Next step:** Define a small correctness-focused model and narrow task after hardware is known. The prototype should validate initialization, data flow, training, checkpoint save/reload, and basic serving—not claim broad foundation-model capability.

### Scenario table

| Scenario | Current scope | Feasibility | Missing evidence |
|---|---|---|---|
| Prototype | Tiny from-scratch model, narrow task, sample data, basic serving path | Unknown | Hardware access, approved sample data, owner, test task |
| Intermediate | Scale test for selected architecture and modality/data mixture | Unknown | Prototype measurements, data volume/rights, compute budget |
| Target | 3B–7B active parameters and prioritized multimodal capabilities | Unknown; not approved | Compute, data, cost, team, serving target, acceptance criteria |

### Estimation method for the next assessment

Record scenario inputs explicitly and use measured platform throughput where possible. A rough dense-transformer training FLOP estimate may begin with:

`training FLOPs ≈ 6 × parameter_count × training_tokens`

This is only an order-of-magnitude starting point. It must be adjusted for architecture, sequence length, attention implementation, modality encoders, sparse routing, utilization, optimizer, checkpointing, and repeated or discarded work. The estimate must show assumptions and a range; it is not a vendor quote or a measured training result.

## 5. Data and rights status

**Approved training data sources:** None identified in the information provided.

**Data acquisition/ingestion authorization:** None granted by this record.

Before any source is used, Phase 2 must record its owner, provenance, license/permission, consent status where relevant, permitted purpose, geographic limits, retention/deletion rules, and redistribution restrictions. Public accessibility alone is not evidence of permission to train or redistribute.

**Required next actions**

1. List candidate sources by modality without transferring raw data.
2. Identify legal/privacy review owners and unresolved rights questions.
3. Identify separate evaluation data and contamination risks.
4. Do not acquire or ingest a source until its permitted use is reviewed and approved.

## 6. Risk and blocker register

| ID | Risk/blocker | Severity | Owner | Mitigation / resolution | Status |
|---|---|---|---|---|---|
| B-01 | No primary use cases or first-release priorities | High | Unassigned product owner | Rank use cases and modality scope | Open |
| B-02 | No compute, budget, or hardware information | Critical for feasibility | Unassigned technical/finance owner | Provide cluster inventory and spend ceiling | Open |
| B-03 | No candidate data inventory or rights status | Critical before data work | Unassigned data governance owner | Identify candidate sources and legal/privacy reviewers | Open |
| B-04 | No named decision approvers or technical owners | High | Project sponsor | Assign owners for product, architecture, data, training, serving, safety, and release | Open |
| B-05 | OpenAI-compatible API scope is not specific enough to estimate | Medium | Unassigned API/serving owner | Select client SDKs, endpoints, streaming/tool needs, and deployment model | Open |
| B-06 | World-model and embodied scope is broad and lacks measurable tasks | High | Product and safety owners | Select simulation tasks, state/action boundaries, metrics, and non-goals | Open |
| R-01 | Target-scale data/compute cost may exceed available resources | High | Technical lead | Produce scenario estimates and prototype fallback before spend approval | Open |
| R-02 | Rights-cleared data may not cover desired modalities or languages | High | Data governance lead | Conduct source and coverage triage; revise modality scope if necessary | Open |
| R-03 | API expectations may be mistaken for full OpenAI hosted-service parity | Medium | Product/API owner | Publish a tested endpoint/SDK compatibility matrix | Open |
| R-04 | Simulation results may be overgeneralized to physical competence | High | Safety/embodiment owner | Label simulation results; require independent physical-trial approval | Open |

Severity is a preliminary planning classification, not a completed risk assessment. Owners remain unassigned until the project names them.

## 7. Workstream status

| Workstream | Status | What is complete | What remains |
|---|---|---|---|
| Use cases and product scope | Blocked | Broad project intent recorded | User groups, use cases, priorities, first-release scope, non-goals |
| Requirements and acceptance criteria | In progress | Initial constraints recorded above | Thresholds, verification owners, deployment/service requirements |
| Compute and budget | Blocked | Estimation approach documented | Hardware, budget, storage, serving, staffing, scenario estimates |
| Data-rights triage | Blocked | No approved sources asserted | Candidate inventory, rights/consent review path, evaluation data plan |
| Safety/privacy/security | In progress | Simulation-only provisional boundary recorded | Named owners, threat/privacy review, risk acceptance authority |
| Team/governance | Blocked | Required roles identified by the Phase 0 plan | Names, decision rights, capacity, timeline, approval thresholds |

## 8. Required project-owner inputs

Phase 0 cannot reach a go/no-go decision until the following are answered or formally accepted as unresolved assumptions:

1. **Users/use cases:** Who is the first intended user, and what are the top two or three tasks?
2. **First release:** Which modalities and capabilities are required initially, and which can wait?
3. **Compute/budget:** What hardware is available or approved, and what is the spend or accelerator-hour limit?
4. **Data:** What candidate sources exist, and who can approve rights, privacy, and consent?
5. **API:** Which SDK languages/client versions and OpenAI-style patterns are essential (Responses, Chat Completions, streaming, tools, multimodal)?
6. **Serving:** Is the model intended to be hosted as a service, self-hosted, or both? What latency, traffic, and geography are expected?
7. **Embodiment:** Confirm simulation-only for initial development or name a platform and the responsible safety owner.
8. **Governance:** Who approves scope, compute spend, data use, risk exceptions, and release?
9. **Schedule/team:** What target dates and committed engineering/research capacity exist?

If any answer is unknown, record the responsible person and a due date. Do not fill missing values with fabricated estimates.

## 9. Phase 0 exit decision

**Current decision:** `Incomplete — continue planning; target-scale work not approved`

**Reason:** Product priorities, compute/budget, data readiness, named owners, and timeline are not yet available. The project cannot responsibly complete a target-scale feasibility estimate or authorize downstream data and compute commitments.

**Phase 1 transition:** Phase 1 may begin only as requirements/option analysis if the project owner accepts the assumptions and assigns owners. Architecture selection, API contract lock, and any resource-dependent commitment must wait for the missing inputs or an explicit approved assumption set.

**Approvers:** Not provided.

**Date of approval:** Not approved.

## 10. Next actions to complete Phase 0

| Action | Owner | Dependency | Completion evidence |
|---|---|---|---|
| Name product/project owner and decision approvers | Project sponsor | None | Written owner/approval table |
| Rank users, use cases, modalities, and first-release scope | Product owner | Owner assigned | Approved scope and requirements register |
| Inventory compute, budget, storage, and serving constraints | Technical/finance owners | Owners assigned | Hardware inventory and cost ceiling |
| Inventory candidate data sources and review owners | Data governance owner | Owner assigned | Source register; no raw data required |
| Define API compatibility targets | API/serving owner | Product scope | SDK/client and endpoint requirement list |
| Confirm simulation-only embodiment boundary and future approval path | Safety/embodiment owner | Owner assigned | Written boundary and risk review owner |
| Produce scenario estimates and fallback recommendation | Technical lead | Scope, hardware, budget inputs | Reproducible estimates with assumptions and ranges |
| Hold Phase 0 go/no-go review | Project sponsor and approvers | Prior actions completed or exceptions approved | Signed decision record |

## 11. Change log

| Date | Change |
|---|---|
| 2026-11-28 | Initial execution record created from the project owner’s stated model goal and Phase 0 intake. Unknowns are marked; no feasibility or data approval is implied. |
