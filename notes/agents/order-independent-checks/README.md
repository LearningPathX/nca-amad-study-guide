# Order independent checks

[NCA-AMAD](../../../README.md) / [Agentic AI](../README.md) · Practice lesson · 10 min

**Which tasks may share a start time?** Draw the dependencies before assigning workers. Parallel reads help only when neither relies on the other's output.

[Lab 1.11](#lab-111-price-a-handoff)

## Core concepts

A coordinator should identify the object and revision once, delegate narrow tasks and join results on both fields. Capture failure as an explicit result. Keep a single owner for any final action. Overlapping workers can double tool charges and disagree about state.

Draw one arrow for each required input. Add the times along a dependent chain, and take the longest branch at a join when independent workers can run concurrently. Include handoff, reconciliation and the cost of abandoned calls. Two agents that must wait for one another gain little from being separate.

## Worked example

A gallery verifies insurance in 4 seconds and display rights in 6 seconds against the same frozen loan. Using independent services in parallel takes 6 seconds before overhead. A 2 second review still follows both, giving 8 seconds instead of 12.

## Practice

First resolve a print edition in 2 seconds. Then check rights in 5 and condition in 3. Final review takes 1. Draw the fastest valid sequence with zero overhead. What if condition cites another edition?

**Answer key**

Resolve, run both checks, then review. The critical path takes 2 + 5 + 1 = 8 seconds. Reject the mismatched result and repeat that check against the resolved edition. An early finish does not cure a bad join.

### Lab 1.11 Price a handoff

**Your turn.** One agent reads two independent notes in 3 seconds each. Two specialists take 3 seconds in parallel plus 4 seconds to reconcile. Quality is equal. Choose a design.

**Lab answer 1.11**

Keep one agent. Six seconds beats seven with less coordination. Revisit specialization if distinct permissions or measurable quality gains justify it.

## References

- [NCA-AMAD: Single-Agent and Multi-Agent Coordination Choices](https://learningpathx.com/guide/NCA-AMAD/nca-amad-single-agent-and-multi-agent-coordination-choices.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__order-independent-checks) *Guide*
- [Controls and orchestration](https://learningpathx.com/material/NCA-AMAD/controls-and-orchestration.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__order-independent-checks) *Material*
