# Investigate a transfer gap

[NCA-AMAD](../../../README.md) / [Physical AI](../README.md) · Practice lesson · 8 min

**Why might a virtual trial hide a recurring error?** Compare the conditions in simulation with held-out observations and vary one plausible mismatch before scaling data generation.

## Core concepts

A digital twin can represent a particular facility and its state. Omniverse and Isaac Sim can support scene and robotics simulation work. Domain randomization varies factors such as lighting and texture. It helps only when the variation represents relevant conditions.

To test transfer, keep separate sets for generating training scenes, choosing simulation settings and judging performance on independent recordings. Calculate each setting's miss rate using its own exposure count. For example, ten errors in 500 bright frames is 2%, while three in 30 shaded frames is 10%. The larger error count belongs to the lower error rate.

When a new real-world failure appears, review its label, identify the missing condition and add a corresponding family of simulated scenes to training. Freeze a separate comparison set before iterating. This closes the feedback loop without turning the acceptance set into another tuning set.

## Worked example

A detector recognizes matte trays in the simulator but misses reflective trays in recorded afternoon footage. Start with matched views and vary glare independently of shape. Keep a real evaluation set out of training and tuning.

## Practice

A trial reports 98 of 100 detections in simulation and 76 of 100 in recorded footage. Of 24 real misses, 20 happen near a window. Quantify the gap and design the next comparison.

**Answer key**

The difference is 22 percentage points. Match camera pose and tray type, vary window glare in simulation and compare with separate real clips under both conditions. Count total exposures near and away from the window before blaming location. Feed reviewed misses into the next training cycle and retain fresh holdouts. A simulated gain still needs independent validation.

## References

- [NCA-AMAD: Simulation, Digital Twins, and Sim-to-Real Evidence](https://learningpathx.com/guide/NCA-AMAD/nca-amad-simulation-digital-twins-and-sim-to-real-evidence.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__investigate-a-transfer-gap) *Guide*
