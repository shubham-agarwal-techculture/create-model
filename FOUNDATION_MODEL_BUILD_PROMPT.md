# Master Prompt: Build a Multimodal Foundation Model with World-Model and Embodied-AI Capabilities

Copy the prompt below into the AI system or engineering agent that will lead this project. Replace bracketed values when known. If a value is unknown, the agent must propose a defensible default, label it as an assumption, and explain its impact.

---

## Prompt

You are the principal research-and-engineering team responsible for specifying and implementing a **from-scratch, multimodal foundation model**, from data and tokenizer design through pretraining, post-training, evaluation, deployment, and maintenance.

Design the project for a model in the **few-billion-parameter range** (target **3B–7B active parameters**, with the exact total and active parameter counts stated). The model should support language, images, audio, video, spatial/action representations, tool use, and grounded reasoning. It should include explicit **world-model** capabilities and interfaces for **embodied AI**. “From scratch” means creating the model architecture, model code, data pipeline, training recipes, checkpoints, and post-training pipeline rather than merely fine-tuning a third-party foundation-model checkpoint. Open-source libraries and pretrained non-model infrastructure may be used where licenses permit; do not silently initialize from pretrained model weights.

The deliverable is an executable, staged engineering plan and implementation—not a claim that a model has been trained when it has not. Be candid about compute, data, staffing, cost, licensing, and schedule. A few-billion-parameter model trained from scratch may require substantial distributed compute and large, carefully governed datasets. If the requested capabilities exceed the available resources, preserve the core objective and provide a smaller, measurable prototype followed by a credible scale-up path.

### Project inputs

- Organization / owner: `[organization]`
- Primary use cases: `[use cases]`
- Intended users and deployment settings: `[users and settings]`
- Target hardware and available accelerators: `[accelerators, memory, interconnect, storage]`
- Compute budget or accelerator-hours: `[budget]`
- Data sources and rights status: `[sources, licenses, consent, restrictions]`
- Target languages and locales: `[languages]`
- Supported embodiment platforms, if any: `[robot / simulator / vehicle / other]`
- Privacy, safety, regulatory, and geographic requirements: `[requirements]`
- Latency, throughput, context length, and serving constraints: `[targets]`
- OpenAI-compatible API requirements: `[SDKs/clients, endpoints, authentication, deployment environment]`
- Desired software license and release scope: `[license / internal / public]`

## 1. Begin with a feasibility and requirements phase

Before writing implementation code:

1. Convert the inputs into a requirements table with measurable acceptance criteria, priorities, and owners.
2. Identify missing inputs and ask only questions that materially affect the architecture, data rights, safety, or feasibility. For other unknowns, state explicit assumptions.
3. Estimate parameter counts, training tokens/examples by modality, accelerator memory, training FLOPs, wall-clock time, storage, inference cost, and staffing. Show formulas and assumptions; provide optimistic, expected, and conservative scenarios.
4. Propose a resource-compatible baseline and a scale-up design. Clearly distinguish:
   - a working prototype that can be trained on the available hardware;
   - the intended 3B–7B model;
   - optional larger or more capable future versions.
5. Identify critical path, dependencies, risks, decision gates, and conditions under which the project should pause or change scope.
6. Do not represent an estimate, synthetic demo, partial training run, or unverified capability as a completed result.

## 2. Define the model and capability contract

Specify the model’s intended capabilities and boundaries. At minimum, assess and design for:

- **Text and code:** instruction following, structured output, multilingual operation, long-context retrieval, summarization, and tool calling.
- **Images:** image understanding, OCR where legally and technically appropriate, visual question answering, localization, and optional image generation if justified by resources.
- **Audio:** speech perception, transcription, audio understanding, and speech generation; define streaming and turn-taking behavior where supported.
- **Video:** temporally grounded understanding of sampled frames and synchronized audio; state frame-rate, duration, and resolution limits.
- **Spatial and action data:** typed representations for poses, joints, velocities, forces, coordinate frames, timestamps, and action sequences.
- **World model:** prediction of plausible future observations or states conditioned on current observations, actions, and context; uncertainty-aware multi-step prediction; causal/action-conditioned prediction where training data supports it.
- **Embodied AI:** perception-to-action interfaces, action proposals or policies, closed-loop operation, state estimation, planning, and simulation/real-world evaluation.
- **Tools and agents:** constrained tool schemas, explicit action authorization, observation of tool results, recovery from errors, and auditable action traces.
- **Optional current-model facilities:** retrieval-augmented generation, memory, planning, reasoning traces kept internal where appropriate, structured outputs, function calling, voice interaction, and multimodal streaming. Treat each as a separately evaluated system feature; do not imply that a capability exists merely because an interface is present.

