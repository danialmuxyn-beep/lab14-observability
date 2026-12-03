# Runbook: AppDown

## What it means
Prometheus cannot scrape lab14-app (target down) or there are no targets at all, for 30 seconds.

## Impact
The service is unavailable: all requests fail. This is the most important alert; it inhibits HighErrorRate and HighLatencyP95.

## What to check (in this order)
1. Prometheus: `up{job="lab14-app"}` (0 = down, empty = no target)
2. Container state: `docker compose ps`
3. Why it stopped: `docker compose logs --tail=50 lab14-app`
4. Health check: `curl -s localhost:8000/healthz`
5. Host resources: `df -h` and `free -m`

## How to fix
- Start it: `docker compose start lab14-app` (or `docker compose up -d lab14-app`)
- If it crashes again, read the logs from step 3 and roll back to the last working image.
- Confirm: `up{job="lab14-app"} == 1` and the webhook prints [RESOLVED] AppDown.

## Escalation
If the app does not come back in 10 minutes: page the on-call engineer and the team lead.
