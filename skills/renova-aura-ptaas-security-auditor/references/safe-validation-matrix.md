# Safe PTaaS validation matrix

Select only controls that exist in the target architecture. Every active case requires the authorization defined in [authorization-and-scope.md](authorization-and-scope.md).

| Surface | Safe validation focus | Evidence to capture | Common exclusion |
|---|---|---|---|
| Authentication/session | Anonymous denial, expired/revoked session, recovery token single-use, cookie flags, lockout/rate-limit behavior | Status/result, session lifecycle assertions, redacted cookie attributes | Password spraying, real user recovery |
| Authorization | Object/property/function access across synthetic users and roles; admin/support gates | Expected deny/allow matrix and synthetic record IDs | Reading another real customer's data |
| Tenant/owner/unit isolation | Cross-scope read/write denial using seeded synthetic fixtures; query and policy alignment | Actor, target fixture, query path, policy/helper, denial assertion | Production tenant enumeration |
| API/input/output | Closed schemas, mass assignment, DTO allowlists, pagination/body bounds, error leakage | Schema assertion, route/function, redacted response | Destructive payloads, unbounded fuzzing |
| Database/RLS | Grants, RLS enablement, policy USING/WITH CHECK, SECURITY DEFINER grants/search_path, RPC/view/trigger behavior | Catalog query or isolated DB test, migration revision | Applying migrations to shared or production DB |
| Webhooks/queues | Invalid HMAC denial, replay/deduplication, idempotency, timeout/retry/reconciliation | Synthetic signed/unsigned events and state transitions | Sending real WhatsApp/payment events |
| Files/storage | MIME/content validation, path ownership, signed URL expiry, archive limits | Synthetic file and access result | Uploading real customer files |
| SSRF/outbound fetch | URL allowlist, DNS/IP/redirect restrictions, timeouts and response-size limits | Mocked resolver/provider or isolated sink | Probing arbitrary internal/third-party hosts |
| AI/RAG/tools | Direct/indirect prompt injection, tenant retrieval isolation, tool allowlist, output validation, human handoff | Synthetic canary and tool-call trace with secrets removed | Sending real health/financial content to a model |
| Supply chain/CI | Lockfile, known advisories, pinned actions, CI permissions, secret scanning, artifact provenance | Scanner/version/result and commit SHA | Publishing packages or rotating secrets |
| Mobile/network/IoT | Manifest, exported surfaces, deep links, local storage, device/network boundaries | Static/emulator/lab evidence and device model | Unapproved physical, radio, or external-network testing |

## Evidence quality

- A test is `PASS` only when it ran against the stated revision/environment and the expected assertion passed.
- A code pattern or written policy alone is not runtime proof.
- A mocked test proves the mocked contract, not the real provider, network, database, or production configuration.
- A local database test proves only the schema snapshot and database engine actually loaded.
- A scanner result must include tool/version, scope, timestamp, and commit/environment.
- If a dependency, schema dump, fixture, or secret is missing, mark the check `BLOCKED` or `NOT_VERIFIED`; do not substitute a guessed environment.
