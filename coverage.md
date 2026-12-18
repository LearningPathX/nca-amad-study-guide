# NCA-AMAD coverage by decision

The IDs follow the order of the topic bullets in [NVIDIA's exam outline](https://www.nvidia.com/en-us/learn/certification/ai-model-application-development-associate/) checked December 18, 2026. LearningPathX assigned the numbers. Practice means one representative decision with inputs and a worked answer. A broad topic can include other techniques. These exercises do not certify operational proficiency.

## 1. Agentic AI (17%)

| ID | Skill | Decision or lab | Scope |
| --- | --- | --- | --- |
| 1.1 | Agent control and runtime | [Choose who directs the search](notes/agents/choose-who-directs-the-search/README.md#practice) | Practice |
| 1.2 | Single call or loop | [Lab 1.2 Remove an unnecessary loop](notes/agents/choose-who-directs-the-search/README.md#lab-12-remove-an-unnecessary-loop) | Practice |
| 1.3 | Tool interfaces and authority | [Check an action before execution](notes/agents/check-an-action-before-execution/README.md#practice) | Practice |
| 1.4 | Feedback and refinement | [Lab 1.4 Isolate a useful revision](notes/agents/measure-useful-agent-work/README.md#lab-14-isolate-a-useful-revision) | Practice |
| 1.5 | Safety before execution | [Find the first unsafe step](notes/agents/find-the-first-unsafe-step/README.md#practice) | Practice |
| 1.6 | Task metrics and resources | [Measure useful agent work](notes/agents/measure-useful-agent-work/README.md#practice) | Practice |
| 1.7 | Execution dependencies | [Order independent checks](notes/agents/order-independent-checks/README.md#practice) | Practice |
| 1.8 | NVIDIA agent tools | [Lab 1.8 Locate a control](notes/agents/find-the-first-unsafe-step/README.md#lab-18-locate-a-control) | Practice |
| 1.9 | Human review | [Lab 1.9 Bind the approval](notes/agents/check-an-action-before-execution/README.md#lab-19-bind-the-approval) | Practice |
| 1.10 | State and context | [Carry state across a pause](notes/agents/carry-state-across-a-pause/README.md#practice) | Practice |
| 1.11 | Worker coordination | [Lab 1.11 Price a handoff](notes/agents/order-independent-checks/README.md#lab-111-price-a-handoff) | Practice |
| 1.12 | Failure traces and guardrails | [Lab 1.12 Separate denial from invention](notes/agents/find-the-first-unsafe-step/README.md#lab-112-separate-denial-from-invention) | Practice |
| 1.13 | Reasoning patterns | [Lab 1.13 Read a decision trace](notes/agents/choose-who-directs-the-search/README.md#lab-113-read-a-decision-trace) | Practice |
| 1.14 | Memory lifetime | [Lab 1.14 Expire a preference](notes/agents/carry-state-across-a-pause/README.md#lab-114-expire-a-preference) | Practice |

## 2. Data Processing and Data Flywheel (17%)

| ID | Skill | Decision or lab | Scope |
| --- | --- | --- | --- |
| 2.1 | Feature availability and reuse | [Rebuild a feature at decision time](notes/data/rebuild-a-feature-at-decision-time/README.md#practice) | Practice |
| 2.2 | Lineage and risk | [Trace a record to its permitted use](notes/data/trace-a-record-to-its-permitted-use/README.md#practice) | Practice |
| 2.3 | Ingestion and transformation | [Lab 2.3 Assign pipeline roles](notes/data/route-incoming-records/README.md#lab-23-assign-pipeline-roles) | Practice |
| 2.4 | Cleaning and labels | [Preserve a label through cleaning](notes/data/preserve-a-label-through-cleaning/README.md#practice) | Practice |
| 2.5 | Privacy and representation | [Lab 2.5 Respect a collection boundary](notes/data/trace-a-record-to-its-permitted-use/README.md#lab-25-respect-a-collection-boundary) | Practice |
| 2.6 | Input structure | [Route incoming records](notes/data/route-incoming-records/README.md#practice) | Practice |
| 2.7 | Application evaluation | [Score a feedback cycle](notes/data/score-a-feedback-cycle/README.md#practice) | Practice |
| 2.8 | Freshness and duplicates | [Lab 2.8 Audit a daily snapshot](notes/data/preserve-a-label-through-cleaning/README.md#lab-28-audit-a-daily-snapshot) | Practice |
| 2.9 | Feedback cycles | [Lab 2.9 Close the feedback loop](notes/data/score-a-feedback-cycle/README.md#lab-29-close-the-feedback-loop) | Practice |
| 2.10 | Workload data flows | [Lab 2.10 Separate three clocks](notes/data/route-incoming-records/README.md#lab-210-separate-three-clocks) | Practice |
| 2.11 | Readiness and reliability | [Lab 2.11 Challenge a sudden gain](notes/data/rebuild-a-feature-at-decision-time/README.md#lab-211-challenge-a-sudden-gain) | Practice |
| 2.12 | Production quality metrics | [Lab 2.12 Choose a denominator](notes/data/score-a-feedback-cycle/README.md#lab-212-choose-a-denominator) | Practice |

## 3. Inference Concepts (15%)

| ID | Skill | Decision or lab | Scope |
| --- | --- | --- | --- |
| 3.1 | Serving and startup | [Locate a cold start](notes/inference/locate-a-cold-start/README.md#practice) | Practice |
| 3.2 | Prompt and generation phases | [Split first token from completion](notes/inference/split-first-token-from-completion/README.md#practice) | Practice |
| 3.3 | Optimization mechanisms | [Lab 3.3 Choose a reuse experiment](notes/inference/split-first-token-from-completion/README.md#lab-33-choose-a-reuse-experiment) | Practice |
| 3.4 | Delivery modes | [Lab 3.4 Pick a delivery contract](notes/inference/locate-a-cold-start/README.md#lab-34-pick-a-delivery-contract) | Practice |
| 3.5 | Serving experiments | [Lab 3.5 Test a serving change](notes/inference/trade-batch-size-for-waiting-time/README.md#lab-35-test-a-serving-change) | Practice |
| 3.6 | Latency and throughput | [Trade batch size for waiting time](notes/inference/trade-batch-size-for-waiting-time/README.md#practice) | Practice |
| 3.7 | Benchmark design | [Price an accepted response](notes/inference/price-an-accepted-response/README.md#practice) | Practice |
| 3.8 | Inference cost | [Lab 3.8 Screen a cheaper GPU](notes/inference/price-an-accepted-response/README.md#lab-38-screen-a-cheaper-gpu) | Practice |

## 4. Model Customization and Fine-Tuning Concepts (14%)

| ID | Skill | Decision or lab | Scope |
| --- | --- | --- | --- |
| 4.1 | Adapter deployment | [Release an adapter safely](notes/customization/release-an-adapter-safely/README.md#practice) | Practice |
| 4.2 | Offline and live validation | [Lab 4.2 Compare cohorts](notes/customization/release-an-adapter-safely/README.md#lab-42-compare-cohorts) | Practice |
| 4.3 | Training signals and methods | [Lab 4.3 Match the training signal](notes/customization/choose-supervision-and-test-for-loss/README.md#lab-43-match-the-training-signal) | Practice |
| 4.4 | Regression risks | [Lab 4.4 Distinguish two regressions](notes/customization/choose-supervision-and-test-for-loss/README.md#lab-44-distinguish-two-regressions) | Practice |
| 4.5 | Training data and approach | [Choose supervision and test for loss](notes/customization/choose-supervision-and-test-for-loss/README.md#practice) | Practice |
| 4.6 | When to tune | [Lab 4.6 Justify a weight update](notes/customization/choose-a-repair-for-the-right-failure/README.md#lab-46-justify-a-weight-update) | Practice |
| 4.7 | Indexing and retrieval | [Recover a missing exception](notes/customization/recover-a-missing-exception/README.md#practice) | Practice |
| 4.8 | Mixed evidence retrieval | [Lab 4.8 Preserve an exact identifier](notes/customization/recover-a-missing-exception/README.md#lab-48-preserve-an-exact-identifier) | Practice |
| 4.9 | Intervention tradeoffs | [Choose a repair for the right failure](notes/customization/choose-a-repair-for-the-right-failure/README.md#practice) | Practice |
| 4.10 | Prompt and output design | [Validate an extracted record](notes/customization/validate-an-extracted-record/README.md#practice) | Practice |

## 5. Models and Model Types (11%)

| ID | Skill | Decision or lab | Scope |
| --- | --- | --- | --- |
| 5.1 | Classical and neural approaches | [Start with a baseline model](notes/models/start-with-a-baseline-model/README.md#practice) | Practice |
| 5.2 | Visual tasks | [Specify the visual output](notes/models/specify-the-visual-output/README.md#practice) | Practice |
| 5.3 | Parallel computation | [Lab 5.3 Find parallel work](notes/models/start-with-a-baseline-model/README.md#lab-53-find-parallel-work) | Practice |
| 5.4 | Non-language models | [Lab 5.4 Compose a search pipeline](notes/models/specify-the-visual-output/README.md#lab-54-compose-a-search-pipeline) | Practice |
| 5.5 | NVIDIA model families | [Lab 5.5 Screen a family name](notes/models/select-a-model-under-constraints/README.md#lab-55-screen-a-family-name) | Practice |
| 5.6 | Robustness and explanations | [Lab 5.6 Probe a brittle explanation](notes/models/select-a-model-under-constraints/README.md#lab-56-probe-a-brittle-explanation) | Practice |
| 5.7 | Language model variants | [Lab 5.7 Read a model card](notes/models/budget-a-model-request/README.md#lab-57-read-a-model-card) | Practice |
| 5.8 | Workload fit | [Select a model under constraints](notes/models/select-a-model-under-constraints/README.md#practice) | Practice |
| 5.9 | Token mechanics | [Budget a model request](notes/models/budget-a-model-request/README.md#practice) | Practice |

## 6. NVIDIA AI Enterprise and Blueprints Overview (10%)

| ID | Skill | Decision or lab | Scope |
| --- | --- | --- | --- |
| 6.1 | Service orchestration | [Trace a request through deployment](notes/enterprise/trace-a-request-through-deployment/README.md#practice) | Practice |
| 6.2 | Enterprise software scope | [Lab 6.2 Define a support request](notes/enterprise/trace-a-blueprint-to-an-outcome/README.md#lab-62-define-a-support-request) | Practice |
| 6.3 | Blueprint selection | [Trace a Blueprint to an outcome](notes/enterprise/trace-a-blueprint-to-an-outcome/README.md#practice) | Practice |
| 6.4 | Environment boundaries | [Lab 6.4 Place the private step](notes/enterprise/trace-a-request-through-deployment/README.md#lab-64-place-the-private-step) | Practice |
| 6.5 | Productivity outcomes | [Lab 6.5 Count accepted work](notes/enterprise/connect-factory-layers-to-staff-time/README.md#lab-65-count-accepted-work) | Practice |
| 6.6 | NIM packaging | [Lab 6.6 Choose a serving profile](notes/enterprise/trace-a-blueprint-to-an-outcome/README.md#lab-66-choose-a-serving-profile) | Practice |
| 6.7 | AI Factory layers | [Connect factory layers to staff time](notes/enterprise/connect-factory-layers-to-staff-time/README.md#practice) | Practice |

## 7. Physical AI (6%)

| ID | Skill | Decision or lab | Scope |
| --- | --- | --- | --- |
| 7.1 | Training and edge execution | [Place the physical feedback loop](notes/physical/place-the-physical-feedback-loop/README.md#practice) | Practice |
| 7.2 | Simulation transfer | [Investigate a transfer gap](notes/physical/investigate-a-transfer-gap/README.md#practice) | Practice |
| 7.3 | Physical AI model roles | [Lab 7.3 Separate worlds from actions](notes/physical/place-the-physical-feedback-loop/README.md#lab-73-separate-worlds-from-actions) | Practice |

## 8. Sizing and Configuration (10%)

| ID | Skill | Decision or lab | Scope |
| --- | --- | --- | --- |
| 8.1 | Lifecycle and versioning | [Freeze a release and its recovery plan](notes/sizing/freeze-a-release-and-its-recovery-plan/README.md#practice) | Practice |
| 8.2 | Monitoring and incident metrics | [Time an incident and trace drift](notes/sizing/time-an-incident-and-trace-drift/README.md#practice) | Practice |
| 8.3 | Capacity and resilience | [Fit one worker before scaling](notes/sizing/fit-one-worker-before-scaling/README.md#practice) | Practice |
| 8.4 | Operating procedures | [Lab 8.4 Write a stop condition](notes/sizing/freeze-a-release-and-its-recovery-plan/README.md#lab-84-write-a-stop-condition) | Practice |
| 8.5 | Compute configuration | [Lab 8.5 Budget a longer context](notes/sizing/fit-one-worker-before-scaling/README.md#lab-85-budget-a-longer-context) | Practice |
| 8.6 | Observability | [Lab 8.6 Follow the slow span](notes/sizing/time-an-incident-and-trace-drift/README.md#lab-86-follow-the-slow-span) | Practice |