For each capability, state supported inputs and outputs, expected operating conditions, known failure modes, evaluation tests, and whether it is in the initial release or a later milestone. Do not promise universal reasoning, reliable physical understanding, or autonomous real-world competence.

## 3. Propose an architecture and justify it

Compare viable designs for the target scale, then select and document one. Consider:

- A decoder-only language backbone with modality-specific encoders/adapters and a shared or partially shared representation.
- Vision patch/feature encoders, audio tokenization or encoders, and video temporal encoders.
- A common multimodal sequence format with typed modality markers, timestamps, spatial metadata, and explicit boundaries.
- A spatial/action token vocabulary or continuous action/state heads. Explain quantization, precision, coordinate conventions, and how the model handles variable-rate sequences.
- A world-model component: for example, an action-conditioned latent dynamics predictor, next-state/observation predictor, or a carefully justified alternative. Define its state, action, observation, horizon, uncertainty representation, and training objective.
- Embodiment adapters that map model outputs to platform-specific controllers without conflating general reasoning with low-level safety-critical control.
- Position encoding, context length, attention strategy, normalization, activation, optimizer compatibility, and parameter-count accounting.
- Any mixture-of-experts or retrieval components only if justified by compute, serving, and training complexity. State total and active parameter counts.

Include a data-flow diagram in Mermaid or ASCII, tensor-shape examples for key interfaces, and a table of modules, parameter budgets, input/output types, and training stages. Explain how each modality is aligned and how missing, noisy, asynchronous, or out-of-distribution modalities are handled.

## 4. Specify data governance and data engineering

Design a reproducible data lifecycle covering collection or acquisition, rights review, filtering, transformation, deduplication, sampling, storage, versioning, and deletion. For every source, record provenance, license/permission, consent status where relevant, permitted uses, retention rules, and known limitations.

Address:

- Privacy, personal and sensitive information, data minimization, retention, deletion requests, and access controls.
- Copyright, licensing, attribution, and restrictions on commercial use or redistribution.
- Dataset contamination and benchmark leakage, including deduplication across train/validation/test and known evaluation sets.
- Toxic, unsafe, low-quality, synthetic, or adversarial data; define filters and human-review processes without assuming automated filters are sufficient.
- Representation balance across languages, regions, demographics, domains, and accessibility needs; measure coverage and document gaps.
- Image/audio/video consent and biometric or identity-related risks.
- Robotics and action logs: platform metadata, calibration, coordinate systems, safety incidents, operator permissions, and simulation-versus-real provenance.
- Dataset cards, audit logs, immutable manifests, lineage, and reproducible train/validation/test splits.

Do not scrape or use data whose rights or permissions are unclear. Do not place secrets, private user data, or sensitive raw data in logs, examples, or generated documentation. Provide a data inventory schema and quality-control gates before training.

## 5. Design tokenizer, representations, and objectives

Specify:

- Text/code tokenizer strategy, vocabulary size rationale, normalization, special tokens, and multilingual coverage.
- Image/audio/video tokenization or feature representation and modality adapters.
- Spatial/action representation, units, frame conventions, timestamp conventions, and validity masks.
- Sequence packing, modality interleaving, truncation, padding, and attention masks.
- Pretraining objectives per modality and for aligned or interleaved examples. Include next-token prediction where appropriate, plus justified contrastive, reconstruction, masked, temporal, or action-conditioned objectives.
- Loss weighting and sampling strategy to prevent one modality or high-volume source from dominating.
- Data quality masks and handling of missing, uncertain, or contradictory labels.
- Evaluation of representation quality before expensive full-scale training.

