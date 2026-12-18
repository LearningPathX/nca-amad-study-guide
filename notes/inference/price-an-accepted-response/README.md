# Price an accepted response

[NCA-AMAD](../../../README.md) / [Inference Concepts](../README.md) · Practice lesson · 10 min

**Which results belong in the cost denominator?** Charge the entire observation window and count only responses that meet the declared quality and timing rules.

[Lab 3.8](#lab-38-screen-a-cheaper-gpu)

## Core concepts

Fix input and output lengths, traffic mix, concurrency and warmup. Count attempts, errors and successful completions separately. Report client time to first token, completion percentiles and useful throughput. Precision can reduce weight storage while leaving runtime and cache costs.

For two overlapping failure categories, subtract their intersection once from their sum. Divide accepted completions by elapsed time for useful throughput and total spend by accepted completions for unit cost. With no accepted responses, report zero useful throughput and leave unit cost undefined. For a first memory estimate multiply parameter count by stored bytes per parameter.

## Worked example

A ten-minute run costs $6 for 300 outputs. Thirty are late, including ten of the twenty incorrect outputs. Exclude 30 + 20 − 10 = 40. The 260 useful results cost about 2.31 cents each.

## Practice

Over 120 seconds, 600 attempts yield 570 complete answers, including 40 late and 15 wrong with five in both groups. The run costs $10.40. Compute useful rate and cost.

**Answer key**

Remove 50 distinct failures from 570 to get 520. Throughput is 4.33 useful answers/s and cost is $0.02 each. Charging only the time spent on successes would omit failed work.

### Lab 3.8 Screen a cheaper GPU

**Your turn.** Model A has 8 billion weights at two bytes each on a 20 GB device. B stores them at one byte on a 12 GB device. Both require 5 GB beyond weights. Use decimal units. Which fits?

**Lab answer 3.8**

Neither fits. A needs 21 GB and B needs 13 GB. A lower hourly price cannot compensate for a failed fit. Recheck quality, context length and token demand after changing the configuration.

## References

- [NCA-AMAD: Inference Benchmark Design, Metrics, and Cost Assumptions](https://learningpathx.com/guide/NCA-AMAD/nca-amad-inference-benchmark-design-metrics-and-cost-assumptions.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__price-an-accepted-response) *Guide*
- [NCA-AMAD: Inference Precision and GPU Weight-Memory Budgets](https://learningpathx.com/guide/NCA-AMAD/nca-amad-inference-precision-and-gpu-weight-memory-budgets.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__price-an-accepted-response) *Guide*
- [Performance decisions](https://learningpathx.com/material/NCA-AMAD/performance-decisions.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__price-an-accepted-response) *Material*
