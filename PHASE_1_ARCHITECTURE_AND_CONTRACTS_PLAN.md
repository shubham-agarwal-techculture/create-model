# Phase 1 Plan: Architecture, Interfaces, and API Contract

## 1. Phase charter

**Purpose:** Turn Phase 0 requirements and feasibility findings into an architecture and a set of versioned contracts that can guide implementation without locking the project to one research design.

**Phase:** 1 of the roadmap in [FOUNDATION_MODEL_DEVELOPMENT_PLAN.md](./FOUNDATION_MODEL_DEVELOPMENT_PLAN.md)

**Status:** Planned; architecture decisions are intentionally not preselected in this document.

**Primary outcome:** The team can start Phase 2 data pipeline and Phase 3 training/serving foundations with agreed module boundaries, data/model interfaces, safety boundaries, and a documented OpenAI-compatible API surface.

**Out of scope for this phase**

- Starting target-scale pretraining or acquiring unapproved data.
- Claiming or implementing production-ready model capabilities.
- Selecting an architecture solely because it is currently popular.
- Implementing unrestricted physical robot control.
- Claiming complete parity with every OpenAI product, endpoint, or hosted-model behavior.

## 2. Entry criteria

Before Phase 1 begins, Phase 0 must provide or explicitly mark as unresolved:

- Prioritized use cases and intended users.
- Target deployment context and constraints.
- Available accelerators, storage, network, and compute/budget envelope.
- Proposed target model size and feasible prototype/intermediate sizes.
- Modality scope and initial language/locale priorities.
- Data rights and privacy constraints that affect architecture or logging.
- Whether embodiment is simulation-only, hardware-in-the-loop, or potentially physical.
- Named owners for model architecture, data governance, training infrastructure, serving/API, safety, and release decisions.

If a critical input is missing, record an assumption, owner, due date, and impact. Do not silently make an irreversible decision based on an assumption.

## 3. Phase objectives

1. Select an architecture baseline that fits the approved compute and data envelope and supports incremental research.
2. Define module boundaries and typed interfaces for the model, modalities, world-model prediction, tools, actions, and serving.
3. Allocate a parameter budget and document how active and total parameters will be counted.
4. Define the public OpenAI-compatible API contract and the boundaries for nonstandard extensions.
5. Define trust boundaries, safety checks, versioning, compatibility, and deprecation rules.
6. Produce testable contracts and architecture artifacts for implementation in later phases.

## 4. Decisions to make

Each decision must have a written ADR with: context, requirements, options considered, evaluation criteria, decision, consequences, risks, owner, approvers, and revisit triggers. Record unresolved choices as `TBD` with an owner and due date.

| Decision | Options to evaluate | Required evidence |
|---|---|---|
| Backbone and modality sharing | Shared decoder with modality adapters; partially shared design; other justified design | Feasibility, parameter/compute estimate, modality support, implementation complexity |
| Vision representation | Patch/token encoder, learned latent representation, or other candidate | Resolution/context trade-offs, grounding needs, training data and cost |
| Audio representation | Discrete tokens, continuous/features, or hybrid | Streaming needs, alignment, speech and non-speech tasks, compute |
| Video representation | Frame sampling with temporal module, video tokens, or other candidate | Duration/FPS limits, synchronization, memory and latency |
| Spatial/action representation | Typed continuous values, discretized tokens, learned codebook, or hybrid | Precision, units, sequence length, action validity, model compatibility |
| World-model design | Next-state/observation predictor, latent dynamics, or alternative | Available trajectories, prediction horizon, uncertainty and evaluation |
| Dense vs. sparse model | Dense baseline; MoE only if justified | Total/active parameter accounting, routing, training and serving costs |
| Context and sequence strategy | Context length, packing, attention/memory strategy | Target use cases, memory estimate, long-context evaluation plan |
| API text interface | Chat Completions and Responses behaviors | Official SDK test plan, streaming, tools, structured output requirements |
| API multimodal interface | Standard-compatible payloads where available; documented extensions otherwise | Model capability, client support, versioning and validation behavior |
| Action execution boundary | Model proposal plus independent safety controller | Platform hazards, validation ownership, failure and emergency-stop behavior |

