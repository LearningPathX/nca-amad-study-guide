# Carry state across a pause

[NCA-AMAD](../../../README.md) / [Agentic AI](../README.md) · Practice lesson · 10 min

**What should survive a paused inspection?** Checkpoint the active job with its evidence and unresolved steps. Store a reusable preference only under an explicit scope and lifetime.

[Lab 1.14](#lab-114-expire-a-preference)

## Core concepts

A stateless request needs relevant context supplied again. Stateful orchestration can retrieve a checkpoint, but the next model call still has a finite context window. Preserve identifiers, versions and pending decisions when compacting notes. Revalidate facts that can change.

Keep a short-lived working set for the current turn, a durable checkpoint for resuming a particular job and separately authorized memory for facts that may help on future jobs. Give each a subject, a scope and an expiry. A value retrieved from memory is a dated observation, so verify current access even when the saved fact remains true.

## Worked example

An inspector leaves after checking crate C at revision 4. The checkpoint names C, the photo digest and the missing weight. On return, revision 5 replaces the lid. Reuse the ID and reopen the photo check before accepting the weight.

## Practice

A report pauses after reading table T9. The summary says all rows passed, the checkpoint says rows 1–8 passed and row 9 was unread. Specify the next request and one rejection condition.

**Answer key**

Supply the table revision, completed row range and outstanding row 9. Read row 9 if the revision still matches. If it changed, reconcile the changed rows first. The summary cannot promote an unknown row to passed.

### Lab 1.14 Expire a preference

**Your turn.** A visitor chooses French for this tour. A member explicitly saves Spanish across tours for 30 days. What should a new tour use on day 31?

**Lab answer 1.14**

Neither choice carries forward. Discard the visitor's session setting and ignore the expired member preference. Ask again or use the current default, even if a transcript mentions Spanish.

## References

- [NCA-AMAD: Agent State, Context, and Short- and Long-Term Memory](https://learningpathx.com/guide/NCA-AMAD/nca-amad-agent-state-context-and-short-and-long-term-memory.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__carry-state-across-a-pause) *Guide*
- [State, reasoning and memory](https://learningpathx.com/material/NCA-AMAD/state-reasoning-and-memory.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__carry-state-across-a-pause) *Material*
