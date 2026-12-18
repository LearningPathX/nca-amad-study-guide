# Validate an extracted record

[NCA-AMAD](../../../README.md) / [Model Customization and Fine-Tuning Concepts](../README.md) · Practice lesson · 8 min

**Can a well-formed record still be wrong?** Check each field against evidence and give the model an explicit way to report missing values.

## Core concepts

A system instruction defines the task. A zero-shot prompt supplies no examples. Few-shot examples can demonstrate exceptions such as an absent date. A request for stepwise reasoning cannot substitute for verifiable fields. Require a short evidence span and validate it independently.

Separate schema checks from factual checks. A schema can require a field, type or allowed value. A factual check asks whether the quoted evidence actually supports the field. Compare prompt variants with the same model and test documents. Include ambiguous cases, count invented values and measure the cost of examples in tokens.

For this exercise, accept a date only when the evidence explicitly connects it to closure. A useful comparison set contains all three cases below.

| Source fragment | Expected end date | Reason |
| --- | --- | --- |
| Opens May 3 and closes May 8 | May 8 | Explicit closure |
| From May 3 until further notice | null | No fixed end |
| Last year closed May 8. This year pending. | null | Different period |

## Worked example

A card says opened May 6. The requested field is closing date. A valid date string of May 6 is a semantic error. Give a missing-date example and test whether the extraction preserves the distinction on new cards.

## Practice

The source says “Display B opens June 2. End date pending.” A parser accepts an object with end date June 2. Write a better output contract and a check for regression.

**Answer key**

Require a nullable end date plus a supporting phrase. Return null with “End date pending”. Test unseen cards with both dates and reversed sentence order. Reject a date supported only by an opening statement. Track false fills as well as missing valid dates.

## References

- [NCA-AMAD: Prompt Design, Structured Output, and Optimization](https://learningpathx.com/guide/NCA-AMAD/nca-amad-prompt-design-structured-output-and-optimization.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__validate-an-extracted-record) *Guide*
- [Retrieval and controlled generation](https://learningpathx.com/material/NCA-AMAD/retrieval-and-controlled-generation.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__validate-an-extracted-record) *Material*
