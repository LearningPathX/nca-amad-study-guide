# Sizing and Configuration

[NCA-AMAD home](../../README.md) · Domain 8 · 10% · [Browse readings](#study-resources)

**Can the service meet its promise during a failure?** Fit a worker, plan capacity, rehearse a rollback and distinguish a service incident from a change in the input mix.

Start with [Fit one worker before scaling](fit-one-worker-before-scaling/README.md).

1. Budget peak memory before counting workers.
2. Test one lost worker against the service objective.
3. Time recovery with the same client metric that detected impact.

## Try it

Three workers each serve ten requests per second. Demand is 25. Can one be lost?

**Answer.** Only 20 requests per second remain. A fourth equivalent worker is the minimum under even routing and unchanged performance.

<a id="study-resources"></a>

## Explore by topic

### Fit one worker before scaling

Check that one worker can load and handle its peak context. Only then use measured per-worker capacity to estimate replicas.

[Practice lesson](fit-one-worker-before-scaling/README.md) · 10 min

- [NCA-AMAD: Capacity Planning, GPU Memory, and Replica Scaling](https://learningpathx.com/guide/NCA-AMAD/nca-amad-capacity-planning-gpu-memory-and-replica-scaling.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__sizing) *Guide*
- [NCA-AMAD: Diagnosing NIM Memory Failures by Allocation Phase](https://learningpathx.com/guide/NCA-AMAD/nca-amad-diagnosing-nim-memory-failures-by-allocation-phase.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__sizing) *Guide*
- [Model operations](https://learningpathx.com/material/NCA-AMAD/model-operations.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__sizing) *Material*

### Freeze a release and its recovery plan

Record the effective model, tokenizer, prompt, adapter, index, serving profile and evaluation set. Associate each rollout with a tested recovery path.

[Practice lesson](freeze-a-release-and-its-recovery-plan/README.md) · 10 min

- [NCA-AMAD: Model Lifecycle, Rollout, and Operational Runbooks](https://learningpathx.com/guide/NCA-AMAD/nca-amad-model-lifecycle-rollout-and-operational-runbooks.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__sizing) *Guide*
- [NCA-AMAD: A Skills Roadmap with Observable Learning Outcomes](https://learningpathx.com/guide/NCA-AMAD/nca-amad-a-skills-roadmap-with-observable-learning-outcomes.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__sizing) *Guide*

### Time an incident and trace drift

Use the agreed client signal to mark recovery and investigate slower quality shifts with their own evidence.

[Practice lesson](time-an-incident-and-trace-drift/README.md) · 10 min

- [NCA-AMAD: Observability, Drift, and Service-Incident Decisions](https://learningpathx.com/guide/NCA-AMAD/nca-amad-observability-drift-and-service-incident-decisions.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__sizing) *Guide*
- [Operational diagnosis](https://learningpathx.com/material/NCA-AMAD/operational-diagnosis.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__sizing) *Material*
