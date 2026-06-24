# guardian-ai

Autonomous monitoring, healing, and compliance auditing skill for any microservice-based system.

Zero human intervention. Detects → Diagnoses → Fixes → Validates → Reports.

## Skills

| Skill | Purpose | Trigger |
|---|---|---|
| `health-monitor` | Checks all services health | `/health-monitor` |
| `incident-resolver` | Diagnoses and auto-fixes failures | `/incident-resolver` |
| `compliance-auditor` | Validates API contracts and standards | `/compliance-auditor` |

## Autonomous Flow

```
/health-monitor
↓
Detects DOWN or DEGRADED services
↓
Auto-triggers /incident-resolver
↓
Diagnoses root cause → applies fix → verifies recovery
↓
Auto-triggers /compliance-auditor
↓
Validates API contracts and standards
↓
Full report generated + notifications sent
```

## Requirements

- `curl`
- `docker`
- `gh` (GitHub CLI) — optional, for issue/PR integration
- Notification webhook — optional (Slack/Teams/Discord)

## Works With

- Any microservice architecture
- Any language (Java, Python, Node, Go)
- Any Docker-based deployment
- Spring Boot (with actuator endpoints)
- TM Forum Open API standard services

## Compliance Standards Supported

- REST best practices (default)
- TM Forum Open API (TMF Forum)
- OpenAPI 3.0

## Author

guardian-ai — open for use by any team.
