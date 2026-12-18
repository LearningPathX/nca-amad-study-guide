# Model Customization and Fine-Tuning Concepts

[NCA-AMAD home](../../README.md) · Domain 4 · 14% · [Browse readings](#study-resources)

**Where was the correct evidence lost?** Choose among prompting, retrieval and training. Validate the final serving artifact against current and retained tasks.

Start with [Choose a repair for the right failure](choose-a-repair-for-the-right-failure/README.md).

1. Supply the correct evidence manually.
2. Inspect candidates, context and output separately.
3. Consider a weight update only for a demonstrated behavior gap.

## Try it

A correct paragraph is retrieved but an output validator accepts the wrong date. Should the index be rebuilt first?

**Answer.** Check the exact prompt and date validation first. The correct passage already reached retrieval.

<a id="study-resources"></a>

## Explore by topic

### Choose a repair for the right failure

Retrieve the current rule with its revision. Reserve training for a recurring behavior that persists with good instructions and complete evidence.

[Practice lesson](choose-a-repair-for-the-right-failure/README.md) · 10 min

- [NCA-AMAD: Choosing Prompting, Retrieval, or Fine-Tuning](https://learningpathx.com/guide/NCA-AMAD/nca-amad-choosing-prompting-retrieval-or-fine-tuning.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__customization) *Guide*
- [Model customization](https://learningpathx.com/material/NCA-AMAD/model-customization.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__customization) *Material*

### Validate an extracted record

Check each field against evidence and give the model an explicit way to report missing values.

[Practice lesson](validate-an-extracted-record/README.md) · 8 min

- [NCA-AMAD: Prompt Design, Structured Output, and Optimization](https://learningpathx.com/guide/NCA-AMAD/nca-amad-prompt-design-structured-output-and-optimization.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__customization) *Guide*
- [Retrieval and controlled generation](https://learningpathx.com/material/NCA-AMAD/retrieval-and-controlled-generation.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__customization) *Material*

### Recover a missing exception

Follow the evidence through extraction, chunking, indexing, retrieval and final context selection. Repair the first stage that loses it.

[Practice lesson](recover-a-missing-exception/README.md) · 10 min

- [NCA-AMAD: RAG Ingestion, Chunking, and Index Readiness](https://learningpathx.com/guide/NCA-AMAD/nca-amad-rag-ingestion-chunking-and-index-readiness.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__customization) *Guide*
- [NCA-AMAD: Semantic and Hybrid Retrieval with Optional Reranking](https://learningpathx.com/guide/NCA-AMAD/nca-amad-semantic-and-hybrid-retrieval-with-optional-reranking.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__customization) *Guide*

### Choose supervision and test for loss

Match the label to the intended behavior and reserve independent tests for both the new task and earlier skills.

[Practice lesson](choose-supervision-and-test-for-loss/README.md) · 12 min

- [NCA-AMAD: Supervised and Parameter-Efficient Tuning with Data and Risk Controls](https://learningpathx.com/guide/NCA-AMAD/nca-amad-supervised-and-parameter-efficient-tuning-with-data-and-risk-controls.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__customization) *Guide*
- [NCA-AMAD: Feedback Alignment and Distillation Method Choices](https://learningpathx.com/guide/NCA-AMAD/nca-amad-feedback-alignment-and-distillation-method-choices.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__customization) *Guide*

### Release an adapter safely

Test the exact artifact and route that will serve requests, including its tokenizer and inference precision.

[Practice lesson](release-an-adapter-safely/README.md) · 10 min

- [NCA-AMAD: Adapter Serving, Model Merging, and Release Validation](https://learningpathx.com/guide/NCA-AMAD/nca-amad-adapter-serving-model-merging-and-release-validation.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__customization) *Guide*
