# Route incoming records

[NCA-AMAD](../../../README.md) / [Data Processing and Data Flywheel](../README.md) · Practice lesson · 12 min

**Can all incoming files use the same parser?** Choose a representation for each source and define when its consumer can trust the result.

[Lab 2.3](#lab-23-assign-pipeline-roles) · [Lab 2.10](#lab-210-separate-three-clocks)

## Core concepts

Rows with fixed columns are structured. Nested events with optional fields are semi-structured. Photos and free prose need extraction for most joins. Keep source keys and event time across transformations so a later correction can find its derivatives.

Keep the work of each pipeline explicit. Kafka can retain events for replay, Spark can transform partitions in parallel, and Databricks can host those jobs. RAPIDS can accelerate eligible data processing on GPUs. A batch produces a bounded result, while a stream needs an explicit freshness target and a plan for late events.

## Worked example

A repair center receives a parts table, a nested tracking event and a photo. Type-check quantities, unpack the event and retain the original photo reference beside its extracted part number. Join on the verified shipment ID.

## Practice

An exhibition sends a CSV of loans, JSON with several location scans per loan and audio notes. Define the unit of each and one join that could inflate totals.

**Answer key**

Keep one loan row, many timestamped scans and an audio asset with a linked transcript. Joining scans directly to loan values repeats the value per scan. Select the relevant scan or aggregate before summing.

### Lab 2.3 Assign pipeline roles

**Your turn.** A log must be replayable and a nightly job joins a billion events. Where might Kafka, Spark on Databricks and RAPIDS fit?

**Lab answer 2.3**

Use Kafka for retained event streams, Spark for the distributed transformation and Databricks as a possible execution platform. Benchmark RAPIDS acceleration on supported operations. A GPU cannot reconstruct a discarded event.

### Lab 2.10 Separate three clocks

**Your turn.** Labels arrive monthly, a search notice must appear within a minute and a live request needs a response now. Choose a path and a completion signal for each.

**Lab answer 2.10**

Batch training examples after label review, stream notice changes and probe the searchable revision, then serve inference online and time the complete response. Arrival at a queue proves neither indexing nor successful generation.

## References

- [NCA-AMAD: Batch and Streaming Data Paths for AI Workloads](https://learningpathx.com/guide/NCA-AMAD/nca-amad-batch-and-streaming-data-paths-for-ai-workloads.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__route-incoming-records) *Guide*
- [Data inputs and controls](https://learningpathx.com/material/NCA-AMAD/data-inputs-and-controls.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__route-incoming-records) *Material*
