# Data Processing and Data Flywheel

[NCA-AMAD home](../../README.md) · Domain 2 · 17% · [Browse readings](#study-resources)

**Can the team reproduce yesterday's decision?** Rebuild a feature, review labels and permissions, then turn biased feedback into an independent evaluation.

Start with [Route incoming records](route-incoming-records/README.md).

1. Write down the observation time and the prediction time.
2. Trace the allowed uses of each derived record.
3. Keep the next evaluation independent of the repair.

## Try it

An accurate training row contains the final disposition of the ticket it predicts. Keep it?

**Answer.** Use the disposition as a reviewed target only. It was unavailable as an input when the ticket arrived.

<a id="study-resources"></a>

## Explore by topic

### Route incoming records

Choose a representation for each source and define when its consumer can trust the result.

[Practice lesson](route-incoming-records/README.md) · 12 min

- [NCA-AMAD: Batch and Streaming Data Paths for AI Workloads](https://learningpathx.com/guide/NCA-AMAD/nca-amad-batch-and-streaming-data-paths-for-ai-workloads.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__data) *Guide*
- [Data inputs and controls](https://learningpathx.com/material/NCA-AMAD/data-inputs-and-controls.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__data) *Material*

### Rebuild a feature at decision time

Recreate the features with the same cutoff, availability rules and units as the live decision.

[Practice lesson](rebuild-a-feature-at-decision-time/README.md) · 10 min

- [NCA-AMAD: Exploratory Analysis, Feature Engineering, and Feature Stores](https://learningpathx.com/guide/NCA-AMAD/nca-amad-exploratory-analysis-feature-engineering-and-feature-stores.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__data) *Guide*

### Preserve a label through cleaning

Test each transformation against a pair of records whose labels must remain different.

[Practice lesson](preserve-a-label-through-cleaning/README.md) · 10 min

- [NCA-AMAD: Data Curation, Labeling, and Quality Acceptance](https://learningpathx.com/guide/NCA-AMAD/nca-amad-data-curation-labeling-and-quality-acceptance.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__data) *Guide*

### Trace a record to its permitted use

Keep a lineage chain from source revision to transformation, approved use, evaluation split and deployed artifact.

[Practice lesson](trace-a-record-to-its-permitted-use/README.md) · 10 min

- [NCA-AMAD: Data Governance, Privacy, and Provenance Boundaries](https://learningpathx.com/guide/NCA-AMAD/nca-amad-data-governance-privacy-and-provenance-boundaries.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__data) *Guide*

### Score a feedback cycle

Evaluate the decisions users need on an independent local set, including rare cases and abstentions.

[Practice lesson](score-a-feedback-cycle/README.md) · 12 min

- [Evaluation and flywheels](https://learningpathx.com/material/NCA-AMAD/evaluation-and-flywheels.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__data) *Material*
- [NCA-AMAD: A Data Flywheel Case from Feedback to Reviewed Promotion](https://learningpathx.com/guide/NCA-AMAD/nca-amad-a-data-flywheel-case-from-feedback-to-reviewed-promotion.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__data) *Guide*
