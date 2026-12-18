# Choose a repair for the right failure

[NCA-AMAD](../../../README.md) / [Model Customization and Fine-Tuning Concepts](../README.md) · Practice lesson · 10 min

**Should a changing rule be learned in the weights?** Retrieve the current rule with its revision. Reserve training for a recurring behavior that persists with good instructions and complete evidence.

[Lab 4.6](#lab-46-justify-a-weight-update)

## Core concepts

A prompt is cheap to revise but consumes context on every request. Retrieval adds indexing and query work while making evidence replaceable. Fine-tuning changes behavior through examples and adds training, evaluation and release obligations.

Run a small diagnostic matrix. First ask the question without extra context. Next supply the correct passage. Finally supply the same passage and a worked format example. Improvement at the second step points toward evidence access. Improvement only at the third step suggests an instruction or demonstration problem. Confirm the result on unseen questions.

## Worked example

A directory gives last year's closing date and writes the right address in the wrong field. Replace the obsolete indexed notice, then constrain the address schema. Combining both into a training job would make the next date change costly.

## Practice

A handbook changes weekly. With the current page supplied, the model answers accurately but uses paragraphs. Users need three fields. Propose two interventions and a test that separates them.

**Answer key**

Retrieve the effective page and ask for the required fields with validation. Test formatting on a frozen correct page, then test revision selection independently. A perfect schema can contain an old fact.

### Lab 4.6 Justify a weight update

**Your turn.** A team has three disputed labels for a persistent style problem. Is a training job justified? Specify what would change the decision.

**Lab answer 4.6**

Resolve the rubric and try examples in the prompt first. Collect diverse approved pairs and a separate test set. Consider training when repeatable errors remain and a stable target warrants changing weights.

## References

- [NCA-AMAD: Choosing Prompting, Retrieval, or Fine-Tuning](https://learningpathx.com/guide/NCA-AMAD/nca-amad-choosing-prompting-retrieval-or-fine-tuning.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__choose-a-repair-for-the-right-failure) *Guide*
- [Model customization](https://learningpathx.com/material/NCA-AMAD/model-customization.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__choose-a-repair-for-the-right-failure) *Material*
