# PTaaS security assessment

## 1. Executive result

- Project:
- Repository / branch / commit:
- Environment:
- Assessment date:
- Mode: STATIC_REVIEW | PASSIVE_REVIEW | ISOLATED_ACTIVE_TEST | PRODUCTION_NONDESTRUCTIVE_TEST | RETEST
- Result: FINDINGS | NO_FINDINGS_IN_SCOPE | BLOCKED | PARTIAL
- This report is not a blanket certification or deployment approval.

## 2. Authorization and safety boundary

- Approval owner/reference:
- Exact targets and paths:
- Allowed methods:
- Exclusions:
- Test identities and synthetic fixtures:
- Time/rate/request budget:
- Stop conditions:
- Real data / paid providers / external delivery status:

## 3. Architecture and attack surface

Describe the actual identity model, data classification, trust boundaries, privileged operations, and relevant entry points. Distinguish confirmed architecture from assumptions.

## 4. Coverage matrix

| Control / surface | Status | Revision / environment | Evidence | Limitation |
|---|---|---|---|---|
| | PASS / FAIL / BLOCKED / NOT_RUN / NOT_VERIFIED | | | |

## 5. Findings

For each finding:

- ID:
- Severity / confidence:
- Title:
- Affected component and exact path:
- Preconditions and required actor:
- Evidence and safe reproduction:
- Expected versus observed behavior:
- Impact:
- Recommended correction:
- Retest acceptance criteria:
- Data/production impact: none / unknown / explicitly authorized:

## 6. Exclusions and residual risk

List untested surfaces, unavailable tools, missing runtime evidence, dependencies, and any scope limitations.

## 7. Prioritized next actions

Separate:
- EXECUTE NOW — only already authorized, non-sensitive checks.
- PLAN — fixes or further tests needing a decision/approval.
- ARCHIVE — not applicable or deferred.

## 8. Retest record

| Finding ID | Fix revision | Test performed | Result | Remaining risk |
|---|---|---|---|---|
| | | | | |

## 9. Honest conclusion

State exactly what was tested and what was not. Never convert `NO_FINDINGS_IN_SCOPE` into `SAFE_TO_DEPLOY` when runtime, production, external integration, or high-risk paths remain unverified.
