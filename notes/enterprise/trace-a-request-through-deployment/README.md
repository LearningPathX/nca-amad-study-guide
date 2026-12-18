# Trace a request through deployment

[NCA-AMAD](../../../README.md) / [NVIDIA AI Enterprise and Blueprints Overview](../README.md) · Practice lesson · 10 min

**Where does a healthy container stop being sufficient?** Check the intended client path through discovery, identity, network rules and ready endpoints before declaring the service available.

[Lab 6.4](#lab-64-place-the-private-step)

## Core concepts

A container packages a process. Kubernetes can schedule replicas and expose them through a Service. Infrastructure as code records desired resources, while a service mesh may enforce traffic policy. Test the actual caller after reconciling the desired state.

A Service selector identifies candidate pods by labels. Readiness determines which endpoints normally receive traffic. Test in order from the intended client through name resolution, policy, endpoint selection and model readiness. In hybrid environments repeat the check at every site, including where sensitive logs are stored.

## Worked example

A local health probe succeeds. A client reaches the Service but the mesh denies its identity. More model replicas leave the denial intact. Compare the intended service identity and the allowed route, then retest a denied identity too.

## Practice

A rollout starts two ready pods labeled blue. The Service selects green and has no endpoints. A direct pod request succeeds. Identify the failed link and a verification plan.

**Answer key**

The selector does not match the ready pods. Confirm which revision should receive traffic, reconcile the selector with the rollout plan and check endpoints and a real client request. A direct probe bypassed the broken link.

### Lab 6.4 Place the private step

**Your turn.** Raw images must stay on site. Only approved counts may leave. Pick locations for inference and reporting and describe a leak test.

**Lab answer 6.4**

Run image processing on premises or at an approved local edge. Export only validated aggregates to cloud reporting. Check telemetry, retries and logs for raw frames. A hybrid diagram alone cannot prove containment.

## References

- [NCA-AMAD: Container and Kubernetes Deployment Boundaries](https://learningpathx.com/guide/NCA-AMAD/nca-amad-container-and-kubernetes-deployment-boundaries.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__trace-a-request-through-deployment) *Guide*
