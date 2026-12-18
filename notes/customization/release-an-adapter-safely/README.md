# Release an adapter safely

[NCA-AMAD](../../../README.md) / [Model Customization and Fine-Tuning Concepts](../README.md) · Practice lesson · 10 min

**Which artifact should be evaluated after merging?** Test the exact artifact and route that will serve requests, including its tokenizer and inference precision.

[Lab 4.2](#lab-42-compare-cohorts)

## Core concepts

An adapter route combines a compatible base with a selected update at serving time. Merging incorporates that update into another artifact. Separate adapters ease switching. A merged model can simplify routing, but rollback needs a known previous artifact.

An offline replay holds requests fixed. A live A/B comparison assigns eligible users to different versions and measures actual outcomes. Define hard stop conditions before either test. Record assignment, effective artifact and outcome separately so that a routing error cannot masquerade as an improvement.

## Worked example

Two teams share base B. Adapter A belongs to team one. After a merge into M, routing both teams to M would change team two as well. Keep B available and verify the effective version for each route.

## Practice

A route points at base B3 plus adapter A trained for B2. A new merged B2+A image passes local tests. Write a deployment decision and a rollback check.

**Answer key**

Block the unverified B3 combination. Test the merged B2+A image on the intended route and compare outputs to an approved baseline. Rehearse restoring the prior image and confirm the served revision. A loaded adapter name alone proves little.

### Lab 4.2 Compare cohorts

**Your turn.** Offline tests pass. In a randomized pilot, 90 of 100 control jobs and 94 of 100 candidate jobs pass. Two candidate jobs cross a zero-tolerance access boundary. Decide.

**Lab answer 4.2**

The observed gain is four percentage points. Stop exposure because the hard guard failed. Investigate the route and retest offline. The small pilot alone would also be weak evidence of a durable gain.

## References

- [NCA-AMAD: Adapter Serving, Model Merging, and Release Validation](https://learningpathx.com/guide/NCA-AMAD/nca-amad-adapter-serving-model-merging-and-release-validation.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__release-an-adapter-safely) *Guide*