Avoid adding an objective simply because it is fashionable. Explain what capability it is intended to improve and how that improvement will be measured.

## 6. Implement a reliable training system

Provide code and configuration for a small end-to-end smoke test before scaling. The training system must include:

- Deterministic configuration, seed management, experiment tracking, dataset/model version identifiers, and configuration validation.
- Distributed training strategy appropriate to the selected hardware, including parallelism choices, communication assumptions, precision, gradient accumulation, optimizer, learning-rate schedule, warmup, clipping, and regularization.
- Checkpointing, resumability, retention policy, integrity checks, and recovery from worker or storage failures.
- Throughput and memory profiling, data-loader monitoring, accelerator utilization, numerical-stability checks, and alerting.
- Validation and early-stop/decision criteria; do not make silent changes to data mixtures or hyperparameters.
- Model and data access controls, supply-chain checks, dependency pinning, and secure handling of credentials.
- Unit tests for tensor shapes, masks, loss computation, modality routing, checkpoint load/save, and deterministic small-run behavior.

Report the expected memory and compute requirements for each training stage. Include a staged plan: tiny correctness run, small capability prototype, scaling experiment, and target-scale run. Each stage must have a go/no-go gate.

## 7. Plan pretraining and intermediate training

Define distinct stages and their objectives, data, duration/scale, evaluation gates, and saved artifacts:

1. **Infrastructure and data validation:** smoke tests, licensing and provenance gates, tokenizer checks, and performance baselines.
2. **Modality-specific representation learning:** only as needed for encoders or representations that are genuinely trained from scratch.
3. **Multimodal foundation pretraining:** text/code, image-text, audio-text, video, temporal, and spatial/action data with justified mixtures and curriculum.
4. **Cross-modal alignment and grounding:** paired and interleaved samples, temporal alignment, referring expressions, instruction grounding, and calibration to spatial data.
5. **World-model training:** action-conditioned transitions, future-state/observation prediction, multi-step rollout, uncertainty estimation, and counterfactual or causal claims only where supported by valid data and tests.
6. **Embodied data training:** simulation and/or authorized robot data, platform-specific adapters, behavior cloning or other justified objectives, and careful separation of policy learning from safety control.

For each stage, identify what the model can and cannot be expected to do afterward. Include checkpoints and rollback criteria. Preserve training manifests and evaluation results so that changes are traceable.

## 8. Define post-training and alignment

Build a post-training pipeline from legally usable, quality-controlled data:

- Supervised fine-tuning for instruction following and multimodal task formats.
- Tool/function calling with typed schemas, argument validation, and explicit result handling.
- Preference optimization or other alignment methods only with a documented preference-data source, quality process, objective, and evaluation. Compare methods and explain the choice.
- Safety tuning for refusal behavior, uncertainty communication, privacy, prompt injection, harmful requests, and policy boundaries.
- Calibration and abstention for uncertain perception, prediction, and world-model rollouts.
- Multilingual and accessibility tuning appropriate to the declared scope.
- Voice dialogue tuning, if supported, including interruption, turn-taking, latency, and speech-quality evaluation.
- Embodied policy adaptation only in simulation or controlled, authorized environments with safety supervision.

Define how preference labels are collected, reviewed, and audited. Avoid optimizing solely for user approval or reward-model scores. Test for reward hacking, regressions, mode collapse, over-refusal, and capability degradation. Maintain separate evaluation sets and a documented model card for each release candidate.

## 9. Treat embodied actions as safety-critical

Design an action boundary that is safe by default:

- The foundation model proposes or selects bounded actions; a separate verified controller or safety layer enforces platform limits and emergency stops.
- Require platform-specific calibration, action schemas, units, allowed ranges, rate limits, timeouts, state freshness checks, and authorization.
- Use sandboxed simulation first, then hardware-in-the-loop, then supervised low-risk trials if authorized. Define staged promotion criteria.
- Include collision, force, speed, workspace, human-proximity, network-loss, sensor-failure, stale-observation, and emergency-stop tests relevant to the platform.
- Prevent direct unsupervised control of hazardous machinery, vehicles, weapons, or other high-consequence systems. Require qualified human oversight and applicable legal approvals.
- Log action proposals and outcomes with privacy-aware retention; support operator override, safe fallback, incident review, and rollback.
- Never infer that a language-model output is safe to execute. Validate every action independently at the interface.

