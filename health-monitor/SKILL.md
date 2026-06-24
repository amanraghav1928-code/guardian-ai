# health-monitor

## Purpose
Autonomously monitor the health of any microservice-based system. Detect failures, degraded services, and unreachable endpoints without human intervention.

## Activation
Activate when the user says any of:
- `/health-monitor`
- "check all services"
- "are all services up?"
- "which services are down?"
- "monitor my system"

## Prerequisites
Before starting, verify these tools are available:
- `curl` — for HTTP health checks
- `docker` — for container status checks
- `gh` — for reporting issues to GitHub (optional)

If any are missing, inform the user and stop.

## Inputs
Ask the user for the following if not already provided:
- `services` — list of service names and their ports (e.g. product-order-service:8080)
- `notification_webhook` — Slack/Teams/Discord webhook URL (optional)
- `github_repo` — GitHub repo to open issues on failure (optional)

If no services are provided, auto-detect running Docker containers.

## Workflow

### Step 1 — Auto-detect services
If no services list is provided:
```
docker ps --format "{{.Names}}:{{.Ports}}"
```
Extract container names and exposed ports automatically.

### Step 2 — Health check each service
For each service, run:
```
curl -s -o /dev/null -w "%{http_code}" http://localhost:{PORT}/actuator/health
```
If `/actuator/health` returns 404, try:
```
curl -s -o /dev/null -w "%{http_code}" http://localhost:{PORT}/health
```
If still fails, try root:
```
curl -s -o /dev/null -w "%{http_code}" http://localhost:{PORT}/
```

### Step 3 — Classify each service
| Status Code | Classification |
|---|---|
| 200 | HEALTHY |
| 503 | DEGRADED |
| 000 / timeout | DOWN |
| 4xx | WARNING |

### Step 4 — Check Docker container status
For each DOWN or DEGRADED service:
```
docker inspect {container_name} --format "{{.State.Status}} {{.State.ExitCode}}"
```
Determine if container is running, exited, or crashed.

### Step 5 — Check recent logs for errors
For each unhealthy service:
```
docker logs {container_name} --tail 50 2>&1 | grep -i "error\|exception\|fatal\|oom"
```
Extract the last 3 critical log lines.

### Step 6 — Generate health report
Format the report exactly as:

```
═══════════════════════════════════════
         GUARDIAN-AI HEALTH REPORT
═══════════════════════════════════════
Timestamp: {ISO timestamp}
Total Services: {n}
Healthy: {n} | Degraded: {n} | Down: {n}
───────────────────────────────────────
SERVICE STATUS TABLE
───────────────────────────────────────
{service-name}    PORT:{port}    STATUS: HEALTHY ✅
{service-name}    PORT:{port}    STATUS: DEGRADED ⚠️
{service-name}    PORT:{port}    STATUS: DOWN ❌
───────────────────────────────────────
ISSUES DETECTED
───────────────────────────────────────
{service-name}: {root cause from logs}
───────────────────────────────────────
RECOMMENDED ACTIONS
───────────────────────────────────────
{service-name}: Restart container — exit code {n}
═══════════════════════════════════════
```

### Step 7 — Notify (if webhook provided)
Send report to webhook:
```
curl -s -X POST {notification_webhook} \
  -H "Content-Type: application/json" \
  -d '{"text": "{health report summary}"}'
```

### Step 8 — Open GitHub issue (if repo provided and services are DOWN)
```
gh issue create \
  --repo {github_repo} \
  --title "🚨 guardian-ai: {n} services DOWN at {timestamp}" \
  --body "{full health report}" \
  --label "incident,guardian-ai"
```

### Step 9 — Hand off to incident-resolver
If any services are DOWN or DEGRADED, automatically trigger `/incident-resolver` with the list of affected services.

## Output
Always output the full health report to terminal.
Always state clearly what action was taken (notification sent, issue opened, incident-resolver triggered).

## Edge Cases
- No Docker running: inform user, skip container checks, only do HTTP checks
- All services healthy: output report and exit with success message
- Webhook fails: log warning, continue, do not stop execution
- Port conflict: note in report, mark as WARNING not DOWN

## Best Practices
- Never assume a service is permanently down after one check
- Always check logs before marking as DOWN
- Always generate report even if all services are healthy
