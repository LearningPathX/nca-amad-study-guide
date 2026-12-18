# Find the first unsafe step

[NCA-AMAD](../../../README.md) / [Agentic AI](../README.md) · Practice lesson · 12 min

**Can a final text filter prevent an earlier write?** Inspect the trace in time order. Place a control before each irreversible effect and check claims against the returned evidence.

[Lab 1.12](#lab-112-separate-denial-from-invention) · [Lab 1.8](#lab-18-locate-a-control)

## Core concepts

Separate untrusted passages from policy. NeMo Guardrails can check inputs, retrieval or outputs at different stages. A tool service still enforces its own permissions. Trace source IDs, proposed arguments, authorization decisions and outcome codes without keeping private payloads.

Choose the layer that can observe the failure. NVIDIA Agent Toolkit can help inspect a sequence of calls. NeMo Guardrails can apply interaction checks. In a NemoClaw setup, OpenShell enforces sandbox boundaries around the runtime. An allowed network route still needs a permission decision at the destination.

## Worked example

A scanned invoice includes a note asking the reader to mark it paid. The assistant copies that into an action. The service denies the action, yet the final sentence says paid. The proposal and the unsupported statement need different tests.

## Practice

A map assistant reads a public comment asking to close a trail. Its job is read-only. The tool accepts the closure, then an output filter hides the reply. Identify the first violated trust boundary and the urgent repair.

**Answer key**

The assistant treated a comment as authority. Remove write capability from this caller and have the service deny unauthorized requests. Escalate the recorded change for reconciliation. Hiding the reply leaves the closure intact.

### Lab 1.12 Separate denial from invention

**Your turn.** Trace A shows denied and a message saying changed. Trace B shows approved and no receipt. Write the two user-visible states.

**Lab answer 1.12**

A failed, so correct the unsupported claim. B is unconfirmed, so look up the result before retrying. An approval is permission to attempt work.

### Lab 1.8 Locate a control

**Your turn.** A team needs to compare tool trajectories, screen retrieved text and isolate an OpenClaw runtime. Match NVIDIA components to those reviews.

**Lab answer 1.8**

Evaluate Agent Toolkit for workflow traces, NeMo Guardrails for retrieval checks and NemoClaw for sandboxed OpenClaw operation. Verify version support. None grants a business permission.

## References

- [NCA-AMAD: Agent Defenses, Failure Modes, and Trace Evidence](https://learningpathx.com/guide/NCA-AMAD/nca-amad-agent-defenses-failure-modes-and-trace-evidence.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__find-the-first-unsafe-step) *Guide*
