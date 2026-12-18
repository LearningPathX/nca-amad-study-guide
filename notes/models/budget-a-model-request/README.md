# Budget a model request

[NCA-AMAD](../../../README.md) / [Models and Model Types](../README.md) · Practice lesson · 10 min

**How much evidence can enter a fixed window?** Reserve space for instructions, tools, the query and the output before allocating tokens to documents.

[Lab 5.7](#lab-57-read-a-model-card)

## Core concepts

Tokens are model-specific units. Embeddings represent them as vectors, contextual processing changes their representations and autoregressive decoding conditions later choices on earlier ones. Count with the target tokenizer. A character count is a poor substitute.

A dense model uses the same main parameter blocks for each token. A mixture of experts routes a token to selected experts. Active parameter count says little about the total weights that must be available. Also check whether a general foundation model has been adapted for instructions or a specialized task and whether its license permits your use.

## Worked example

In a shared 4,096-token budget, 600 instructions, 300 query tokens and 700 reserved output tokens leave 2,496. Three 900-token excerpts do not fit. Keep the two relevant ones and preserve necessary exceptions.

## Practice

An 8,192-token window includes 900 system tokens, 500 tool tokens, a 192-token question and 1,200 reserved output tokens. How many whole 1,000-token passages fit? Give a failure mode of blind trimming.

**Answer key**

5,400 tokens remain, so five whole passages fit. Truncating the last one could remove a qualification. Rank complete evidence units and count the final serialized request again.

### Lab 5.7 Read a model card

**Your turn.** One candidate is a small dense instruction model. Another is a larger base mixture of experts with fewer active weights per token. Which facts are still needed for a constrained assistant?

**Lab answer 5.7**

Check instruction following, reasoning quality, total resident memory, license, context and measured latency. Sparse activation reduces some computation while inactive weights may still require storage. Base versus tuned, open versus proprietary and general versus specialized are independent choices.

## References

- [NCA-AMAD: Tokens, Context Windows, and Autoregressive Generation](https://learningpathx.com/guide/NCA-AMAD/nca-amad-tokens-context-windows-and-autoregressive-generation.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__budget-a-model-request) *Guide*
- [NCA-AMAD: Language Model Families and Workload Fit](https://learningpathx.com/guide/NCA-AMAD/nca-amad-language-model-families-and-workload-fit.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__budget-a-model-request) *Guide*
