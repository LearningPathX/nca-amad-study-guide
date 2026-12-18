# Locate a cold start

[NCA-AMAD](../../../README.md) / [Inference Concepts](../README.md) · Practice lesson · 10 min

**Why is the first request slow after idle time?** Measure the wait before a ready worker accepts the request separately from model computation.

[Lab 3.4](#lab-34-pick-a-delivery-contract)

## Core concepts

A gateway routes callers to eligible endpoints and can hide provider differences. The serving layer loads weights and schedules requests. A deployment such as NVIDIA Dynamo can coordinate distributed inference. Scaling from zero trades idle cost for startup delay.

Measure three clocks on the same request. The queue clock ends at admission, the visibility clock ends at the first useful output and the completion clock ends when the full result passes validation. A batch client may care mainly about the last clock. A chat user notices all three.

## Worked example

A request spends 30 ms in routing, 2,400 ms waiting for a worker and 180 ms generating the first token. The first visible token takes 2,610 ms with negligible transport time. Optimizing the router alone can save at most 30 ms.

## Practice

Idle requests wait 8 seconds for loading. Warm requests finish in 0.7 seconds. A service must finish within 2 seconds even after idle periods. Name a candidate change and a test.

**Answer key**

Keep warm capacity or prewarm before predictable bursts. Replay after a full idle interval and measure client completion plus idle cost. A new replica started only after arrival will miss this target.

### Lab 3.4 Pick a delivery contract

**Your turn.** Route an overnight archive, an interactive draft and a signed classification that is valid only when complete.

**Lab answer 3.4**

Batch the archive by its deadline, stream the draft if incremental text helps and return the complete validated classification in real time. A partial label cannot authorize downstream work.

## References

- [NCA-AMAD: Inference Serving Layers and Request Modes](https://learningpathx.com/guide/NCA-AMAD/nca-amad-inference-serving-layers-and-request-modes.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__locate-a-cold-start) *Guide*
- [Serving architecture](https://learningpathx.com/material/NCA-AMAD/serving-architecture.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__locate-a-cold-start) *Material*
