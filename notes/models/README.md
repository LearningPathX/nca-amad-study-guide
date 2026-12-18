# Models and Model Types

[NCA-AMAD home](../../README.md) · Domain 5 · 11% · [Browse readings](#study-resources)

**What output would count as success?** Select a representation, budget context and compare model families against the constraints that matter to a reviewer.

Start with [Start with a baseline model](start-with-a-baseline-model/README.md).

1. Specify the output unit and scoring rule.
2. Remove infeasible candidates.
3. Test difficult slices and perturbations.

## Try it

A camera must count and locate labels. Does a single yes or no answer suffice?

**Answer.** No. Request per-instance locations and compare counts and positions against annotated frames.

<a id="study-resources"></a>

## Explore by topic

### Start with a baseline model

Start with the simplest credible model for the available representation and compare it on the actual decision.

[Practice lesson](start-with-a-baseline-model/README.md) · 10 min

- [NCA-AMAD: Classical Models, Neural Networks, and Parallel Computation](https://learningpathx.com/guide/NCA-AMAD/nca-amad-classical-models-neural-networks-and-parallel-computation.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__models) *Guide*
- [Model mechanisms and outputs](https://learningpathx.com/material/NCA-AMAD/model-mechanisms-and-outputs.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__models) *Material*

### Budget a model request

Reserve space for instructions, tools, the query and the output before allocating tokens to documents.

[Practice lesson](budget-a-model-request/README.md) · 10 min

- [NCA-AMAD: Tokens, Context Windows, and Autoregressive Generation](https://learningpathx.com/guide/NCA-AMAD/nca-amad-tokens-context-windows-and-autoregressive-generation.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__models) *Guide*
- [NCA-AMAD: Language Model Families and Workload Fit](https://learningpathx.com/guide/NCA-AMAD/nca-amad-language-model-families-and-workload-fit.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__models) *Guide*

### Specify the visual output

Choose the output unit first. A category, a box, a pixel mask and a transcription support different checks.

[Practice lesson](specify-the-visual-output/README.md) · 10 min

- [NCA-AMAD: Vision, Retrieval, and Multimodal Model Roles](https://learningpathx.com/guide/NCA-AMAD/nca-amad-vision-retrieval-and-multimodal-model-roles.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__models) *Guide*

### Select a model under constraints

Filter candidates by input, deployment rights, memory and service targets. Rank the survivors on workload-specific quality.

[Practice lesson](select-a-model-under-constraints/README.md) · 12 min

- [NCA-AMAD: Model Evaluation and Selection Under Application Constraints](https://learningpathx.com/guide/NCA-AMAD/nca-amad-model-evaluation-and-selection-under-application-constraints.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__models) *Guide*
- [Variant and workload fit](https://learningpathx.com/material/NCA-AMAD/variant-and-workload-fit.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__models) *Material*
