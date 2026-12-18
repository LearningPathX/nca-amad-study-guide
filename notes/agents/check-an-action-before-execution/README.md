# Check an action before execution

[NCA-AMAD](../../../README.md) / [Agentic AI](../README.md) · Practice lesson · 10 min

**Does discovering a tool give permission to use it?** Treat a tool description as an interface. Verify authority at execution and verify the outcome before reporting success.

[Lab 1.9](#lab-19-bind-the-approval)

## Core concepts

A host can use a Model Context Protocol (MCP) client to discover a server's tools. A tool may call a separate service API. Check the caller, operation, resource, arguments and current policy at that boundary. A human decision can be required in addition to service access.

Write a proposed call as five fields — caller, verb, object, parameters and approval reference. Compare these with the approval immediately before a write. A receipt should add the actual outcome and an operation ID. This lets the next worker distinguish a retry from a new request.

## Worked example

A loan desk exposes search and transfer. A reader finds a camera. The agent proposes moving it to another branch. Search access covers the first call only. A transfer requires an authorized operator and a receipt for that exact camera.

## Practice

A tool lists reserve and cancel. The session grants reserve for room R7. The user asks to cancel R8 and the model supplies a valid booking number. Write the decision and the evidence needed for a later success message.

**Answer key**

Reject before calling cancel. Neither operation nor room is covered. A later request needs an authorized principal, a matching booking and a confirmed cancellation result from the service. A schema check establishes only shape.

### Lab 1.9 Bind the approval

**Your turn.** A supervisor approves moving two lights to Studio A. The cart now holds three for Studio B. What can run?

**Lab answer 1.9**

Pause the move. Show the revised count and destination for fresh approval, then recheck the execution scope. The earlier approval covered a different action.

## References

- [NCA-AMAD: Tool Connections, MCP, and Human Oversight Boundaries](https://learningpathx.com/guide/NCA-AMAD/nca-amad-tool-connections-mcp-and-human-oversight-boundaries.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__check-an-action-before-execution) *Guide*