An ADR should compare alternatives against the same requirements; do not compare one design’s measured results to another design’s unsupported assumptions.

## 5. Workstreams and task breakdown

The sequence below is a dependency order, not a calendar estimate. Owners and target dates are to be assigned after Phase 0.

### Workstream A — Requirements traceability

**Tasks**

- A1. Convert Phase 0 requirements into a traceability table.
- A2. Mark each requirement as product/API, architecture, data, safety, operational, or deferred.
- A3. Give each requirement a measurable acceptance criterion, owner, priority, and verification method.
- A4. Identify conflicts, missing evidence, and assumptions that could change the design.

**Output:** `phase-1/requirements-traceability.md`

**Done when:** Every critical requirement maps to a design decision and a later verification activity, or is explicitly blocked/deferred with approval.

### Workstream B — Architecture comparison and parameter budget

**Tasks**

- B1. Establish workload and resource assumptions from Phase 0.
- B2. Compare at least two viable architecture candidates at the required level of detail.
- B3. For each, estimate module parameters, activation/memory needs, sequence cost, training compute, serving requirements, and implementation risk.
- B4. Decide shared versus modality-specific components and define modality adapters.
- B5. Define parameter-accounting conventions, including active/total parameters if sparse routing is selected.
- B6. Document initialization policy: train model weights from random initialization; clearly list any pretrained non-model infrastructure or externally sourced components if proposed.
- B7. Select a baseline and preserve one viable alternative or a revisit trigger.

**Output:** `phase-1/architecture-adr.md`, `phase-1/parameter-budget.md`

**Done when:** The chosen baseline has a resource estimate, named interfaces, documented trade-offs, and a path to the Phase 4 vertical slice. No design is approved solely on a parameter-count target.

### Workstream C — Modality and sequence contracts

**Tasks**

- C1. Define canonical message/sample envelopes, stable identifiers, timestamps, modality markers, and provenance fields.
- C2. Specify text, image, audio, video, spatial state, action, and tool-call payloads.
- C3. Define tensor type, shape, dtype, units, coordinate frame, timestamp semantics, masks, and optionality where applicable.
- C4. Specify mixed-modality ordering, alignment, packing, truncation, missing content, malformed input, and unsupported-content behavior.
- C5. Define payload limits and validation errors separately from model capability limits.
- C6. Create representative examples and schema validation fixtures without private or unlicensed data.

**Output:** `phase-1/schemas/` and `phase-1/modality-contracts.md`

**Done when:** Implementers can create valid and invalid examples for every in-scope modality and know exactly how each is handled.

### Workstream D — World-model and embodied interfaces

**Tasks**

- D1. Define the world-model input/output contract: observations, optional action, predicted state/observation, horizon, timestamps, confidence/uncertainty, and validity.
- D2. Identify state fields, coordinate conventions, physical units, calibration metadata, and handling of unknown or stale state.
- D3. Separate prediction interfaces from action-policy interfaces; define the distinction between prediction, recommendation, and executable command.
- D4. Define action proposal format, allowed values/ranges, rate limits, expiry, authorization context, and rejection response.
- D5. Specify mandatory independent validation and safety-controller boundary before any actuator.
- D6. Define simulator/platform adapter ownership and versioning; do not encode platform-specific actuator assumptions in a general API without a reviewed extension.
- D7. Mark physical trial behavior out of scope until separate safety approvals are complete.

**Output:** `phase-1/world-model-contract.md`, `phase-1/action-and-safety-boundary.md`

**Done when:** No model output can reach a physical actuator through an undocumented or unvalidated path, and simulated versus real-world data/results can be distinguished.

### Workstream E — OpenAI-compatible API contract

**Objective:** Make supported interactions accessible through familiar OpenAI SDK/client patterns, with a custom base URL and credentials rather than a proprietary client.

**Required contract scope**

