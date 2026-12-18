# Trade batch size for waiting time

[NCA-AMAD](../../../README.md) / [Inference Concepts](../README.md) · Practice lesson · 10 min

**When does a larger batch hurt service?** Reject configurations that break the client deadline before comparing total output.

[Lab 3.5](#lab-35-test-a-serving-change)

## Core concepts

Batching amortizes work across requests. Waiting to form a batch can hurt a sparse queue even when saturated throughput improves. Streaming reveals tokens earlier, while the last token can still arrive late. Measure both at the intended arrival rate.

The 95th percentile (p95) describes the tail of observed response times. A low median can coexist with a failing p95. For an optimized inference engine such as TensorRT-LLM, keep the same client pacing and measure beyond warmup. A precision change may reduce memory traffic while altering answer quality.

## Worked example

A small batch completes 30 jobs per second at 140 ms p95. A larger batch reaches 44 at 280 ms. For a 200 ms p95 ceiling, only the smaller one qualifies. A nightly queue could prefer the larger one.

## Practice

At matched quality, X serves 38 jobs/s at 190 ms p95 and Y serves 55 at 270 ms. The service needs 40 jobs/s and p95 below 250 ms. Choose a release and the next trial.

**Answer key**

Neither clears both gates. X lacks capacity and Y is too slow. Try an intermediate batch under the same arrival trace and record tail latency again. Averaging the two runs describes no tested service.

### Lab 3.5 Test a serving change

**Your turn.** A TensorRT-LLM deployment changes batching, precision and streaming at once. First token time drops, completion stays flat and accuracy falls. Design a useful comparison.

**Lab answer 3.5**

Return to the baseline and vary one factor per run on the same prompts. Compare accuracy under each precision, client first and last tokens under streaming and throughput at fixed load under batching. The combined run cannot establish cause.

## References

- [NCA-AMAD: Queues, Batching, and Token Streaming Tradeoffs](https://learningpathx.com/guide/NCA-AMAD/nca-amad-queues-batching-and-token-streaming-tradeoffs.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__trade-batch-size-for-waiting-time) *Guide*
- [NCA-AMAD: Speculative Decoding and Parallel Inference Choices](https://learningpathx.com/guide/NCA-AMAD/nca-amad-speculative-decoding-and-parallel-inference-choices.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__trade-batch-size-for-waiting-time) *Guide*
