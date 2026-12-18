# Measure useful agent work

[NCA-AMAD](../../../README.md) / [Agentic AI](../README.md) · Practice lesson · 10 min

**Does a higher answer score justify another tool call?** Count verified completions over the same request population and charge failed attempts to the workflow that produced them.

[Lab 1.4](#lab-14-isolate-a-useful-revision)

## Core concepts

An evaluator can score fluent answers while missing abandoned tasks. Record completion, correctness, tokens, elapsed time and cost for every attempt. Compare recurring failure types on a held-out sample before changing the model or prompt.

For a fair comparison, pair attempts by task ID. Mark four groups — both correct, only baseline correct, only candidate correct and neither correct. A net gain can hide a regression on a critical group. Compare elapsed time per user task as well as tokens per verified success.

## Worked example

A baseline uses 12,000 tokens for 30 correct completions out of 40. A reviewer raises this to 32 using 19,200 tokens. Cost in tokens per success rises from 400 to 600. The two recovered jobs cost 7,200 additional tokens in total.

## Practice

For 100 jobs, A completes 80 correctly using 40,000 tokens. B completes 90 correctly using 54,000 tokens. Require at least 85 successes and at most 580 tokens per success. Select a release.

**Answer key**

Neither qualifies. A costs 500 per success but misses the count. B reaches 90 but costs 600. Dividing B by 100 would price an attempt and hide the failure.

### Lab 1.4 Isolate a useful revision

**Your turn.** Six failed searches use a full sentence where the tool needs a catalog ID. Propose one change and a comparison that detects harm.

**Lab answer 1.4**

Add an ID extraction and validation step while freezing model and search index. Replay matched unseen cases with valid and missing IDs. Compare successful lookups, false matches, latency and tokens before adoption.

## References

- [NCA-AMAD: Reading Agent Evaluation Results and Refining a Workflow](https://learningpathx.com/guide/NCA-AMAD/nca-amad-reading-agent-evaluation-results-and-refining-a-workflow.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__measure-useful-agent-work) *Guide*