- `GET /v1/models`: enumerate the service’s available model identifiers and relevant capability metadata.
- `POST /v1/chat/completions`: standard chat request/response pattern, non-streaming and streaming where supported.
- `POST /v1/responses`: standard Responses request/response pattern, non-streaming and streaming where supported.
- Model identifiers, authentication expectations, error envelope, request limits, timeouts, usage fields, finish reasons, and API version policy.
- Tool/function-call request and result flow, including strict schema validation and clear separation between proposing a tool call and executing it.
- Multimodal behavior for each endpoint, including accepted payload forms, supported media, content limits, and explicit errors for unsupported content.
- Documented model-specific extensions for video, spatial/state prediction, or action proposals where standard API shapes do not adequately represent the capability.
- Optional endpoints such as embeddings, audio, image generation, or realtime only if included in the product scope and backed by a real implemented capability.

**Compatibility rules**

- Client examples must use official OpenAI SDKs in their ordinary patterns with the service base URL and credentials. A model identifier may differ.
- Compatibility applies only to declared endpoints, parameters, and behaviors that pass contract tests; do not claim blanket service parity.
- Clearly list unsupported endpoints and parameters. Reject unsupported inputs with a documented error; never silently drop content or return success-shaped placeholders.
- Define SSE event ordering, chunk shape, terminal event, cancellation behavior, and whether/how usage is returned in a stream.
- Define a versioning and deprecation policy for both standard-compatible behavior and custom extensions.
- Keep protocol translation independent of model internals so model architecture changes do not force client changes.

**Tasks**

- E1. Inventory required client patterns and select official SDK versions for compatibility testing.
- E2. Write request/response schemas and examples for each required endpoint.
- E3. Specify streaming, tool calls, errors, authentication, rate limiting, and usage reporting.
- E4. Define multimodal and extension behavior, including unsupported-content errors.
- E5. Create API compatibility matrix template and contract-test plan.
- E6. Review API security and privacy implications, including credential handling and default logging.

**Output:** `phase-1/api/openapi.yaml`, `phase-1/api/compatibility-matrix.md`, `phase-1/api/examples/`, `phase-1/api/contract-test-plan.md`

**Done when:** A client developer can implement requests without guessing, and the proposed API can be tested independently of trained model quality.

### Workstream F — Serving architecture and trust boundaries

**Tasks**

- F1. Draw request flow from client through authentication, validation, routing, inference, output validation, and response formatting.
- F2. Separate API gateway/protocol adapter, model runtime, tool executor, retrieval/memory (if in scope), and embodiment adapters.
- F3. Identify which components are trusted, untrusted, or externally operated; define the boundary at each handoff.
- F4. Define secret storage, least privilege, rate limits, request size/time limits, abuse monitoring, and safe error handling.
- F5. Define privacy-aware telemetry and explicitly prohibit raw multimodal request logging by default.
- F6. Define failure behavior for model overload, timeout, malformed output, unavailable modality service, and interrupted stream.
- F7. Define how actions and tools require authorization and independent validation.

**Output:** `phase-1/serving-and-trust-boundaries.md`

**Done when:** Each component has an owner, input-validation responsibility, failure behavior, and security/privacy assumptions.

### Workstream G — Versioning, extensibility, and compatibility

**Tasks**

- G1. Define independent versioning for model checkpoints, tokenizer/representations, data manifests, schemas, API, and platform adapters.
- G2. Define compatibility levels (for example: stable, preview, experimental) and what guarantees apply to each.
- G3. Define model alias policy versus immutable model IDs and how clients pin a version.
- G4. Define deprecation windows, migration notes, and removal approvals for API fields/endpoints.
- G5. Define compatibility tests that must pass before changing a stable interface.
- G6. Define how research prototypes remain isolated and how successful work is promoted (see the continuous research process in the roadmap).

**Output:** `phase-1/versioning-and-extension-policy.md`

**Done when:** An internal architecture or model update can be evaluated without silently changing a stable API contract or misinterpreting old artifacts.

## 6. Proposed logical system boundary

This is a conceptual boundary diagram, not a final deployment topology:

```text
OpenAI SDK / compatible client
              |
              v
     API edge and authentication
              |
              v
  Protocol adapter and validation
       |                 |
       |                 +--> Optional tool/retrieval services
       v
  Model runtime / modality routing
       |                 |
       |                 +--> World-model prediction interface
       v
  Output validation and policy checks
       |
       +--> Text/multimodal API response
       |
       +--> Action proposal (never direct actuator command)
                    |
                    v
        Independent platform safety controller
                    |
                    v
             Authorized platform
```

