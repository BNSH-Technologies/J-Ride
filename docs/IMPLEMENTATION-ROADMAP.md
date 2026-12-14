# J-Ride — Implementation Roadmap

**Canonical implementation roadmap** · Baseline: 2026-12-14 · **NOT ASSESSED**

Repository: `BNSH-Technologies/J-Ride`. This roadmap governs requirements, implementation, security, testing, release and operations. Establish project scope, users, data classes, supported platforms and integrations from repository evidence; unknowns remain NOT ASSESSED.

## Industry baseline

- [NIST SSDF SP 800-218 v1.1](https://csrc.nist.gov/pubs/sp/800/218/final) — secure development lifecycle.
- [OWASP ASVS 5.0.0](https://asvs.owasp.org/), [OWASP Top 10](https://owasp.org/www-project-top-ten/) and [Cheat Sheets](https://cheatsheetseries.owasp.org/) — web/API verification at a risk-appropriate level.
- [CWE](https://cwe.mitre.org/) — weakness classification.
- [SLSA v1.2](https://slsa.dev/spec/v1.2/) and [OpenSSF Scorecard](https://scorecard.dev/) — supply-chain security.
- Applicable [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) and vendor hardening guidance.
- Adapt to infrastructure, mobile, firmware, data and documentation scope. No certification claim is implied.

## Requirements and architecture traceability

- [ ] Identify authoritative PRD and map each requirement to code/config, tests and acceptance evidence.
- [ ] If PRD is absent, record it and decide whether a PRD is required before further delivery.
- [ ] Reconcile stale/contradictory docs; maintain one authoritative source per topic.
- [ ] Document system context, roles, data classification, interfaces, trust boundaries, data flows and threat model.
- [ ] Maintain architecture and ADRs; link existing security findings, release and operations documents.

## Delivery phases

| Phase | Deliverable / exit gate | Status |
|---|---|---|
| P0 Discovery | Inventory PRD, source, tests, dependencies, CI, deployment and docs | NOT ASSESSED |
| P1 Design | Architecture, threat model, data flows, ADRs and acceptance criteria | NOT ASSESSED |
| P2 Foundation | Reproducible build, secure config/secrets, CI and test harness | NOT ASSESSED |
| P3 Implementation | Traceable features, migrations and acceptance tests | NOT ASSESSED |
| P4 Assurance | Security, SCA, static, integration, privacy and recovery tests | NOT ASSESSED |
| P5 Release | Version, notes, SBOM, provenance/signing where feasible, deployment and rollback | NOT ASSESSED |
| P6 Operations | Monitoring, audit, backup/restore, incident response and vulnerability handling | NOT ASSESSED |

## Security, privacy and reliability

- [ ] Threat model critical assets, attack surface, trust boundaries and abuse cases.
- [ ] Verify authentication, server-side authorization, role separation and least privilege.
- [ ] Validate inputs/outputs, injection, file handling, CSRF/session protections and rate limits as applicable.
- [ ] Scan secrets and protect credentials in source, logs, images, CI and release artifacts.
- [ ] Review encryption, key/certificate lifecycle, PII minimization, retention, deletion and audit logs.
- [ ] Review dependencies, licenses, provenance, patching, CI permissions, branch protection and workflow pinning.
- [ ] Review network exposure, container/host hardening, service accounts, filesystem permissions and backup/recovery.
- [ ] Track each issue with ID, severity, confidence, exact path/line, evidence, impact, standard mapping, remediation, verification and residual risk.

## Quality and release gates

- [ ] Unit, integration, end-to-end, authorization and negative tests.
- [ ] Static analysis, lint/type checks, dependency/SCA, license and secret scanning.
- [ ] IaC/container/configuration scans where applicable.
- [ ] SBOM and artifact integrity/provenance; signing where supported.
- [ ] Performance, compatibility, resilience and privacy checks as applicable.
- [ ] Migration, backup restore, rollback and disaster-recovery rehearsal for stateful systems.
- [ ] Release requires CI evidence and no unresolved release-blocking findings.

## Deployment and documentation

Document prerequisites, environments, ports/network flows, configuration and secret provisioning, persistent data, migrations, health checks, logging/monitoring, backup/restore, upgrade, rollback, support and incident response. Maintain authoritative PRD, architecture/ADR, SECURITY, test, install, operations/recovery and troubleshooting docs; cross-link existing materials and consolidate duplicate plans.

## Work register

Statuses: **NOT ASSESSED, OPEN, PLANNED, IN PROGRESS, BLOCKED, FIXED—UNVERIFIED, VERIFIED, ACCEPTED RISK**. VERIFIED requires implemented fix, test/evidence, reviewer and date. Accepted risk requires rationale, approver and review date.

| ID | Task | Priority | Status | Acceptance evidence |
|---|---|---|---|---|
| ENG-001 | PRD, architecture and repository traceability | High | NOT ASSESSED | Requirements-to-code/test map |
| SEC-001 | Threat model and security verification | Critical | NOT ASSESSED | Control matrix and test evidence |
| QA-001 | Automated quality/security gates | High | NOT ASSESSED | Passing CI reports |
| OPS-001 | Production deployment, rollback and recovery | High | NOT ASSESSED | Approved rehearsal evidence |

Each finding includes severity, confidence, exact path/line, evidence, impact, control mapping, fix, verification, dependencies, known owner and residual risk.

## Change control

Documentation-only changes may proceed. Production, credentials, customer/employee data, network exposure, destructive migrations and persistent storage changes require explicit approval, backup, change plan and rollback. Never claim fixes without implementation and verification. Review every audit cycle; preserve evidence and history.

## Review log

| Date | Result |
|---|---|
| 2026-12-14 | Canonical roadmap baseline created; project-specific status NOT ASSESSED pending evidence-based review |


## Source-level security review — 2026-12-15

**Scope actually inspected:** README, this roadmap, backend server bootstrap, Socket.IO handlers, user and ride route declarations, JWT middleware, backend package manifest and environment example. Frontend, remaining controllers/routes/models, CI workflows, full lockfile contents, deployment runtime, tests and live services were not fully reviewed. No tests, dependency audit or penetration test were run.

### Findings

#### JRIDE-SEC-001 — Critical — unauthenticated Socket.IO identity, location and room/message operations
- **Status:** OPEN
- **Confidence:** High
- **Evidence:** `Backend/socket.js`: connection handler accepts `join` with caller-supplied `userId` and `userType` and writes the socket ID to user/captain records without authenticating the connection; `update-location-captain` accepts caller-supplied user ID and location; `join-room` joins any supplied room; `message` emits to a caller-supplied ride room and persists caller-supplied sender identity/content. No socket authentication or per-event ride membership authorization is present in this file.
- **Impact / assets:** An unauthenticated network client may impersonate user/captain socket presence, overwrite location, subscribe to arbitrary ride rooms, and inject or observe ride chat events. This threatens rider/captain safety, location privacy and ride integrity.
- **Mapping:** CWE-306, CWE-862, CWE-639; OWASP ASVS 5.0 V4 Access Control, V13 API/Web Service and V9 Communications; OWASP WebSocket Security Cheat Sheet.
- **Remediation:** Authenticate the Socket.IO handshake using the same verified identity/session authority as HTTP; derive identity and role server-side, never trust client-supplied IDs/roles; authorize every event against ride participants and current state; restrict room membership; validate and bound payloads; rate-limit events; avoid logging sensitive identifiers; revoke/disconnect sessions on logout/token expiry.
- **Verification:** unauthenticated handshake rejected; forged user IDs/roles rejected; non-participants cannot join/read/write ride rooms; revoked/expired tokens disconnect; location update limited to authenticated captain's own record; malformed/oversized/replayed events fail closed; integration tests cover all event names and cross-tenant ride IDs.
- **Residual risk:** High until server-side socket identity and object-level authorization are implemented and tested.

#### JRIDE-SEC-002 — Critical — ride chat and cancellation routes lack authentication middleware
- **Status:** OPEN
- **Confidence:** High
- **Evidence:** `Backend/routes/ride.routes.js`: `GET /chat-details/:id` is registered without authentication; `GET /cancel` has no authentication middleware and accepts a ride ID in the query string. Other route declarations in this file do use `authUser` or `authCaptain`, demonstrating inconsistent protection.
- **Impact / assets:** Depending on controller behavior, unauthenticated callers may retrieve ride chat details or cancel rides by identifier. Ride messages, trip status and customer/driver operations are affected. Controller-level checks were not inspected in this pass, so the precise exploitability of each handler remains to be confirmed.
- **Mapping:** CWE-306, CWE-862, CWE-639; OWASP ASVS V4 and V13; OWASP API1 Broken Object Level Authorization.
- **Remediation:** Require authentication on both routes; enforce object-level membership and role/state authorization inside controllers/service layer; use a state-changing HTTP method for cancellation; validate identifiers and add audit/rate limits.
- **Verification:** unauthenticated calls return 401; authenticated non-participants receive 403/404 without data leakage; only authorized rider/captain can perform permitted cancellation transitions; CSRF protections apply if cookie auth is used; tests cover guessed IDs and race conditions.
- **Residual risk:** High pending controller review and endpoint tests.

#### JRIDE-SEC-003 — High — permissive cross-origin policy on HTTP and Socket.IO
- **Status:** OPEN
- **Confidence:** High
- **Evidence:** `Backend/server.js` calls `app.use(cors())` without an explicit origin policy. `Backend/socket.js` configures Socket.IO with `origin: "*"` and GET/POST methods.
- **Impact / assets:** Any origin can initiate cross-origin requests/connections subject to browser credential rules and endpoint controls. This increases exposure if cookie-authenticated routes or sensitive socket events are reachable; it is especially concerning alongside missing socket authentication.
- **Mapping:** CWE-942; OWASP ASVS V13 and V14; OWASP CORS Cheat Sheet.
- **Remediation:** Define exact production frontend origins per environment; disable wildcard origins in production; explicitly define allowed methods/headers and credential policy; reject unknown origins at both HTTP and socket layers. Treat CORS as browser policy, not authentication.
- **Verification:** approved origins succeed; unapproved origins fail preflight/handshake; credentialed requests cannot be made from arbitrary origins; development configuration is isolated from production.
- **Residual risk:** Medium/high until origin policy is explicit and tested.

#### JRIDE-SEC-004 — Medium — authentication middleware may expose token verification error objects
- **Status:** OPEN
- **Confidence:** High
- **Evidence:** `Backend/middlewares/auth.middleware.js` returns the caught JWT verification `error` object in JSON responses in both user and captain authentication handlers.
- **Impact / assets:** Internal token-validation details may be disclosed to clients and produce inconsistent error responses.
- **Mapping:** CWE-209; OWASP ASVS V7 Error Handling and Logging.
- **Remediation:** Return stable generic 401 responses; log sanitized diagnostics server-side with correlation IDs; never serialize exception objects or token material.
- **Verification:** malformed, expired, invalid-signature and wrong-audience tokens produce uniform non-sensitive responses; protected logs contain no raw token or personal data.

### Project-specific governance and release gates

- Treat this as a ride-booking web/API and real-time location service. Select **OWASP ASVS Level 2** as the provisional target because accounts, location, ride state and communications are sensitive; document any justified Level 3 controls separately. This is a target, not a compliance claim.
- Establish a PRD/requirements traceability matrix for rider, captain, booking, matching, fare, location, chat, cancellation, email verification and account recovery. README feature statements are not acceptance evidence.
- Record architecture, data-flow/threat model and ADRs for identity/session handling, socket authorization, location retention, room membership, CORS and external map/email providers.
- Add automated backend unit/integration tests; the current backend `test` script deliberately exits with “no test specified”, so test coverage is NOT ASSESSED and the automated test gate is currently absent.
- Retain both npm lockfiles; use `npm ci` in CI, add dependency/SCA and secret scanning, static analysis, license review, SBOM and least-privilege CI permissions. CI workflow and lockfile dependency advisories were not inspected in this pass.
- Define location/chat retention, deletion, access audit and incident handling; no retention policy was found in the inspected README/route/bootstrap materials.
- Production release is blocked until JRIDE-SEC-001 and JRIDE-SEC-002 are remediated and verified, the origin policy is constrained, and endpoint authorization tests pass.
- Owners and delivery dates are unassigned; do not infer owners from repository ownership.

### Review log

| Date | Result |
|---|---|
| 2026-12-15 | Inspected the backend bootstrap, Socket.IO event handlers, selected route declarations, auth middleware, package manifest and environment example. Four findings recorded. No code changes or tests performed. |
