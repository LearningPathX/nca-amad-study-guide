# Start with a baseline model

[NCA-AMAD](../../../README.md) / [Models and Model Types](../README.md) · Practice lesson · 10 min

**When is a small tree a useful first model?** Start with the simplest credible model for the available representation and compare it on the actual decision.

[Lab 5.3](#lab-53-find-parallel-work)

## Core concepts

A tree can split structured values such as age and weight. A neural network can learn representations from pixels. Large matrix operations expose parallel work, while sequential dependencies and transfer time still constrain latency.

Matrix multiplication lets many products be computed simultaneously, which can make a GPU effective for training and batched inference. A single small request can spend more time moving inputs than computing. Measure both the single-request deadline and the total workload before selecting hardware.

## Worked example

An archive predicts repair priority from humidity and age. A shallow tree is inspectable. Recognizing mold from raw images introduces spatial patterns. Compare a vision model on a separate image set before treating the two jobs as interchangeable.

## Practice

A depot has 600 labeled rows of dimensions and no images. A tree meets recall and time limits. A neural model adds one point of recall but exceeds the time limit. Choose and name a future test.

**Answer key**

Keep the tree. The additional recall fails a required service constraint. Reopen the comparison if images arrive, with a held-out set grouped by item so duplicate photos do not cross splits.

### Lab 5.3 Find parallel work

**Your turn.** A network scores 256 independent images, then a decoder writes one dependent sequence. Which part offers obvious parallelism and what remains serial?

**Lab answer 5.3**

Batch images and distribute matrix operations within layers. The next generated token still depends on previous tokens. Compare complete wall time including transfer before predicting a speedup.

## References

- [NCA-AMAD: Classical Models, Neural Networks, and Parallel Computation](https://learningpathx.com/guide/NCA-AMAD/nca-amad-classical-models-neural-networks-and-parallel-computation.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__start-with-a-baseline-model) *Guide*
- [Model mechanisms and outputs](https://learningpathx.com/material/NCA-AMAD/model-mechanisms-and-outputs.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__start-with-a-baseline-model) *Material*