The Phase 1 architecture must decide which boxes are in the initial product, but preserve the principle that model-generated action proposals are not trusted actuator commands.

## 7. Contract design checklist

### Common schema requirements

- Stable field names, explicit types, units, timestamp format, and nullability.
- Maximum payload sizes and sequence lengths.
- Clear distinction among absent, unknown, invalid, and intentionally empty values.
- Validation errors with actionable messages that do not leak secrets or internal stack traces.
- Schema versioning and compatibility rules.
- Examples for valid, boundary, malformed, and unsupported inputs.

### Multimodal requirements

- Specify whether media is passed as URL, encoded data, or another supported reference; document access and trust rules.
- State accepted formats, size/duration/resolution limits, sampling behavior, and whether content is processed synchronously.
- Preserve ordering and timestamps for audio/video sequences where supported.
- Do not imply support for a modality merely because a schema can represent it.
- Define behavior for corrupt, truncated, unsafe-to-fetch, or unsupported media.

### Spatial, world-model, and action requirements

- Specify coordinate frames, units, joint/field naming, timestamps, and calibration version.
- Separate observed state, inferred state, predicted state, and commanded/proposed action.
- Include confidence/uncertainty and validity semantics where the selected design supports them.
- Include bounded action validation, expiry, authorization, idempotency/replay considerations, and a rejection path.
- Define simulator and hardware schemas separately when their semantics differ.

## 8. Phase 1 execution sequence

1. **Kickoff and input review:** confirm entry criteria, owners, constraints, and open assumptions.
2. **Requirements traceability:** complete Workstream A and identify critical conflicts.
3. **Architecture options:** complete B with resource and complexity comparisons; review with training and serving owners.
4. **Interface drafts:** workstreams C and D produce schemas and examples in parallel, using the architecture options as input.
5. **API contract draft:** complete E with API/serving owners and test against target client usage patterns.
6. **Trust-boundary review:** complete F with safety, security, and privacy stakeholders.
7. **Versioning review:** complete G and test the policy against a hypothetical model/extension change.
8. **Architecture review:** review all ADRs, schemas, API contract, risks, and estimates as one coherent system.
9. **Exit decision:** sign the Phase 1 decision record; create blocked items for any unmet criteria rather than declaring completion.

If architecture comparison reveals that Phase 0 assumptions are wrong, pause the affected decision and request a Phase 0 feasibility update before locking contracts.

## 9. Required Phase 1 artifacts

Store reviewed, version-controlled artifacts in a dedicated directory, for example `docs/architecture/phase-1/`:

1. `requirements-traceability.md`
2. `architecture-adr.md`
3. `parameter-budget.md`
4. `modality-contracts.md`
5. Machine-readable schemas for in-scope request, message, spatial, and action types.
6. `world-model-contract.md`
7. `action-and-safety-boundary.md`
8. `api/openapi.yaml`
9. `api/compatibility-matrix.md`
10. `api/contract-test-plan.md`
11. `serving-and-trust-boundaries.md`
12. `versioning-and-extension-policy.md`
13. `phase-1-risk-register.md`
14. Signed `phase-1-exit-decision.md`

The example path is a proposal; follow the repository’s established documentation layout if one is selected. Do not create large placeholder source files or report unmeasured results.

## 10. Verification and review plan

Although Phase 1 is primarily design work, verify its outputs before sign-off:

- Parse/lint machine-readable schemas and OpenAPI specification.
- Validate examples against schemas, including malformed and boundary examples.
- Review every schema for units, timestamps, nullability, limits, and unknown/unsupported behavior.
- Walk a representative SDK request through the API contract for both Chat Completions and Responses.
- Walk a streaming request through the documented event lifecycle, including cancellation and error termination.
- Walk a tool call from model proposal through validation, authorization, execution, and result return.
- Walk an embodied action proposal through rejection/acceptance rules and the independent safety controller.
- Conduct architecture threat-boundary and privacy review.
- Recalculate parameter and resource estimates from documented assumptions.
- Check that all critical requirements map to tests or future phase gates.

