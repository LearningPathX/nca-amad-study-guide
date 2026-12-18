# Trace a record to its permitted use

[NCA-AMAD](../../../README.md) / [Data Processing and Data Flywheel](../README.md) · Practice lesson · 10 min

**What evidence connects a dataset to a release?** Keep a lineage chain from source revision to transformation, approved use, evaluation split and deployed artifact.

[Lab 2.5](#lab-25-respect-a-collection-boundary)

## Core concepts

Provenance explains where an item originated. Lineage shows which products depend on it. A model risk review also needs owners, limits and evidence from affected groups. Access to a record for service delivery does not automatically authorize training.

Build two lists. The first traces derived artifacts such as embeddings and evaluation sets. The second records permissions for each use, location and retention period. Removing names can reduce exposure but can leave rare combinations identifiable. Escalate uncertain uses to the designated data owner.

## Worked example

A city archive permits a transcript for search only. Its chunks enter index I2. A trainer requests I2 as instruction data. Trace back to the transcript's purpose restriction before deciding whether the export can proceed.

## Practice

A withdrawn recording R produced transcript T, chunks C and test set E. Index I lists C, model M was scored on E and its training list excludes R and T. What must the review trace?

**Answer key**

Trace R through T to C and E, locate affected index entries and reassess dependent evaluation claims. Verify training lineage separately, including derivatives. An evaluation dependency alone does not establish that M learned from R.

### Lab 2.5 Respect a collection boundary

**Your turn.** A contract permits local review for seven days only. On day six a team wants to export masked feedback abroad for tuning. Rare dialects are underrepresented. Decide.

**Lab answer 2.5**

Decline export and tuning under the stated terms. Masking does not change location, purpose or retention. Arrange approved local review, enforce expiry and report the dialect coverage gap before generalizing.

## References

- [NCA-AMAD: Data Governance, Privacy, and Provenance Boundaries](https://learningpathx.com/guide/NCA-AMAD/nca-amad-data-governance-privacy-and-provenance-boundaries.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__trace-a-record-to-its-permitted-use) *Guide*
