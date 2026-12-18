# Preserve a label through cleaning

[NCA-AMAD](../../../README.md) / [Data Processing and Data Flywheel](../README.md) · Practice lesson · 10 min

**When can cleaning reverse a decision?** Test each transformation against a pair of records whose labels must remain different.

[Lab 2.8](#lab-28-audit-a-daily-snapshot)

## Core concepts

Write the annotation rule before normalizing text. Preserve negation, significant punctuation and leading zeros in identifiers. Distinguish a missing measurement from a measured zero. Deduplicate by underlying event and keep its derivatives in one split.

Give quarantine a real meaning. Keep an audit reason, block the row from being used as a trusted label and specify the evidence needed for release. For revisions, distinguish an exact duplicate from a later correction. Only the latter changes what the active record should say.

## Worked example

A report says seal not broken. Removing stop words drops the negation and converts a pass into a plausible failure. Keep the original text for permitted review and test the pair broken versus not broken after cleaning.

## Practice

Labels are positive only for confirmed damage. Classify “no crack”, “crack confirmed” and an unreadable scan. Specify how to split two crops from that scan.

**Answer key**

Use negative, positive and unresolved. Route the unreadable sample to review and keep both crops in the same partition. Calling the scan negative would turn uncertainty into training supervision.

### Lab 2.8 Audit a daily snapshot

**Your turn.** A feed has rows A v1 twice, A v2 once and B with no date. Current policy accepts only the latest verified revision with a date. A v2 is dated and verified. What survives?

**Lab answer 2.8**

Keep A v2. Remove the duplicate and superseded A v1 from the active set. Hold B pending a verified date. A unique key alone would still admit a stale row.

## References

- [NCA-AMAD: Data Curation, Labeling, and Quality Acceptance](https://learningpathx.com/guide/NCA-AMAD/nca-amad-data-curation-labeling-and-quality-acceptance.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__preserve-a-label-through-cleaning) *Guide*
