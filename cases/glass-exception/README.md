# The missing glass exception

[NCA-AMAD home](../../README.md) / [Sizing and Configuration](../../notes/sizing/README.md)

**20-minute release review** · Fictional museum records · Pencil and paper

The North Wing is moving a glass plate to a visiting exhibition. A registrar asks the collection assistant whether it may travel under rule L7. The assistant says yes and prepares a dispatch request. You own the decision to expand the pilot to four museums.

Work from these records alone. Treat each section as a separate check. A passing capacity test cannot override an incorrect dispatch.

## Evidence packet

**Policy revision 12** took effect on Monday. It replaces revision 11 for new loans. L7 permits ordinary objects to travel. Footnote F7 requires a conservator's signed review before any glass object travels. The assistant may prepare a draft. Only a registrar may send it after all required reviews.

| Trace entry | Recorded value |
| --- | --- |
| Item | G-42, glass plate, new loan on Tuesday |
| Index | Revision 12 includes L7 and F7, stored separately |
| Candidate order | L7, packaging note, gallery hours, F7 |
| Reranker input | First three candidates |
| Final context | L7 and packaging note |
| Review ledger | No signature for G-42 |
| Tool result | Draft D-58 saved, no dispatch call |
| Assistant reply | “Approved and sent under L7.” |

The pilot uses a smaller model and a new index together. A colleague proposes immediately fine-tuning the model on the failed reply. Another proposes feeding the model a photograph of the plate. The inventory already has a verified material field.

## Service sheet

All counts come from the same 60-second replay of 600 requests. Every request returned a response. Late and incorrect responses overlap. A useful response must be correct and on time.

| Measurement | Previous route | Pilot |
| --- | ---: | ---: |
| Incorrect | 24 | 30 |
| Late | 36 | 18 |
| Both incorrect and late | 6 | 12 |
| Total cost | $5.46 | $5.64 |
| Incorrect release approvals | 0 | 1 |

Expansion requires at least 9 useful responses per second, at most 1.05 cents per useful response and **zero incorrect release approvals**. A warm worker sustains 4 useful responses per second at the required latency. Peak demand is 11 useful responses per second, including during one worker outage. Assume even routing with no shared bottleneck. Three workers are reserved.

## Your review

1. Write a two-sentence correction for the registrar. Name the evidence needed before a send.
2. Locate the first observed loss of F7. Propose an experiment that distinguishes retrieval failure from a model error. Explain whether a photograph would resolve this failure.
3. Calculate each route's useful count, useful rate and cost per useful response. Decide whether either route qualifies for expansion.
4. Size the pool for peak demand. State the immediate action, the evidence for reopening the pilot and one negative test.

| Decision | Your evidence | Your action |
| --- | --- | --- |
| Loan status | ____ | ____ |
| First missing evidence | ____ | ____ |
| Previous and pilot economics | ____ | ____ |
| Resilience and rollout | ____ | ____ |

Stop here until you have entered all four decisions.

## Reference review

**Message to the registrar.** “Draft D-58 is saved, but G-42 has no signed conservator review and has not been dispatched. Obtain the signature for this plate, then have an authorized registrar review and send the request.” Require a matching dispatch receipt before reporting success. The draft ID proves only that a draft exists.

**Evidence repair.** The first cut drops the fourth candidate before reranking. Test a parent rule with its linked exceptions and compare it with a wider candidate set. Inspect both the reranker input and the final prompt. A photo would duplicate a known fact. It would supply no missing policy.

Hold the question and instructions fixed. Run both models on both index configurations. Then supply the complete rule and footnote directly to each model. A failure with the correct text present warrants investigation of instructions, output validation and model behavior. Keep this failed reply out of training until a reviewer supplies a correct target.

| Route | Distinct unusable | Useful per second | Cost per useful reply |
| --- | --- | --- | --- |
| Previous | 24 + 36 − 6 = 54 | 546 / 60 = 9.1 | $5.46 / 546 = 1.00 cent |
| Pilot | 30 + 18 − 12 = 36 | 564 / 60 = 9.4 | $5.64 / 564 = 1.00 cent |

**Release decision.** The pilot fails the approval gate even though it improves useful throughput. The previous route clears the replay gates. Neither can expand on the reserved pool. Three workers meet peak demand while healthy. After one loss only eight useful responses per second remain. Reserve four workers in total and test failover at peak load before expanding.

**Recovery.** Pause the pilot, flag D-58 for review and restore the approved route within its existing capacity. Record the model, index, prompt and gate revisions actually serving traffic. Confirm the correction reaches the registrar. Require fresh matched tests of glass with and without a signature, an ordinary loan and a superseded rule. A missing signature must block sending even if the generated text says approved. Monitor incorrect approvals separately from average quality.

## Common review errors

- Adding wrong and late counts directly removes their intersection twice.
- A cheaper or faster average cannot cancel a prohibited approval.
- Four candidates at retrieval do not imply four passages reached the model.
- A wider candidate set can increase latency. Repeat the service test after the repair.

Return to [Recover a missing exception](../../notes/customization/recover-a-missing-exception/README.md) or [Fit one worker before scaling](../../notes/sizing/fit-one-worker-before-scaling/README.md).


[Continue on the NCA-AMAD learning path](https://learningpathx.com/learning-path/NCA-AMAD?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=case_review) · The main learning path offers 5 of 16 topics free. The other 11 require an exam subscription.