This verification checks contract completeness, not model capability or production readiness.

## 11. Exit criteria and sign-off

Phase 1 is complete only when all criteria below are satisfied or an explicit, approved exception is recorded:

- [ ] A baseline architecture is selected and alternatives/trade-offs are recorded.
- [ ] Total/active parameter accounting and module budget are documented.
- [ ] Resource estimates remain inside the Phase 0 envelope or have been re-approved.
- [ ] Every in-scope modality has a typed contract, examples, validation behavior, and owner.
- [ ] World-model and action interfaces distinguish observations, predictions, proposals, and execution.
- [ ] Independent action validation and safety-controller boundary are explicit.
- [ ] OpenAI-compatible API contract covers `/v1/models`, `/v1/chat/completions`, and `/v1/responses` in the declared scope.
- [ ] SDK usage requires only a custom base URL, credentials, and the model identifier for supported operations.
- [ ] Streaming, tools, errors, authentication, usage, unsupported endpoints, and multimodal behavior are specified.
- [ ] API extensions, model IDs, schema versions, deprecation, and compatibility rules are documented.
- [ ] Serving trust boundaries, privacy defaults, and failure handling have owners.
- [ ] Schemas/OpenAPI and examples pass validation.
- [ ] All critical requirements map to verification.
- [ ] Architecture, data, safety, training, serving, and product owners approve the decision record.

**Phase decision:** `Proceed / Proceed with conditions / Rework / Stop`

**Conditions or exceptions:** `[record explicitly]`

**Approvers and date:** `[names / roles / date]`

## 12. Risks and mitigations

| Risk | Mitigation / response |
|---|---|
| Architecture selected before compute/data constraints are credible | Require Phase 0 evidence and costed alternatives before ADR approval |
| Too many modalities in the first release | Prioritize by use case; define deferred capability gates; keep unsupported modalities out of release claims |
| Research-specific representations leak into public API | Use stable protocol adapter and versioned, explicitly scoped extensions |
| OpenAI compatibility is interpreted as complete product parity | Maintain endpoint/parameter compatibility matrix and tested SDK versions |
| Model output is treated as a physical command | Require separate action proposal schema and independent safety controller |
| Schema permits ambiguous units or timestamps | Require explicit semantic review and machine-readable validation fixtures |
| Model architecture evolves and breaks stored data/checkpoints | Version tokenizer, schema, model, and data independently; define migration rules |
| API spec is broader than deliverable capability | Gate endpoint claims on implemented feature and contract tests |
| Privacy-sensitive media enters logs or examples | Default to no raw-input logging; use synthetic or approved fixtures; audit telemetry |
| Architecture decision becomes stale as research changes | Define revisit triggers and use controlled research promotion rather than silent replacement |

## 13. Phase 1 work tracking template

Use the project’s issue tracker if available. Each item should include:

| Field | Value |
|---|---|
| Task ID / title | `[e.g. E3 — Specify streaming and errors]` |
| Owner | `[name/role]` |
| Dependencies | `[task IDs or none]` |
| Status | `Not started / In progress / Blocked / Done` |
| Artifact | `[path or link]` |
| Acceptance check | `[observable verification]` |
| Open questions / risks | `[items]` |

Do not mark a workstream complete based only on a meeting or draft; link the reviewed artifact and verification evidence.

## 14. Decisions still requiring project input

These are not answered by this plan and must be resolved from Phase 0 inputs or assigned as explicit assumptions:

- What is the first target deployment environment and its available serving hardware?
- Which use cases and modalities are required for the first usable release versus later releases?
- Which OpenAI SDK languages and versions are priority compatibility targets?
- Is the Responses API required alongside Chat Completions for the initial release, and which behaviors are essential?
- Are embeddings, speech generation/transcription, image generation, realtime audio, or video inputs in the first API scope?
- What authentication provider, tenancy model, rate limits, and data-retention defaults are required?
- Which spatial/action schema and embodiment platform, if any, are initial targets?
- What level of research extensibility is required for internal experimentation versus external API stability?
- Who approves architecture, data use, compute spend, safety exceptions, and release?

Resolve these through the project’s requirements/decision process, not by guessing in implementation.
