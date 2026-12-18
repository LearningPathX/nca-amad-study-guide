# Freeze a release and its recovery plan

[NCA-AMAD](../../../README.md) / [Sizing and Configuration](../README.md) · Practice lesson · 10 min

**What must be versioned to explain a regression?** Record the effective model, tokenizer, prompt, adapter, index, serving profile and evaluation set. Associate each rollout with a tested recovery path.

[Lab 8.4](#lab-84-write-a-stop-condition)

## Core concepts

Release decisions depend on the whole application. Data drift can trigger evaluation. Retraining needs evidence that the learned behavior is at fault. A stale search index needs a data repair even when the model is unchanged.

A runbook describes repeatable operator actions and their success checks. An investigation playbook helps the team choose the next diagnostic step when the cause is uncertain. Keep both connected to the monitoring alert and record who can stop a rollout or resume it.

## Worked example

A candidate changes only the manual index. Current-rule questions improve but historical queries lose dated clauses. Restore the previous approved retrieval route for affected traffic and test a revision-aware selector before expansion.

## Practice

A rollout changes both model and index. Errors rise on archived queries. Specify a comparison that separates the two changes and a recovery test.

**Answer key**

Replay old and new models against old and new compatible index snapshots on the same dated questions. Compare retrieved IDs before answers. Restore the approved combination and verify actual served versions plus corrected outputs. A registry label alone cannot prove recovery.

### Lab 8.4 Write a stop condition

**Your turn.** Policy stops a pilot after two wrong revisions in any ten reviewed answers. The last ten contain two. Write the operator sequence and evidence for resuming.

**Lab answer 8.4**

Pause expansion, record sample IDs and versions, notify the owner and use the recovery runbook. Resume only after the owner verifies the corrected route and a fresh passing window. Keep the investigation playbook separate from the exact recovery steps.

## References

- [NCA-AMAD: Model Lifecycle, Rollout, and Operational Runbooks](https://learningpathx.com/guide/NCA-AMAD/nca-amad-model-lifecycle-rollout-and-operational-runbooks.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__freeze-a-release-and-its-recovery-plan) *Guide*
- [NCA-AMAD: A Skills Roadmap with Observable Learning Outcomes](https://learningpathx.com/guide/NCA-AMAD/nca-amad-a-skills-roadmap-with-observable-learning-outcomes.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__freeze-a-release-and-its-recovery-plan) *Guide*
