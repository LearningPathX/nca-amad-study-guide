# Rebuild a feature at decision time

[NCA-AMAD](../../../README.md) / [Data Processing and Data Flywheel](../README.md) · Practice lesson · 10 min

**Could this value have been known at scoring time?** Recreate the features with the same cutoff, availability rules and units as the live decision.

[Lab 2.11](#lab-211-challenge-a-sudden-gain)

## Core concepts

Exploratory analysis should compare missingness and distributions by time and source. A feature store can share definitions between historical and online reads. It cannot repair a definition that uses future outcomes. Record event and availability timestamps separately.

Define a feature in words before querying it. For a count in the last hour, specify whether the boundary is inclusive, which clock defines the hour and which events had arrived when scoring began. Version those decisions together. A training job run tomorrow can otherwise include corrections unavailable today.

## Worked example

A model at noon uses the last hour of scans. A scan made at 11:58 arrives at 12:05. A retrospective join on event time counts it, but the original model could never have seen it.

## Practice

At 10:00 count arrivals since 09:00. Event and ingestion times are 09:01/09:02, 09:40/10:01 and 08:58/09:05. Give the live count and a replay check.

**Answer key**

Only the first qualifies. The second arrived too late and the third occurred outside the window. Replay with both time conditions and compare the stored live value by request ID.

### Lab 2.11 Challenge a sudden gain

**Your turn.** North reports distance in miles and South switches from miles to kilometers. A model begins favoring South. What must happen before retraining?

**Lab answer 2.11**

Compare distributions around the switch, recover unit metadata and convert both feeds to a common unit. Replay the same model. Training on mixed units could encode a collection error as a regional effect.

## References

- [NCA-AMAD: Exploratory Analysis, Feature Engineering, and Feature Stores](https://learningpathx.com/guide/NCA-AMAD/nca-amad-exploratory-analysis-feature-engineering-and-feature-stores.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__rebuild-a-feature-at-decision-time) *Guide*
