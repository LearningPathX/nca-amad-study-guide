# Inference Concepts

[NCA-AMAD home](../../README.md) · Domain 3 · 15% · [Browse readings](#study-resources)

**Why did the first word arrive sooner but the job finish later?** Separate admission, prefill, decoding and delivery. Use matched traffic to compare serving changes and useful cost.

Start with [Locate a cold start](locate-a-cold-start/README.md).

1. Measure from the client's clock.
2. Compare identical request shapes at equal load.
3. Reject failed quality or latency limits before comparing price.

## Try it

A first token arrives 200 ms sooner and the remaining output takes 500 ms longer. What changed?

**Answer.** The client sees progress earlier but waits 300 ms longer for completion.

<a id="study-resources"></a>

## Explore by topic

### Locate a cold start

Measure the wait before a ready worker accepts the request separately from model computation.

[Practice lesson](locate-a-cold-start/README.md) · 10 min

- [NCA-AMAD: Inference Serving Layers and Request Modes](https://learningpathx.com/guide/NCA-AMAD/nca-amad-inference-serving-layers-and-request-modes.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__inference) *Guide*
- [Serving architecture](https://learningpathx.com/material/NCA-AMAD/serving-architecture.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__inference) *Material*

### Split first token from completion

Separate queueing and prefill from repeated decoding before choosing an optimization.

[Practice lesson](split-first-token-from-completion/README.md) · 10 min

- [NCA-AMAD: Prefill, Decode, KV Reuse, and Disaggregated Serving](https://learningpathx.com/guide/NCA-AMAD/nca-amad-prefill-decode-kv-reuse-and-disaggregated-serving.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__inference) *Guide*

### Trade batch size for waiting time

Reject configurations that break the client deadline before comparing total output.

[Practice lesson](trade-batch-size-for-waiting-time/README.md) · 10 min

- [NCA-AMAD: Queues, Batching, and Token Streaming Tradeoffs](https://learningpathx.com/guide/NCA-AMAD/nca-amad-queues-batching-and-token-streaming-tradeoffs.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__inference) *Guide*
- [NCA-AMAD: Speculative Decoding and Parallel Inference Choices](https://learningpathx.com/guide/NCA-AMAD/nca-amad-speculative-decoding-and-parallel-inference-choices.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__inference) *Guide*

### Price an accepted response

Charge the entire observation window and count only responses that meet the declared quality and timing rules.

[Practice lesson](price-an-accepted-response/README.md) · 10 min

- [NCA-AMAD: Inference Benchmark Design, Metrics, and Cost Assumptions](https://learningpathx.com/guide/NCA-AMAD/nca-amad-inference-benchmark-design-metrics-and-cost-assumptions.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__inference) *Guide*
- [NCA-AMAD: Inference Precision and GPU Weight-Memory Budgets](https://learningpathx.com/guide/NCA-AMAD/nca-amad-inference-precision-and-gpu-weight-memory-budgets.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__inference) *Guide*
- [Performance decisions](https://learningpathx.com/material/NCA-AMAD/performance-decisions.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__inference) *Material*
