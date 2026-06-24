# compliance-auditor

## Purpose
Autonomously audit microservices for API contract compliance, code quality standards, and architectural best practices. Validate that services meet defined standards before and after deployments or incidents — without human intervention.

## Activation
Activate when the user says any of:
- `/compliance-auditor`
- "audit my services"
- "check API compliance"
- "validate my APIs"
- "check code quality"
- "does my service follow standards?"
- Automatically triggered by incident-resolver after service recovery

## Prerequisites
- `curl` — to call and inspect APIs
- `gh` — to comment on PRs and open issues (optional)
- `docker` — to inspect running services (optional)

## Inputs
Accept from user or from incident-resolver:
- `services` — list of service names and ports to audit
- `standard` — compliance standard to validate against (default: REST best practices)
- `github_repo` — repo to comment on (optional)
- `pr_number` — PR to comment on (optional)

Supported standards:
- `rest` — General REST API best practices (default)
- `tmforum` — TM Forum Open API standards
- `openapi` — OpenAPI 3.0 specification compliance
- `custom` — User provides their own rules

## Workflow

### Step 1 — Discover API endpoints
For each service, fetch the OpenAPI spec:
```
curl -s http://localhost:{PORT}/v3/api-docs
curl -s http://localhost:{PORT}/swagger.json
curl -s http://localhost:{PORT}/openapi.json
```
If none found, attempt:
```
curl -s http://localhost:{PORT}/actuator/mappings
```

### Step 2 — Validate REST compliance
Check each endpoint against these rules:

**Naming conventions:**
- Paths must use kebab-case or camelCase consistently
- No verbs in paths (e.g. `/getUser` is INVALID, `/users` is VALID)
- Collections must be plural nouns

**HTTP methods:**
| Operation | Correct Method |
|---|---|
| Read one | GET |
| Read all | GET |
| Create | POST |
| Full update | PUT |
| Partial update | PATCH |
| Delete | DELETE |

**Response codes:**
| Scenario | Expected Code |
|---|---|
| Success create | 201 |
| Success read | 200 |
| Success delete | 204 |
| Not found | 404 |
| Validation error | 400 |
| Server error | 500 |

**Response body:**
- Must return JSON
- Must include `Content-Type: application/json` header
- Error responses must include `message` field

### Step 3 — Validate TMF Forum compliance (if standard=tmforum)
Check against TM Forum Open API guidelines:

**Base path format:**
Must follow: `/tmf-api/{domain}Management/v{version}`
Examples:
- `/tmf-api/customerManagement/v4` ✅
- `/tmf-api/customer/v4` ❌

**Required fields in responses:**
- `id` — unique identifier
- `href` — self-referencing URL
- `@type` — entity type
- `@baseType` — base entity type

**Event notification support:**
- Must expose `POST /hub` for event subscription
- Must expose `DELETE /hub/{id}` for unsubscription

**Pagination:**
- Must support `?offset=` and `?limit=` query params
- Must return `X-Total-Count` header

**Field filtering:**
- Must support `?fields=` query param

### Step 4 — Live API testing
For each discovered endpoint, run a live test:

**GET endpoints:**
```
curl -s -w "\nHTTP_CODE:%{http_code}\nTIME:%{time_total}" \
  http://localhost:{PORT}{path}
```
Validate: response code, response time < 2s, valid JSON body.

**POST endpoints:**
Send minimal valid payload and check for 201 or 400 (not 500).

### Step 5 — Check response times
Flag any endpoint exceeding thresholds:
| Threshold | Status |
|---|---|
| < 200ms | EXCELLENT |
| 200ms - 1s | ACCEPTABLE |
| 1s - 2s | WARNING |
| > 2s | CRITICAL |

### Step 6 — Security baseline checks
- Check if endpoints return sensitive data in error messages
- Check if authentication headers are required (401 without token)
- Check if CORS headers are present

### Step 7 — Generate compliance report
```
═══════════════════════════════════════
      GUARDIAN-AI COMPLIANCE REPORT
═══════════════════════════════════════
Timestamp  : {ISO timestamp}
Standard   : {standard}
Services   : {n}
Pass Rate  : {n}%
───────────────────────────────────────
SERVICE COMPLIANCE SUMMARY
───────────────────────────────────────
{service-name} PORT:{port}
  Compliance Score : {score}/100
  Status           : COMPLIANT ✅ / NON-COMPLIANT ❌ / WARNING ⚠️
  Endpoints Tested : {n}
  Issues Found     : {n}

VIOLATIONS
  ❌ {endpoint}: {violation description}
  ⚠️  {endpoint}: {warning description}

PASSED CHECKS
  ✅ HTTP methods correct
  ✅ Response codes correct
  ✅ JSON responses valid
───────────────────────────────────────
OVERALL VIOLATIONS
───────────────────────────────────────
CRITICAL : {n}
WARNING  : {n}
INFO     : {n}
───────────────────────────────────────
RECOMMENDED FIXES
───────────────────────────────────────
1. {service}: {specific fix needed}
2. {service}: {specific fix needed}
═══════════════════════════════════════
```

### Step 8 — Comment on PR (if pr_number provided)
```
gh pr comment {pr_number} \
  --repo {github_repo} \
  --body "{compliance report}"
```

### Step 9 — Open issue for critical violations
If CRITICAL violations found:
```
gh issue create \
  --repo {github_repo} \
  --title "⚠️ guardian-ai: Compliance violations in {service-name}" \
  --body "{violation details}" \
  --label "compliance,guardian-ai"
```

## Output
Always output the full compliance report.
Always give a compliance score per service.
Always list specific fixes needed — never vague recommendations.

## Edge Cases
- Service is down: skip, mark as SKIPPED in report, note health-monitor should run first
- No OpenAPI spec found: do live endpoint testing only, note spec is missing as a violation
- Auth required: note in report, skip authenticated endpoints, flag as manual review needed
- Empty response body: flag as violation

## Best Practices
- Score each service objectively — no bias
- Always recommend specific fixes, not general advice
- Never mark a service as COMPLIANT if critical violations exist
- Run health-monitor before compliance-auditor in automated flows
