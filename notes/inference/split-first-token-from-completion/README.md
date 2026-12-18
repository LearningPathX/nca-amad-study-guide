# Split first token from completion

[NCA-AMAD](../../../README.md) / [Inference Concepts](../README.md) · Practice lesson · 10 min

**Which phase changed when a longer prompt slowed the first word?** Separate queueing and prefill from repeated decoding before choosing an optimization.

[Lab 3.3](#lab-33-choose-a-reuse-experiment)

## Core concepts

Prefill processes the input and builds attention state. Decode extends the output token by token. The key and value cache grows with retained context and active sequences. Disaggregating these phases can help scale them separately but moving state also takes time.

Prefix reuse can skip repeated work when the initial tokens and compatible model state match within a permitted cache scope. Speculative decoding proposes several tokens and has the target verify them. Low acceptance can erase the gain. Tensor parallelism divides work within layers across devices, adding synchronization. These techniques address different parts of the trace.

For a response with at least two tokens, subtract the first-token time from the completion time and divide by the number of remaining tokens. This estimates mean client-visible spacing when tokens arrive individually. Buffered chunks can hide actual model timing.

## Worked example

A warm request has 50 ms of waiting and 150 ms until its first token after admission. Nine more tokens at 20 ms each finish at 380 ms. Doubling the initial wait adds 50 ms to both first and last token times.

## Practice

Two 11-token responses finish in 600 and 950 ms. First tokens arrive at 100 and 450 ms. Compare mean time per subsequent token and identify the next measurement.

**Answer key**

Both average 50 ms across ten gaps. The extra 350 ms occurs before visible output. Separate queue, input length, prefill and transport before blaming decode. Dividing by eleven counts the first token twice.

### Lab 3.3 Choose a reuse experiment

**Your turn.** A shared 2,000-token prefix precedes unique questions. A second workload uses unique prefixes and long replies. Suggest an optimization for each and one cost.

**Lab answer 3.3**

Test compatible prefix KV reuse on the first and measure memory pressure. For the second, test speculative decoding with target verification and measure draft acceptance and overhead. If weights require tensor parallelism, include inter-device communication in both baselines.

## References

- [NCA-AMAD: Prefill, Decode, KV Reuse, and Disaggregated Serving](https://learningpathx.com/guide/NCA-AMAD/nca-amad-prefill-decode-kv-reuse-and-disaggregated-serving.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__split-first-token-from-completion) *Guide*
