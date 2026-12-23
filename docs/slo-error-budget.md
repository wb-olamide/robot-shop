# Robot Shop SLO and Error Budget

## Service-level objective

The Robot Shop web deployment must have at least 99% availability over a rolling
one-hour window. Availability is measured as available web replicas divided by
desired web replicas.

## Error budget

The 1% error budget is 36 seconds per rolling hour. A budget breach is recorded
when the rolling availability falls below 99%.

## Alert and response

Prometheus evaluates `RobotShopWebAvailabilitySLOBreach` in
`monitoring/kubernetes/robot-shop-observability.yaml`. The alert has a warning
severity and links to the Kubernetes runbook:

<https://github.com/wb-olamide/robot-shop/blob/master/K8s/README.md>

On alert, check web pod readiness, deployment replica counts, recent application
logs, and the latest deployment events. Restore an available web replica and
confirm that the alert resolves.

## Verification

In Prometheus, confirm the alert rule is loaded and evaluate its expression.
In Grafana, review the exported HTTP dashboard and logs dashboard. Record the
alert state and the recovery check with the submission evidence.
