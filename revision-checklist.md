# NCA-AMAD revision checklist

Check a line after solving it without the answer and explaining one way the decision could fail.

## 1. Agentic AI (17%)

- [ ] [Choose who directs the search](notes/agents/choose-who-directs-the-search/README.md) — Who should choose the next lookup?
- [ ] [Lab 1.2 Remove an unnecessary loop](notes/agents/choose-who-directs-the-search/README.md#lab-12-remove-an-unnecessary-loop) — Single call or loop
- [ ] [Lab 1.13 Read a decision trace](notes/agents/choose-who-directs-the-search/README.md#lab-113-read-a-decision-trace) — Reasoning patterns
- [ ] [Check an action before execution](notes/agents/check-an-action-before-execution/README.md) — Does discovering a tool give permission to use it?
- [ ] [Lab 1.9 Bind the approval](notes/agents/check-an-action-before-execution/README.md#lab-19-bind-the-approval) — Human review
- [ ] [Order independent checks](notes/agents/order-independent-checks/README.md) — Which tasks may share a start time?
- [ ] [Lab 1.11 Price a handoff](notes/agents/order-independent-checks/README.md#lab-111-price-a-handoff) — Worker coordination
- [ ] [Carry state across a pause](notes/agents/carry-state-across-a-pause/README.md) — What should survive a paused inspection?
- [ ] [Lab 1.14 Expire a preference](notes/agents/carry-state-across-a-pause/README.md#lab-114-expire-a-preference) — Memory lifetime
- [ ] [Find the first unsafe step](notes/agents/find-the-first-unsafe-step/README.md) — Can a final text filter prevent an earlier write?
- [ ] [Lab 1.12 Separate denial from invention](notes/agents/find-the-first-unsafe-step/README.md#lab-112-separate-denial-from-invention) — Failure traces and guardrails
- [ ] [Lab 1.8 Locate a control](notes/agents/find-the-first-unsafe-step/README.md#lab-18-locate-a-control) — NVIDIA agent tools
- [ ] [Measure useful agent work](notes/agents/measure-useful-agent-work/README.md) — Does a higher answer score justify another tool call?
- [ ] [Lab 1.4 Isolate a useful revision](notes/agents/measure-useful-agent-work/README.md#lab-14-isolate-a-useful-revision) — Feedback and refinement

## 2. Data Processing and Data Flywheel (17%)

- [ ] [Route incoming records](notes/data/route-incoming-records/README.md) — Can all incoming files use the same parser?
- [ ] [Lab 2.3 Assign pipeline roles](notes/data/route-incoming-records/README.md#lab-23-assign-pipeline-roles) — Ingestion and transformation
- [ ] [Lab 2.10 Separate three clocks](notes/data/route-incoming-records/README.md#lab-210-separate-three-clocks) — Workload data flows
- [ ] [Rebuild a feature at decision time](notes/data/rebuild-a-feature-at-decision-time/README.md) — Could this value have been known at scoring time?
- [ ] [Lab 2.11 Challenge a sudden gain](notes/data/rebuild-a-feature-at-decision-time/README.md#lab-211-challenge-a-sudden-gain) — Readiness and reliability
- [ ] [Preserve a label through cleaning](notes/data/preserve-a-label-through-cleaning/README.md) — When can cleaning reverse a decision?
- [ ] [Lab 2.8 Audit a daily snapshot](notes/data/preserve-a-label-through-cleaning/README.md#lab-28-audit-a-daily-snapshot) — Freshness and duplicates
- [ ] [Trace a record to its permitted use](notes/data/trace-a-record-to-its-permitted-use/README.md) — What evidence connects a dataset to a release?
- [ ] [Lab 2.5 Respect a collection boundary](notes/data/trace-a-record-to-its-permitted-use/README.md#lab-25-respect-a-collection-boundary) — Privacy and representation
- [ ] [Score a feedback cycle](notes/data/score-a-feedback-cycle/README.md) — How can a benchmark miss a broken application?
- [ ] [Lab 2.9 Close the feedback loop](notes/data/score-a-feedback-cycle/README.md#lab-29-close-the-feedback-loop) — Feedback cycles
- [ ] [Lab 2.12 Choose a denominator](notes/data/score-a-feedback-cycle/README.md#lab-212-choose-a-denominator) — Production quality metrics

## 3. Inference Concepts (15%)

- [ ] [Locate a cold start](notes/inference/locate-a-cold-start/README.md) — Why is the first request slow after idle time?
- [ ] [Lab 3.4 Pick a delivery contract](notes/inference/locate-a-cold-start/README.md#lab-34-pick-a-delivery-contract) — Delivery modes
- [ ] [Split first token from completion](notes/inference/split-first-token-from-completion/README.md) — Which phase changed when a longer prompt slowed the first word?
- [ ] [Lab 3.3 Choose a reuse experiment](notes/inference/split-first-token-from-completion/README.md#lab-33-choose-a-reuse-experiment) — Optimization mechanisms
- [ ] [Trade batch size for waiting time](notes/inference/trade-batch-size-for-waiting-time/README.md) — When does a larger batch hurt service?
- [ ] [Lab 3.5 Test a serving change](notes/inference/trade-batch-size-for-waiting-time/README.md#lab-35-test-a-serving-change) — Serving experiments
- [ ] [Price an accepted response](notes/inference/price-an-accepted-response/README.md) — Which results belong in the cost denominator?
- [ ] [Lab 3.8 Screen a cheaper GPU](notes/inference/price-an-accepted-response/README.md#lab-38-screen-a-cheaper-gpu) — Inference cost

## 4. Model Customization and Fine-Tuning Concepts (14%)

- [ ] [Choose a repair for the right failure](notes/customization/choose-a-repair-for-the-right-failure/README.md) — Should a changing rule be learned in the weights?
- [ ] [Lab 4.6 Justify a weight update](notes/customization/choose-a-repair-for-the-right-failure/README.md#lab-46-justify-a-weight-update) — When to tune
- [ ] [Validate an extracted record](notes/customization/validate-an-extracted-record/README.md) — Can a well-formed record still be wrong?
- [ ] [Recover a missing exception](notes/customization/recover-a-missing-exception/README.md) — Why does the answer quote a rule but omit its exception?
- [ ] [Lab 4.8 Preserve an exact identifier](notes/customization/recover-a-missing-exception/README.md#lab-48-preserve-an-exact-identifier) — Mixed evidence retrieval
- [ ] [Choose supervision and test for loss](notes/customization/choose-supervision-and-test-for-loss/README.md) — Which examples should reach the trainer?
- [ ] [Lab 4.3 Match the training signal](notes/customization/choose-supervision-and-test-for-loss/README.md#lab-43-match-the-training-signal) — Training signals and methods
- [ ] [Lab 4.4 Distinguish two regressions](notes/customization/choose-supervision-and-test-for-loss/README.md#lab-44-distinguish-two-regressions) — Regression risks
- [ ] [Release an adapter safely](notes/customization/release-an-adapter-safely/README.md) — Which artifact should be evaluated after merging?
- [ ] [Lab 4.2 Compare cohorts](notes/customization/release-an-adapter-safely/README.md#lab-42-compare-cohorts) — Offline and live validation

## 5. Models and Model Types (11%)

- [ ] [Start with a baseline model](notes/models/start-with-a-baseline-model/README.md) — When is a small tree a useful first model?
- [ ] [Lab 5.3 Find parallel work](notes/models/start-with-a-baseline-model/README.md#lab-53-find-parallel-work) — Parallel computation
- [ ] [Budget a model request](notes/models/budget-a-model-request/README.md) — How much evidence can enter a fixed window?
- [ ] [Lab 5.7 Read a model card](notes/models/budget-a-model-request/README.md#lab-57-read-a-model-card) — Language model variants
- [ ] [Specify the visual output](notes/models/specify-the-visual-output/README.md) — What must a reviewer see to verify a prediction?
- [ ] [Lab 5.4 Compose a search pipeline](notes/models/specify-the-visual-output/README.md#lab-54-compose-a-search-pipeline) — Non-language models
- [ ] [Select a model under constraints](notes/models/select-a-model-under-constraints/README.md) — Which model wins if the highest score misses a hard limit?
- [ ] [Lab 5.5 Screen a family name](notes/models/select-a-model-under-constraints/README.md#lab-55-screen-a-family-name) — NVIDIA model families
- [ ] [Lab 5.6 Probe a brittle explanation](notes/models/select-a-model-under-constraints/README.md#lab-56-probe-a-brittle-explanation) — Robustness and explanations

## 6. NVIDIA AI Enterprise and Blueprints Overview (10%)

- [ ] [Trace a Blueprint to an outcome](notes/enterprise/trace-a-blueprint-to-an-outcome/README.md) — Which parts of a reference design still need an owner?
- [ ] [Lab 6.2 Define a support request](notes/enterprise/trace-a-blueprint-to-an-outcome/README.md#lab-62-define-a-support-request) — Enterprise software scope
- [ ] [Lab 6.6 Choose a serving profile](notes/enterprise/trace-a-blueprint-to-an-outcome/README.md#lab-66-choose-a-serving-profile) — NIM packaging
- [ ] [Trace a request through deployment](notes/enterprise/trace-a-request-through-deployment/README.md) — Where does a healthy container stop being sufficient?
- [ ] [Lab 6.4 Place the private step](notes/enterprise/trace-a-request-through-deployment/README.md#lab-64-place-the-private-step) — Environment boundaries
- [ ] [Connect factory layers to staff time](notes/enterprise/connect-factory-layers-to-staff-time/README.md) — Where should a team invest when drafts arrive quickly but review is slow?
- [ ] [Lab 6.5 Count accepted work](notes/enterprise/connect-factory-layers-to-staff-time/README.md#lab-65-count-accepted-work) — Productivity outcomes

## 7. Physical AI (6%)

- [ ] [Place the physical feedback loop](notes/physical/place-the-physical-feedback-loop/README.md) — What changes when an output moves an object?
- [ ] [Lab 7.3 Separate worlds from actions](notes/physical/place-the-physical-feedback-loop/README.md#lab-73-separate-worlds-from-actions) — Physical AI model roles
- [ ] [Investigate a transfer gap](notes/physical/investigate-a-transfer-gap/README.md) — Why might a virtual trial hide a recurring error?

## 8. Sizing and Configuration (10%)

- [ ] [Fit one worker before scaling](notes/sizing/fit-one-worker-before-scaling/README.md) — Will another replica solve the memory problem?
- [ ] [Lab 8.5 Budget a longer context](notes/sizing/fit-one-worker-before-scaling/README.md#lab-85-budget-a-longer-context) — Compute configuration
- [ ] [Freeze a release and its recovery plan](notes/sizing/freeze-a-release-and-its-recovery-plan/README.md) — What must be versioned to explain a regression?
- [ ] [Lab 8.4 Write a stop condition](notes/sizing/freeze-a-release-and-its-recovery-plan/README.md#lab-84-write-a-stop-condition) — Operating procedures
- [ ] [Time an incident and trace drift](notes/sizing/time-an-incident-and-trace-drift/README.md) — When is a service incident resolved?
- [ ] [Lab 8.6 Follow the slow span](notes/sizing/time-an-incident-and-trace-drift/README.md#lab-86-follow-the-slow-span) — Observability

## Final review

- [ ] [The missing glass exception](cases/glass-exception/README.md) — Correct the loan status, locate the lost clause, compare useful cost and budget a failure.
