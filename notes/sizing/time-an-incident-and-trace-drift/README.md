# Time an incident and trace drift

[NCA-AMAD](../../../README.md) / [Sizing and Configuration](../README.md) · Practice lesson · 10 min

**When is a service incident resolved?** Use the agreed client signal to mark recovery and investigate slower quality shifts with their own evidence.

[Lab 8.6](#lab-86-follow-the-slow-span)

## Core concepts

Define breach onset, detection and restoration before computing intervals. Mean time to detect (MTTD) and mean time to restore (MTTR here) require comparable incidents. A drift alert describes a distribution change. It does not establish a drop in correctness.

A dashboard identifies the affected interval and client group. A trace shows spans for individual steps such as retrieval or decoding. A log may explain why a span failed. Join these signals with request IDs and release versions. Check the agreed threshold and measurement window before declaring a service-level breach.

## Worked example

An incident starts at 09:00, is detected at 09:04 and restores at 09:16. Detection takes four minutes. Restoration after detection takes twelve. Total impact is sixteen. A passing host probe at 09:08 cannot end a client-visible outage.

## Practice

Two incidents have onset/detection/restoration times of 10:00/10:06/10:20 and 11:00/11:02/11:12. Compute MTTD and mean restoration time from detection. New-language traffic doubles. Does this establish model failure?

**Answer key**

MTTD is (6 + 2) / 2 = 4 minutes. Restoration averages (14 + 10) / 2 = 12 minutes. Compare labeled quality by language at matched versions. A traffic shift alone is insufficient.

### Lab 8.6 Follow the slow span

**Your turn.** End-to-end latency rises by 800 ms. Retrieval spans increase by 790 ms. Agent step count and decode times are stable. What should an alert link to?

**Lab answer 8.6**

Link the client percentile panel to sampled traces with index revision, retrieval timing and dependency errors. Check queue depth and deployment logs against the same interval. The timing narrows the investigation but does not identify a root cause.

## References

- [NCA-AMAD: Observability, Drift, and Service-Incident Decisions](https://learningpathx.com/guide/NCA-AMAD/nca-amad-observability-drift-and-service-incident-decisions.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__time-an-incident-and-trace-drift) *Guide*
- [Operational diagnosis](https://learningpathx.com/material/NCA-AMAD/operational-diagnosis.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__time-an-incident-and-trace-drift) *Material*