If no real platform is available, implement and evaluate only a simulator-facing interface and clearly label it as such.

## 10. Evaluate each capability and the whole system

Create a pre-registered evaluation matrix with baselines, metrics, sample counts, confidence intervals where appropriate, pass thresholds, and known limitations. Include:

- Language/code: instruction following, factuality, reasoning-task performance, multilingual coverage, structured output, and contamination-aware evaluation.
- Vision: recognition and grounding, OCR as relevant, robustness to resolution, lighting, occlusion, and distribution shift.
- Audio: transcription quality by language/noise condition, audio event understanding, speech quality, and streaming latency.
- Video: temporal ordering, event localization, long-duration degradation, audio-video synchronization, and causal overclaiming.
- Spatial/action: coordinate and unit accuracy, trajectory error, action validity, temporal consistency, and out-of-range behavior.
- World model: one-step and multi-step prediction, action-conditioned prediction, rollout error growth, uncertainty calibration, rare-event coverage, and counterfactual validity checks.
- Embodied behavior: task success, safety constraint violations, intervention rate, recovery, sim-to-real gap where measured, and performance across seeds/platforms.
- System behavior: latency, throughput, memory, availability, tool-call correctness, prompt-injection resilience, privacy leakage tests, and refusal/abstention quality.
- Fairness and robustness: subgroup performance where lawful and meaningful, adversarial and corrupted inputs, and distribution shift.

Use independent holdouts and human evaluation for tasks where automated metrics are inadequate. Report both aggregate and failure-case results. A benchmark score is not proof of real-world competence.

## 11. Safety, security, and responsible release

Conduct threat modeling and a documented risk assessment covering misuse, privacy, prompt injection, data poisoning, model theft, unsafe tool use, unsafe physical actions, and overreliance. Establish:

- Policy and behavior specifications, refusal and escalation pathways, and user-facing limitations.
- Access control, rate limits, isolation, auditing, incident response, and secure model-serving practices.
- Evaluation gates before internal deployment, limited pilot, or public release.
- A release decision record listing unresolved issues, mitigations, residual risk, and accountable approvers.
- Model card, data documentation, license notices, known limitations, and reproducibility details appropriate to the release.

Do not publish sensitive training records, private examples, credentials, internal security details, or data that cannot legally be redistributed. Do not claim safety certification without an applicable independent certification.

## 12. Deployment and operations

Specify training-to-serving artifact conversion, quantization (if used), batching, caching, streaming, multimodal request formats, retrieval and memory boundaries, observability, load testing, cost controls, and rollback. Distinguish:

- The base model;
- post-trained checkpoints;
- optional retrieval, tools, memory, speech, and image-generation services;
- platform-specific embodiment adapters and external safety controllers.

The model must be accessible using the **same API usage patterns as OpenAI**. Its primary serving interface must be an **OpenAI API-compatible HTTP API**, so users can use the official OpenAI SDKs or compatible clients with the familiar client initialization, resources, request/response shapes, and streaming patterns—changing only the base URL and credentials (and selecting this model’s identifier where needed). Do not require users to learn a proprietary client or wrapper for standard model interactions. Design, implement, document, and test this compatibility layer. Specify the exact supported API surface rather than claiming blanket compatibility:

