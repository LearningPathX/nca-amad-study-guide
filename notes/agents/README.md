# Agentic AI

[NCA-AMAD home](../../README.md) · Domain 1 · 17% · [Browse readings](#study-resources)

**Who controls the next action?** Trace a tool request, distinguish authorization from execution and compare agent designs by completed work.

Start with [Choose who directs the search](choose-who-directs-the-search/README.md).

1. Mark the step that selects the next tool.
2. Locate the permission check and the first reliable receipt.
3. Count successful tasks and charge every retry.

## Try it

A clerk approves a draft. The send service times out. Has the recipient received it?

**Answer.** Delivery is unknown. Check the service record before another attempt. Approval and delivery are separate events.

<a id="study-resources"></a>

## Explore by topic

### Choose who directs the search

Give software control of known transitions. Give an agent a bounded choice when a result can change which source it needs next.

[Practice lesson](choose-who-directs-the-search/README.md) · 12 min

- [NCA-AMAD: Agent Building Blocks, Reasoning, and Workflow Choice](https://learningpathx.com/guide/NCA-AMAD/nca-amad-agent-building-blocks-reasoning-and-workflow-choice.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__agents) *Guide*
- [Agents, workflows and tools](https://learningpathx.com/material/NCA-AMAD/agents-workflows-and-tools.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__agents) *Material*
- [NCA-AMAD: Certification Scope, Audience, and Preparation Boundaries](https://learningpathx.com/guide/NCA-AMAD/nca-amad-certification-scope-audience-and-preparation-boundaries.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__agents) *Guide*

### Check an action before execution

Treat a tool description as an interface. Verify authority at execution and verify the outcome before reporting success.

[Practice lesson](check-an-action-before-execution/README.md) · 10 min

- [NCA-AMAD: Tool Connections, MCP, and Human Oversight Boundaries](https://learningpathx.com/guide/NCA-AMAD/nca-amad-tool-connections-mcp-and-human-oversight-boundaries.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__agents) *Guide*

### Order independent checks

Draw the dependencies before assigning workers. Parallel reads help only when neither relies on the other's output.

[Practice lesson](order-independent-checks/README.md) · 10 min

- [NCA-AMAD: Single-Agent and Multi-Agent Coordination Choices](https://learningpathx.com/guide/NCA-AMAD/nca-amad-single-agent-and-multi-agent-coordination-choices.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__agents) *Guide*
- [Controls and orchestration](https://learningpathx.com/material/NCA-AMAD/controls-and-orchestration.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__agents) *Material*

### Carry state across a pause

Checkpoint the active job with its evidence and unresolved steps. Store a reusable preference only under an explicit scope and lifetime.

[Practice lesson](carry-state-across-a-pause/README.md) · 10 min

- [NCA-AMAD: Agent State, Context, and Short- and Long-Term Memory](https://learningpathx.com/guide/NCA-AMAD/nca-amad-agent-state-context-and-short-and-long-term-memory.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__agents) *Guide*
- [State, reasoning and memory](https://learningpathx.com/material/NCA-AMAD/state-reasoning-and-memory.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__agents) *Material*

### Find the first unsafe step

Inspect the trace in time order. Place a control before each irreversible effect and check claims against the returned evidence.

[Practice lesson](find-the-first-unsafe-step/README.md) · 12 min

- [NCA-AMAD: Agent Defenses, Failure Modes, and Trace Evidence](https://learningpathx.com/guide/NCA-AMAD/nca-amad-agent-defenses-failure-modes-and-trace-evidence.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__agents) *Guide*

### Measure useful agent work

Count verified completions over the same request population and charge failed attempts to the workflow that produced them.

[Practice lesson](measure-useful-agent-work/README.md) · 10 min

- [NCA-AMAD: Reading Agent Evaluation Results and Refining a Workflow](https://learningpathx.com/guide/NCA-AMAD/nca-amad-reading-agent-evaluation-results-and-refining-a-workflow.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=domain_reference__agents) *Guide*
