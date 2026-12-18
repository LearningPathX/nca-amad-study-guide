# Place the physical feedback loop

[NCA-AMAD](../../../README.md) / [Physical AI](../README.md) · Practice lesson · 10 min

**What changes when an output moves an object?** The action changes the next observation. Separate training, simulation and on-device execution, and keep a human review boundary around physical trials.

[Lab 7.3](#lab-73-separate-worlds-from-actions)

## Core concepts

In the three-computer pattern, training learns from data, simulation tests varied scenes and an edge computer handles local sensing and inference. A simulator can repeat rare scenes cheaply. Physical timing, sensing and contact still need separate validation.

World models such as NVIDIA Cosmos can produce scenarios for testing a robot policy. A vision-language-action model in the Isaac GR00T family can connect observations and instructions to actions. Evaluate the world model for scenario quality and the policy for task outcomes. A convincing scene can still contain a poor decision.

## Worked example

A digital catalog labels a tray. A sorter instead changes the tray position and receives a new camera view. Evaluate sequences of observations in simulation and measure device timing separately. A correct first label cannot establish a reliable sequence.

## Practice

A team has a recorded camera dataset, a virtual mockup and a target device in a test fixture. Assign one check to each and name a claim they cannot yet make.

**Answer key**

Use the data to train and validate perception on held-out recordings. Test changing views in simulation and measure timing on the target. None of these establishes safe operation around people. Leave physical deployment outside this exercise.

### Lab 7.3 Separate worlds from actions

**Your turn.** A proposal uses a realistic video as proof of grasp success. Match Cosmos and Isaac GR00T to evaluation roles and identify missing evidence.

**Lab answer 7.3**

Consider Cosmos for world representations or synthetic scenarios and a suitable GR00T robot model for action predictions. Check the policy against independent outcomes. Plausible video alone gives no measured grasp result.

## References

- [NCA-AMAD: Physical AI Training, Simulation, and Edge Inference Roles](https://learningpathx.com/guide/NCA-AMAD/nca-amad-physical-ai-training-simulation-and-edge-inference-roles.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__place-the-physical-feedback-loop) *Guide*
- [Physical AI lifecycle](https://learningpathx.com/material/NCA-AMAD/physical-ai-lifecycle.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__place-the-physical-feedback-loop) *Material*
