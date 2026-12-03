# Runbook: HighErrorRate

## What it means
More than 2% of requests to lab14-app return 5xx for 1 minute (with at least 0.5 req/s of traffic).

## Impact
Users get "database timeout" (503) on /api/orders; part of the orders requests fail.

## What to check (in this order)
1. Prometheus: `sum(rate(http_requests_total{job="lab14-app", status=~"5.."}[1m])) / sum(rate(http_requests_total{job="lab14-app"}[1m]))`
2. Which route fails: `sum by (route, status) (rate(http_requests_total{job="lab14-app"}[1m]))`
3. Logs in Grafana Explore (Loki): `{service="lab14-app"} | json | status >= 500`
4. Take a request_id from an error line and find the whole story: `{service="lab14-app"} |= "<request_id>"`
5. Recent changes: `docker compose logs lab14-app | grep "chaos changed"`

## How to fix
- If the cause is a fault switch or bad config: `curl -s -X POST "localhost:8000/chaos?error_rate=0"`
- Otherwise roll back to the previous app version / config and restart: `docker compose restart lab14-app`
- Confirm: the 5xx ratio falls below 2% and the webhook prints [RESOLVED] HighErrorRate.

## Escalation
If not fixed in 15 minutes: page the on-call backend engineer, then the team lead.
