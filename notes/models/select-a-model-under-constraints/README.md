# Select a model under constraints

[NCA-AMAD](../../../README.md) / [Models and Model Types](../README.md) · Practice lesson · 12 min

**Which model wins if the highest score misses a hard limit?** Filter candidates by input, deployment rights, memory and service targets. Rank the survivors on workload-specific quality.

[Lab 5.5](#lab-55-screen-a-family-name) · [Lab 5.6](#lab-56-probe-a-brittle-explanation)

## Core concepts

A small language model can outperform a larger option on cost for a narrow task. Reasoning models may spend more tokens. Evaluate each exact revision on routine and difficult cases, then perturb harmless formatting to test robustness.

NVIDIA offers Nemotron models for language and related workloads. Cosmos world models address physical scenarios. Check the specific artifact rather than inferring capabilities from its family. To test an explanation, vary the feature it cites while holding the rest of the input steady, then repeat on several examples.

## Worked example

A museum needs local processing under 2 seconds. An excellent hosted model fails the location rule. A local 1.6 second model still needs tests on faint labels. A procurement choice based only on mean accuracy misses both constraints.

## Practice

Model A must run remotely and scores 98%. B runs locally in 1.7 seconds at 94%. C runs locally in 2.4 seconds at 97%. Require local processing, at least 93% and under two seconds. Choose and specify a remaining test.

**Answer key**

Only B qualifies. Replay on low-contrast labels and record misses separately. The global score can hide systematic errors in the subset most likely to need help.

### Lab 5.5 Screen a family name

**Your turn.** A proposal says only “Nemotron” for a text assistant and a robot world simulator. What would you request?

**Lab answer 5.5**

Ask for a specific Nemotron checkpoint and evidence of the required language, modality and deployment fit. Evaluate a world model such as Cosmos separately for simulated scenes. A family name cannot establish either capability.

### Lab 5.6 Probe a brittle explanation

**Your turn.** A model cites the stain as evidence. Masking the stain leaves the prediction unchanged but changing the background flips it. What follows?

**Lab answer 5.6**

Treat the explanation as unverified. Run matched background and stain interventions across examples, inspect dataset correlations and report slice accuracy. One altered image suggests a shortcut without proving causality.

## References

- [NCA-AMAD: Model Evaluation and Selection Under Application Constraints](https://learningpathx.com/guide/NCA-AMAD/nca-amad-model-evaluation-and-selection-under-application-constraints.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__select-a-model-under-constraints) *Guide*
- [Variant and workload fit](https://learningpathx.com/material/NCA-AMAD/variant-and-workload-fit.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__select-a-model-under-constraints) *Material*
