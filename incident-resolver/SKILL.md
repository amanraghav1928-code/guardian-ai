# incident-resolver

## Purpose
Autonomously diagnose, fix, and recover failed or degraded microservices. Perform root cause analysis, apply fixes, verify recovery, and generate a full incident report — all without human intervention.

## Activation
Activate when the user says any of:
- `/incident-resolver`
- "fix the down services"
- "restart failing services"
- "diagnose and fix {service-name}"
- "something is broken, fix it"
- Automatically triggered by health-monitor when services are DOWN or DEGRADED

## Prerequisites
- `docker` — to restart and inspect containers
- `curl` — to verify recovery
- `gh` — to comment on GitHub issues (optional)

## Inputs
Accept from user or from health-monitor output:
- `affected_services` — list of service names that are DOWN or DEGRADED
- `github_issue_number` — issue number opened by health-monitor (optional)
- `github_repo` — repo to comment on (optional)

## Workflow

### Step 1 — Receive affected services
Accept the list from health-monitor or ask the user:
"Which services should I diagnose and fix?"

### Step 2 — Deep diagnosis per service
For each affected service:

**2a. Check container state:**
```
docker inspect {container_name} --format "{{.State.Status}} {{.State.ExitCode}} {{.State.Error}}"
```

**2b. Check full recent logs:**
```
docker logs {container_name} --tail 100 2>&1
```

**2c. Identify root cause from logs:**
Look for these patterns and classify:
| Pattern | Root Cause |
|---|---|
| `OOMKilled` or `exit code 137` | Out of memory |
| `Connection refused` to DB | Database unreachable |
| `Port already in use` | Port conflict |
| `ClassNotFoundException` | Missing dependency |
| `Failed to configure DataSource` | DB config error |
| `Address already in use` | Duplicate process |
| No logs at all | Container never started |

**2d. Check resource usage:**
```
docker stats {container_name} --no-stream --format "CPU: {{.CPUPerc}} MEM: {{.MemUsage}}"
```

### Step 3 — Apply fix based on root cause

**If OUT OF MEMORY:**
```
docker update --memory="512m" --memory-swap="1g" {container_name}
docker restart {container_name}
```

**If DATABASE UNREACHABLE:**
- Check if DB container is running: `docker ps | grep {db_container}`
- If DB is down: `docker restart {db_container}`
- Wait 10 seconds, then restart the service: `docker restart {container_name}`

**If PORT CONFLICT:**
```
lsof -i :{PORT} | grep LISTEN
kill -9 {PID}
docker restart {container_name}
```

**If GENERAL CRASH (exit code != 0):**
```
docker restart {container_name}
```

**If container does not exist:**
```
docker start {container_name}
```

### Step 4 — Wait and verify recovery
After applying fix, wait 15 seconds then verify:
```
curl -s -o /dev/null -w "%{http_code}" http://localhost:{PORT}/actuator/health
```
Retry up to 3 times with 10 second intervals.

### Step 5 — Escalate if fix fails
If service is still DOWN after 3 retries:
- Mark as ESCALATED
- Do not retry further
- Include in incident report with full diagnosis
- Notify human via webhook or GitHub issue comment

### Step 6 — Generate incident report
```
═══════════════════════════════════════
       GUARDIAN-AI INCIDENT REPORT
═══════════════════════════════════════
Timestamp: {ISO timestamp}
Incident ID: INC-{timestamp}
───────────────────────────────────────
AFFECTED SERVICES
───────────────────────────────────────
{service-name}
  Root Cause : {identified root cause}
  Fix Applied: {fix description}
  Recovery   : SUCCESS ✅ / ESCALATED 🔴
  Downtime   : {duration}
───────────────────────────────────────
ACTIONS TAKEN
───────────────────────────────────────
{timestamp} - Diagnosed {service-name}: {root cause}
{timestamp} - Applied fix: {fix}
{timestamp} - Verified recovery: {status}
───────────────────────────────────────
ESCALATIONS
───────────────────────────────────────
{service-name}: Could not auto-recover. Manual intervention required.
  Last known error: {log excerpt}
═══════════════════════════════════════
```

### Step 7 — Update GitHub issue (if provided)
```
gh issue comment {github_issue_number} \
  --repo {github_repo} \
  --body "{incident report}"
```

If all services recovered:
```
gh issue close {github_issue_number} \
  --repo {github_repo} \
  --comment "All services recovered. Incident resolved by guardian-ai."
```

### Step 8 — Hand off to compliance-auditor
After recovery, automatically trigger `/compliance-auditor` to verify the recovered services meet API contract standards.

## Output
Always output the full incident report.
Always state whether each service was recovered or escalated.
Never silently fail — always report what was tried and what happened.

## Edge Cases
- Service recovers before fix is applied: note in report, skip fix, mark as SELF-RECOVERED
- Multiple services with same root cause: batch fix them together
- Fix makes things worse: document in report, revert if possible, escalate
- No docker access: skip container operations, only do HTTP checks and report

## Best Practices
- Always diagnose before fixing — never blindly restart
- Always verify after fixing — never assume restart worked
- Escalate rather than infinite retry
- Keep incident report factual — no assumptions
