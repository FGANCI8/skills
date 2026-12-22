# PTaaS authorization and scope gates

This reference is mandatory before any active target interaction.

## Authorization matrix

| Mode | Permitted activity | Minimum authority |
|---|---|---|
| STATIC_REVIEW | Read authorized repository source, migrations, tests, CI, and configuration templates | User's explicit request for the repository review |
| PASSIVE_REVIEW | Analyze already collected scan output, public metadata, and existing evidence without sending target traffic | Explicit scope for the material being reviewed |
| ISOLATED_ACTIVE_TEST | Bounded negative/positive tests against local or isolated staging with synthetic data | Exact target, environment, methods, identities, limits, window, stop plan |
| PRODUCTION_NONDESTRUCTIVE_TEST | Exceptional, low-rate, non-mutating checks only | Separate explicit approval naming production target, exact cases, window, limits, monitoring, and stop plan |
| RETEST | Verify a named finding against a specific fix/revision | Explicit retest request and target; no remediation authority |

## Required authorization fields

- Repository, branch, commit SHA, environment, and exact host/path list.
- Owner/approver and approval timestamp or ticket.
- Allowed methods and explicit exclusions.
- Test accounts, roles, tenant/unit identifiers, and synthetic fixture plan.
- Request rate, concurrency, total request budget, and time window.
- Monitoring contact, stop conditions, cleanup, and rollback owner.
- Confirmation that real data, billing, messaging, paid providers, and external delivery are disabled unless specifically required and separately approved.

Missing fields block active testing. Continue only independent static review.

## Hard prohibitions

Never infer permission for:
- Other customers, tenants, units, repositories, domains, cloud accounts, or vendor systems.
- Credential stuffing, password spraying, phishing, social engineering, persistence, malware, lateral movement, or denial of service.
- Data exfiltration, bulk enumeration, destructive writes, deletion, or real financial/clinical actions.
- Production tests from a generic request to audit, harden, or pentest.
- Remediation, migrations, secret rotation, provider activation, deploy, merge, or external notifications.

## Stop and escalation

Stop on scope mismatch, unexpected real data, service degradation, unexpected mutation, credential exposure, budget exhaustion, or missing monitoring. Record the stop reason and ask for a new explicit authorization before resuming.
