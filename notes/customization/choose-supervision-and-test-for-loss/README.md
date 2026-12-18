# Choose supervision and test for loss

[NCA-AMAD](../../../README.md) / [Model Customization and Fine-Tuning Concepts](../README.md) · Practice lesson · 12 min

**Which examples should reach the trainer?** Match the label to the intended behavior and reserve independent tests for both the new task and earlier skills.

[Lab 4.3](#lab-43-match-the-training-signal) · [Lab 4.4](#lab-44-distinguish-two-regressions)

## Core concepts

Supervised fine-tuning (SFT) learns from target outputs. Instruction tuning pairs directions with desired responses. Parameter-efficient methods such as LoRA train smaller updates. QLoRA uses a quantized frozen base for adapter training. None fixes inconsistent labels.

LoRA learns low-rank updates to selected weights. Full tuning changes a much larger set of weights. Compare both on the same held-out examples when resources permit. A decreasing training loss with declining validation results suggests overfitting. A drop on previously mastered tasks after adaptation suggests forgetting. Both can occur in one training run.

| Evidence available | Method worth evaluating | What to verify |
| --- | --- | --- |
| Preferred and rejected answers to the same prompt | Direct preference optimization (DPO) | Reviewers agree on the ranking |
| Separate examples with positive or negative feedback | KTO | Ratings reflect task quality |
| Several attempts per prompt with scores | Group relative policy optimization (GRPO) | The scoring rule rewards the intended result |
| Human rankings for a reward model | Reinforcement learning from human feedback (RLHF) | Optimizing the reward preserves actual quality |
| A teacher model's demonstrations | Distillation | A smaller student retains the skill on new tasks |

## Worked example

A classifier must learn a new repair category. Two annotators assign different labels to identical faults. Adjudicate examples first, split by device and keep older categories in a regression set. A low training loss cannot settle a labeling dispute.

## Practice

A team has approved input and answer pairs, limited training memory and many near-duplicate tickets. Select a method, split strategy and acceptance check.

**Answer key**

Try supervised adapter training, considering QLoRA if the base is the memory bottleneck. Group duplicates before splitting. Check unseen fault families and old categories against the original model. Random row splitting can exaggerate improvement.

### Lab 4.3 Match the training signal

**Your turn.** Match paired preferences, individual good or bad ratings, groups of scored attempts and a large teacher's outputs to candidate methods.

**Lab answer 4.3**

Consider DPO for pairs, KTO for individual judgments, GRPO for groups with a reliable reward and distillation for teacher transfer. A reward model trained from human rankings followed by policy optimization is a classic RLHF route. Evaluate teacher mistakes separately.

### Lab 4.4 Distinguish two regressions

**Your turn.** Training accuracy rises from 80% to 99%, new-task validation falls from 82% to 74% and a frozen older task falls from 91% to 69%. Interpret.

**Lab answer 4.4**

The widening training gap suggests overfitting. The old-task decline also warrants investigation for catastrophic forgetting. Check equivalent evaluation settings, compare earlier checkpoints and hold the release.

## References

- [NCA-AMAD: Supervised and Parameter-Efficient Tuning with Data and Risk Controls](https://learningpathx.com/guide/NCA-AMAD/nca-amad-supervised-and-parameter-efficient-tuning-with-data-and-risk-controls.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__choose-supervision-and-test-for-loss) *Guide*
- [NCA-AMAD: Feedback Alignment and Distillation Method Choices](https://learningpathx.com/guide/NCA-AMAD/nca-amad-feedback-alignment-and-distillation-method-choices.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__choose-supervision-and-test-for-loss) *Guide*