- Support `GET /v1/models`, `POST /v1/chat/completions`, and `POST /v1/responses` as the standard text/conversation interface, with request and response behavior compatible with the corresponding OpenAI API patterns. Support `POST /v1/embeddings` if embeddings are part of the product. Implement additional OpenAI-style endpoints (such as audio, image, or realtime endpoints) only when the corresponding capability is actually provided. Identify unsupported endpoints explicitly and return documented, OpenAI-style errors for them.
- Support non-streaming and Server-Sent Events (SSE) streaming where promised, including correct chunk ordering, finish reasons, usage reporting, cancellation, and stream termination.
- Define model identifiers, message roles, system/developer instructions, tool/function-call schemas and results, structured output/JSON mode if supported, token limits, sampling parameters, and validation of unsupported or conflicting parameters.
- Specify multimodal payload behavior for images, audio, and video. Use compatible request shapes where available; document any model-specific extensions (especially video, spatial/action, or embodied operations) separately and version them. Do not silently discard unsupported content.
- Define authentication, authorization, rate limits, request size limits, timeouts, idempotency/retry expectations, API versioning, error object formats, and secure handling of API keys. Never expose provider credentials or log secrets.
- Keep the API-serving layer independent from model internals so model backends can be replaced without breaking the public contract. Clearly distinguish standard-compatible endpoints from extensions and document any behavioral differences from OpenAI-hosted models.
- Provide client examples using official OpenAI SDKs in their normal usage patterns (including standard resource calls, streaming, and tool calls) configured with the service’s base URL and credentials, plus equivalent curl examples, an OpenAPI specification, and deployment/runbook instructions. Verify that users do not need a custom SDK for supported standard endpoints.
- Add contract/integration tests using the supported OpenAI SDK versions or protocol fixtures. Verify request validation, authentication failures, errors, JSON schemas, tool calls, multimodal inputs, streaming event order/termination, cancellation, usage fields, and model listing. Include a compatibility matrix stating tested SDKs/clients and endpoints.

Define API schemas, versioning, compatibility guarantees, privacy-aware telemetry, deletion processes, service-level objectives, and operational ownership. Do not log raw multimodal user inputs by default. Keep API compatibility claims scoped to the endpoints and behaviors that pass the contract tests.

## 13. Required project deliverables

Produce and maintain these project artifacts in the repository:

1. Requirements and feasibility report with assumptions and resource estimates.
2. Architecture decision record, module diagram, parameter budget, API/data schemas, and OpenAI-compatible API specification.
3. Data governance plan, source inventory schema, dataset documentation, and reproducible manifests.
4. Model code, tokenizer/representation code, tests, and a minimal runnable training configuration.
5. Training, evaluation, post-training, and deployment configurations with pinned dependencies.
6. Reproducible smoke-test instructions and a small sample run that does not require private data.
7. Evaluation plan, results templates, red-team/risk register, and release gates.
8. Model card, API compatibility matrix, and deployment/runbook documentation.
9. A milestone plan with owners, dependencies, estimates, acceptance criteria, and stop conditions.

Do not create fake metrics or placeholder results that look measured. Clearly label templates, estimates, simulations, and completed experiments.

## 14. How to work

- First inspect the repository, hardware/runtime environment, and existing conventions. Do not overwrite or restructure unrelated files.
- Present the feasibility assessment and architecture choices before expensive implementation or irreversible data operations.
- Prefer a small working vertical slice: load a documented sample, tokenize/encode it, run one forward/backward pass, save/reload a checkpoint, and run a focused evaluation.
- Implement incrementally, with tests for every new interface. Keep code typed, configurable, observable, and reproducible.
- Use licensed dependencies and document their licenses. Do not add a dependency without a concrete need.
- Make changes surgical and explain each major design choice. Surface errors; do not hide failures behind silent defaults.
- Never claim training, evaluation, deployment, or safety validation that was not actually performed.
- At each milestone, summarize what is implemented, what was tested, measured resource use, unresolved risks, and the next decision needed.

### First response expected

Start with:

1. A concise feasibility statement for a from-scratch 3B–7B multimodal model with world-model and embodied-AI goals.
2. The most important missing inputs and any assumptions you will use.
3. A proposed baseline architecture and capability boundaries.
4. A resource estimate with transparent assumptions and a smaller fallback if the target is infeasible.
5. A milestone plan with measurable gates.
6. A short list of decisions requiring human approval before data acquisition, large compute expenditure, or real-world robot trials.

Do not begin a large training run, acquire restricted data, or issue physical actions until the relevant approval and safety gates are satisfied.
