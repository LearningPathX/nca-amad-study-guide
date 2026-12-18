# Score a feedback cycle

[NCA-AMAD](../../../README.md) / [Data Processing and Data Flywheel](../README.md) · Practice lesson · 12 min

**How can a benchmark miss a broken application?** Evaluate the decisions users need on an independent local set, including rare cases and abstentions.

[Lab 2.9](#lab-29-close-the-feedback-loop) · [Lab 2.12](#lab-212-choose-a-denominator)

## Core concepts

A general benchmark can miss errors on local codes. Freeze a test set before inspecting feedback. Distinguish successful tasks from supported claims and compare errors by slice. Feedback is a sampling mechanism, so an absent complaint is weak evidence.

A grounded claim has support in the permitted evidence. It can still be incorrect if the source has expired. Conversely, a factually correct answer from memory can fail a requirement to cite an approved source. Record correctness, evidence support and task completion separately so the repair addresses the actual defect.

| Observation | First investigation |
| --- | --- |
| Correct quote from a withdrawn circular | Index freshness and effective dates |
| Current circular, unsupported answer | Context selection and generation |
| Correct response, unfinished job | Tool outcome and final status |

## Worked example

A returns pilot gets ten complaints about exceptions. Nine come from one branch that displays the feedback link prominently. Sample all branches before deciding whether the defect is regional.

## Practice

Model A scores 92 on a general benchmark and handles 12 of 20 local exceptions. B scores 86 and handles 18. Local acceptance requires 17 correct exceptions. Pick a candidate for further testing and name a blind spot.

**Answer key**

Only B clears the local threshold. Check ordinary cases and review the sample composition before widening traffic. Twenty examples leave substantial uncertainty.

### Lab 2.9 Close the feedback loop

**Your turn.** Five users submit the same wrong date from an obsolete circular. Design a repair and an independent retest.

**Lab answer 2.9**

Group the reports by source revision, verify the replacement and refresh the index. Test fresh queries about both current and historical dates, then monitor recurrence. Counting copies as independent labels would distort priorities.

### Lab 2.12 Choose a denominator

**Your turn.** In 20 requests, 16 tasks finish correctly. Of 50 factual claims, 45 have support, three are contradicted and two are unverified. Report completion, support and the confirmed contradiction rate.

**Lab answer 2.12**

Completion is 80% of requests. Support is 90% of claims and contradictions are 6% of claims. If the project counts all unsupported claims as hallucinations, that rate is 10%. State the rule before comparing systems.

## References

- [Evaluation and flywheels](https://learningpathx.com/material/NCA-AMAD/evaluation-and-flywheels.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__score-a-feedback-cycle) *Material*
- [NCA-AMAD: A Data Flywheel Case from Feedback to Reviewed Promotion](https://learningpathx.com/guide/NCA-AMAD/nca-amad-a-data-flywheel-case-from-feedback-to-reviewed-promotion.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__score-a-feedback-cycle) *Guide*
