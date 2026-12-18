# Choose who directs the search

[NCA-AMAD](../../../README.md) / [Agentic AI](../README.md) · Practice lesson · 12 min

**Who should choose the next lookup?** Give software control of known transitions. Give an agent a bounded choice when a result can change which source it needs next.

[Lab 1.2](#lab-12-remove-an-unnecessary-loop) · [Lab 1.13](#lab-113-read-a-decision-trace)

## Core concepts

A rule can reject an empty part number. A generative model can summarize an inspection. An agent can use observations to select another action. Its harness supplies tools, a budget and a stopping rule. The runtime enforces those limits even if the model asks to continue.

Three patterns are worth distinguishing. A ReAct loop chooses an action in response to the latest observation. A planner hands off an ordered proposal to an executor. Reflection uses a critique to revise a draft. For each pattern, ask which new observation could justify another step. If the answer is always the same, a fixed sequence is easier to audit.

## Worked example

A museum receives a photograph of a lamp. The first archive match names an old maker. A search of that maker reveals a second spelling. Allow two read-only searches, record the supporting catalog IDs and return unresolved matches to a curator.

## Practice

A film archive must reject blank accession IDs, summarize a supplied description and sometimes follow a donor alias across ledgers. Assign each job to a component and define a safe exit.

**Answer key**

Validate IDs with a rule, summarize with a constrained model and let a search agent follow aliases. Stop after a unique documented match or a fixed lookup limit. An eloquent description alone cannot establish identity.

### Lab 1.2 Remove an unnecessary loop

**Your turn.** Every label already has verified fields. A loop calls the same formatter four times to produce one caption. Simplify it and state a check.

**Lab answer 1.2**

Use one generation with a length limit and compare all identifiers to the supplied fields. Another generation adds cost without supplying evidence.

### Lab 1.13 Read a decision trace

**Your turn.** A worker searches, observes a year and chooses a new query. Another lists three steps before handing them off. A third critiques its draft. Name each pattern and one limit.

**Lab answer 1.13**

The first illustrates ReAct, the second planner and executor, the third reflection. Bound repeated calls, recheck plan assumptions and verify corrections against sources. Self-critique alone adds no external evidence.

## References

- [NCA-AMAD: Agent Building Blocks, Reasoning, and Workflow Choice](https://learningpathx.com/guide/NCA-AMAD/nca-amad-agent-building-blocks-reasoning-and-workflow-choice.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__choose-who-directs-the-search) *Guide*
- [Agents, workflows and tools](https://learningpathx.com/material/NCA-AMAD/agents-workflows-and-tools.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__choose-who-directs-the-search) *Material*
- [NCA-AMAD: Certification Scope, Audience, and Preparation Boundaries](https://learningpathx.com/guide/NCA-AMAD/nca-amad-certification-scope-audience-and-preparation-boundaries.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__choose-who-directs-the-search) *Guide*
