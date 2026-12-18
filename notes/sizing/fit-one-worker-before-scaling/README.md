# Fit one worker before scaling

[NCA-AMAD](../../../README.md) / [Sizing and Configuration](../README.md) · Practice lesson · 10 min

**Will another replica solve the memory problem?** Check that one worker can load and handle its peak context. Only then use measured per-worker capacity to estimate replicas.

[Lab 8.5](#lab-85-budget-a-longer-context)

## Core concepts

Add resident weights, runtime allocations, peak KV cache and reserve in the same units. Vertical scaling changes resources per worker. Horizontal scaling adds workers. Replicas normally repeat weights, so adding identical undersized workers leaves startup broken.

For each limit, divide demand by tested worker capacity and round up. Take the larger requirement, then add the failure allowance. Validate this estimate under representative traffic. In a shared cluster, check schedulable devices and Run:ai allocation rules as well as the physical inventory.

## Worked example

A 24 GiB device needs 15 for weights, 4 for runtime, 4 for cache and 2 for reserve. The total is 25 GiB. A second independent copy still needs 25 GiB on its own device. Look at the allocation phase before changing batch size.

## Practice

A fitted worker sustains 12 requests/s within the latency target at 8 concurrent requests. Demand is 31 requests/s and 26 concurrent requests. Assume even routing. How many workers must remain available and how many cover one failure?

**Answer key**

Rate needs three workers and concurrency needs four. Keep four available and provision five to tolerate one loss. Validate routing and tail latency under failure. Rate alone would undercount.

### Lab 8.5 Budget a longer context

**Your turn.** A 32 GiB worker spends 21 GiB on fixed allocations and reserves 3. Each active sequence needs 2 GiB at the current maximum length and 4 at the proposed limit. Estimate both caps.

**Lab answer 8.5**

Eight GiB remains, fitting four or two sequences respectively. Recheck batch, precision, memory peaks and latency. Scheduling systems such as Run:ai can manage allocation and quota, but a quota does not reduce per-sequence memory.

## References

- [NCA-AMAD: Capacity Planning, GPU Memory, and Replica Scaling](https://learningpathx.com/guide/NCA-AMAD/nca-amad-capacity-planning-gpu-memory-and-replica-scaling.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__fit-one-worker-before-scaling) *Guide*
- [NCA-AMAD: Diagnosing NIM Memory Failures by Allocation Phase](https://learningpathx.com/guide/NCA-AMAD/nca-amad-diagnosing-nim-memory-failures-by-allocation-phase.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__fit-one-worker-before-scaling) *Guide*
- [Model operations](https://learningpathx.com/material/NCA-AMAD/model-operations.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__fit-one-worker-before-scaling) *Material*
