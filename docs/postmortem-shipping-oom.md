# Postmortem: Robot Shop Shipping OOM

**Date:** 2026-12-03
**Status:** Recovered; follow-up monitoring required

## Summary

The Robot Shop `shipping` pod was terminated after exceeding its 1 GiB memory limit. Kubernetes restarted it, but it remained unready while the Spring Boot service initialized under sustained load. The shipping Helm template was updated to a 1.5 GiB memory limit and a 500m CPU limit. The Helm release was upgraded, the replacement pod became Ready, and the availability alert cleared.

## Impact

Shipping requests could not be served while no shipping replica was Ready. The exact number of affected requests and total customer impact are not available from the evidence collected.

The planned ratings drill was separate: `ratings` was intentionally scaled to zero, its alert fired, and its original one replica was restored. The drill did not cause the shipping OOM.

## Timeline

- During validation on 2026-12-03, Kubernetes reported `OOMKilled` with exit code 137 at the shipping container's 1 GiB memory limit.
- The availability alert identified `shipping` with zero available replicas. Logs showed Spring Boot restarting and initializing its database-backed services.
- The shipping resource limits were raised to 500m CPU and 1536Mi memory. The Helm chart was upgraded to persist those limits.
- The replacement pod became Ready; the deployment reported one available replica and Prometheus no longer returned an unavailable Robot Shop deployment.
- Separately, the planned ratings drill triggered `RobotShopDeploymentUnavailable`; ratings was restored to one Ready replica.

Exact event times and request-level impact were not retained, so this timeline records event order rather than estimated durations.

## Root Cause

The shipping container exceeded its configured 1 GiB memory limit and was OOM-killed. Its 200m CPU limit was also heavily throttled during the active 15-client load test, extending startup and readiness recovery. The evidence confirms the memory-limit termination; CPU throttling is a contributing recovery factor, not a proven cause of the OOM.

## Detection

The Kubernetes deployment availability alert fired for shipping. Pod state and events showed `OOMKilled` / exit 137. Container logs showed the Spring Boot restart and slow initialization.

## Mitigation and Recovery

The shipping Helm template now sets limits to 500m CPU and 1536Mi memory; requests remain 100m CPU and 500Mi memory. The Helm release was upgraded, and the replacement pod reached Ready. No cluster or application-wide redeployment was performed.

## What Went Well

- The availability alert identified the affected deployment.
- Kubernetes restarted the container automatically.
- The root cause was confirmed from pod state rather than inferred from HTTP readiness failures.
- Resource settings were persisted in the Helm chart and applied through a Helm upgrade.

## What Could Be Improved

- The 1 GiB memory limit was insufficient for shipping under the observed workload.
- Shipping startup and readiness were slow, and the one-second readiness timeout produced repeated probe failures.
- Request-level impact and incident timing were not captured in a durable incident log.

## Follow-up Actions

- Observe shipping memory and CPU under sustained load and revisit requests, limits, and readiness probe timing based on measurements.
- Add an alert for sustained high container memory usage before the OOM threshold.
- Add HTTP request, error, and latency instrumentation before building those dashboard panels.
- Retain alert history and incident timestamps for future postmortems.
