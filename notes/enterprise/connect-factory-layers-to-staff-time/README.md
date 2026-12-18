# Connect factory layers to staff time

[NCA-AMAD](../../../README.md) / [NVIDIA AI Enterprise and Blueprints Overview](../README.md) · Practice lesson · 10 min

**Where should a team invest when drafts arrive quickly but review is slow?** Follow a request from hardware to accepted work and measure the stage that actually limits useful output.

[Lab 6.5](#lab-65-count-accepted-work)

## Core concepts

An AI Factory connects compute, networking and storage to scheduling, model services and applications. A workload profile translates user needs into demand at each layer. More accelerators can help saturated inference, while poor evidence presentation may consume most reviewer time.

Separate machine time and staff time. For a draft that needs human review, count editing and rejected work as well as the time spent preparing inputs. Compare like-for-like accepted deliverables. Saving ten seconds on every draft may be outweighed by a single costly correction.

## Worked example

A summary takes one second on the model and four minutes to verify. Showing the original lines cuts review to two minutes. Halving inference time alone would save half a second per record.

## Practice

GPU use is low. Requests wait 40 seconds for document staging, spend 2 seconds in inference and 8 in rendering. Assign owners and give the upper bound from eliminating model time.

**Answer key**

Inspect storage and pipeline scheduling with the platform team, model execution with serving owners and rendering with the application team. Eliminating inference saves at most 2 of 50 seconds, or 4%. Investigate staging first.

### Lab 6.5 Count accepted work

**Your turn.** Ten manual briefs take 6 minutes each. Drafting with AI takes 1 minute per brief plus 3 minutes of review each. Two require 8 extra minutes each. Compare total labor.

**Lab answer 6.5**

Manual work takes 60 minutes. Assisted work takes 40 + 16 = 56 minutes, saving four if all pass the same quality check. Counting only generation would claim an unsupported 50-minute saving.

## References

- [NCA-AMAD: AI Factory Layers, Deployment Environments, and Design Records](https://learningpathx.com/guide/NCA-AMAD/nca-amad-ai-factory-layers-deployment-environments-and-design-records.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__connect-factory-layers-to-staff-time) *Guide*
- [Productivity and platform](https://learningpathx.com/material/NCA-AMAD/productivity-and-platform.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__connect-factory-layers-to-staff-time) *Material*
