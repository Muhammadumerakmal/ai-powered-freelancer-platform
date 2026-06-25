# AI-Powered Freelancer Marketplace Constitution

## 1. Project Vision
**Purpose:**
Build a scalable, secure, maintainable, and AI‑ready freelancer marketplace where clients post projects, freelancers submit proposals, contracts are managed, and future AI capabilities enhance hiring efficiency and project outcomes.

---

## 2. Core Engineering Principles

### Specification First Development (Non‑Negotiable)
- **Purpose:** Ensure all requirements are documented and validated before implementation.
- **Rationale:** Prevents costly rework, aligns stakeholders, and guarantees compliance with project goals.
- **Enforcement Rules:** No code may be written until specifications receive formal approval; specifications must include explicit acceptance criteria.

### Single Responsibility Principle
- **Purpose:** Each module/class should have one, unambiguous responsibility.
- **Rationale:** Improves maintainability and reduces coupling.
- **Enforcement Rules:** Refactor any module that handles multiple concerns; code reviews must verify adherence.

### Separation of Concerns
- **Purpose:** Divide the system into distinct layers (presentation, business logic, data access).
- **Rationale:** Enhances scalability and testability.
- **Enforcement Rules:** APIs must not expose internal implementation details; database schemas must reflect business rules only.

### DRY (Don’t Repeat Yourself)
- **Purpose:** Eliminate redundant code.
- **Rationale:** Reduces maintenance overhead and the risk of inconsistent behavior.
- **Enforcement Rules:** Extract repeated logic into shared utilities or services; static analysis tools must flag duplicated code.

### Convention Over Configuration
- **Purpose:** Standardized patterns reduce decision fatigue.
- **Rationale:** Simplifies onboarding and ensures consistency across the codebase.
- **Enforcement Rules:** Adopt default project conventions (file layout, naming, linting) unless a strong justification is documented.

### YAGNI (You Aren’t Gonna Need It)
- **Purpose:** Avoid over‑engineering by building only what is needed now.
- **Rationale:** Keeps the codebase lean and focused on current requirements.
- **Enforcement Rules:** Exclude any feature not explicitly scoped for the MVP; defer speculative capabilities to future iterations.

---

## 3. Architecture Principles

### Modular Architecture
- **Required Structure:** Separate modules for Users, Projects, Proposals, Contracts, Reviews.
- **Allowed Dependencies:** Direct dependencies between logically related modules.
- **Forbidden Coupling:** Circular dependencies between modules.

### MVC Pattern
- **Required Structure:**
  - **Model:** MongoDB schemas.
  - **View:** RESTful API endpoints (client‑facing).
  - **Controller:** Business‑logic handlers mediating between Model and View.

### Service Layer Pattern
- **Required Structure:** Services encapsulate business operations (e.g., Proposal Generation, Contract Management).
- **Allowed Dependencies:** Services may depend on other services but must not bypass repositories.

### Repository Pattern
- **Required Structure:** Dedicated repository classes handle all data‑access concerns.
- **Forbidden Coupling:** Business logic must never interact directly with MongoDB collections.

### API‑First Design
- **Required Structure:** Public contracts are defined as versioned REST APIs before any implementation begins.
- **Allowed Dependencies:** Internal services may evolve, but API contracts remain stable across releases.

---

## 4. Backend Standards
- **Node.js & Express.js:** Use ES2023 syntax; camelCase for identifiers; kebab‑case for file names.
- **MongoDB Collections:** `users`, `projects`, `proposals`, `contracts`, `reviews`.
- **REST APIs:** Resource‑based URIs (e.g., `/projects/{id}`).
- **Status Codes:** 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 422 Unprocessable Entity, 500 Internal Server Error.
- **JWT Authentication:** Access tokens (15 min) issued on login; refresh tokens stored in an HTTP‑only, Secure, SameSite=Strict cookie.
- **RBAC Authorization:** Roles = `client`, `freelancer`, `admin`. Permission checks enforced via middleware.

---

## 5. API Design Constitution
- **Endpoint Naming:** Use plural nouns (`/projects`, `/proposals`).
- **HTTP Methods:** GET, POST, PUT, PATCH, DELETE as appropriate.
- **Request Validation:** Middleware validates body and query parameters; rejects with 422 on failure.
- **Error Handling:** Return JSON `{ "code": <string>, "message": <string> }` with appropriate HTTP status.
- **Pagination:** `page` and `limit` query params; default limit = 20, max = 100.
- **Filtering & Sorting:** Standard query parameters (`filter[field]=value`, `sort=field,-field`).
- **Examples:**
  - `GET /projects?page=2&limit=20&filter[status]=open&sort=-createdAt`
  - `POST /proposals` with validated payload `{ projectId, freelancerId, coverLetter, bidAmount }`.

---

## 6. Database Constitution
- **Schema Basics:** All collections include `createdAt`, `updatedAt`, `deletedAt` (soft‑delete flag).
- **User Schema:** `_id`, `name`, `email`, `role`, `hashedPassword`, `profile`, `createdAt`, `deletedAt`.
- **Project Schema:** `_id`, `clientId`, `title`, `description`, `budget`, `deadline`, `status`, `createdAt`, `deletedAt`.
- **Proposal Schema:** `_id`, `projectId`, `freelancerId`, `coverLetter`, `bidAmount`, `status`, `createdAt`.
- **Contract Schema:** `_id`, `proposalId`, `terms`, `signedAt`, `status`.
- **Review Schema:** `_id`, `contractId`, `rating`, `comment`, `createdAt`.
- **Indexes:** Frequently queried fields (`userId`, `projectId`, `status`).
- **Soft Delete Strategy:** Set `deletedAt` timestamp; queries automatically filter `deletedAt: null`.

---

## 7. Security Constitution
1. **Password Hashing:** BCrypt with minimum 12 salt rounds.
2. **Authentication:** JWT with short‑lived access tokens; refresh tokens stored securely.
3. **Authorization:** Role‑based checks on every protected endpoint.
4. **Input Validation & Sanitization:** All external input validated against JSON schemas; reject malicious payloads.
5. **Rate Limiting:** 100 requests/minute per IP/user.
6. **Secure Cookies:** `HttpOnly`, `Secure`, `SameSite=Strict`.
7. **Secrets Management:** Load all secrets from environment variables; never commit to source control.
8. **File Uploads:** Validate MIME type, size ≤ 5 MB; store outside web root; scan for malware.

---

## 8. Quality Standards
- **Maintainability:** Code must pass ESLint with the project’s strict ruleset; cyclomatic complexity ≤ 10 per function.
- **Readability:** Use clear naming, JSDoc comments for public APIs, and inline comments where logic is non‑obvious.
- **Testability:** 80 % minimum coverage on core modules; unit tests for services and repositories; integration tests for API routes.
- **Reliability:** Automated health‑check endpoint; graceful degradation on dependent service failure.
- **Scalability:** Stateless Express services; horizontal scaling via container orchestration (e.g., Docker/K8s).

---

## 9. Documentation Standards
Every feature specification must contain:
- Problem Statement
- User Stories (INVEST format)
- Functional Requirements
- Non‑Functional Requirements
- Business Rules
- Acceptance Criteria
- API Requirements (endpoints, contracts)
- Data Requirements (schema changes, migrations)

---

## 10. Testing Constitution
- **Unit Tests:** Mocha/Chai for pure functions and services.
- **Integration Tests:** SuperTest against API routes with an in‑memory MongoDB instance.
- **API Tests:** Validate request/response schemas, error handling, pagination.
- **Validation Tests:** Ensure request validators reject malformed input.
- **Minimum Expectations:** All new code must be covered by at least one test case; existing critical paths retain ≥ 80 % coverage.

---

## 11. Performance Standards
- **API Response Time:** ≤ 200 ms (95th percentile) for standard endpoints.
- **Pagination:** Must not exceed 500 ms for page = 1, limit = 100.
- **Query Optimization:** Use indexes on all filterable fields; avoid full collection scans.
- **Scalability:** System must handle 1 000 concurrent users with ≤ 5 % error rate.

---

## 12. AI Readiness Principles
- **Data Quality:** Store structured metadata for each project/proposal (tags, categories, timestamps).
- **Metadata Collection:** Capture interaction logs, decision rationales, and outcome metrics for future model training.
- **Auditability:** Every AI‑generated recommendation must be logged with input context and confidence score.
- **Explainability:** Provide explanations for AI‑driven matches or estimations via a transparent API.
- **Integration Boundaries:** AI services are accessed via a dedicated internal micro‑service; core business logic remains independent.

---

## 13. MVP Development Rules
**In Scope:** Authentication, Profiles, Projects, Proposals, Contracts, Reviews.
**Out of Scope (post‑MVP):** Payments, Messaging, Push Notifications, Advanced AI features (proposal generator, skill matching, estimations, profile analysis).

---

## 14. Decision‑Making Framework
When conflicts arise, prioritize in this order:
1. **Security** – Must never be compromised.
2. **Correctness** – Functional behavior must be accurate.
3. **Maintainability** – Code should remain clean and understandable.
4. **Scalability** – System must grow with demand.
5. **Performance** – Optimize only after the above.
6. **Developer Convenience** – Helpful but secondary to the above criteria.

---

## 15. Definition of Done
A feature is considered complete when:
- Specification approved by stakeholders.
- Architecture plan approved.
- Tasks generated and assigned.
- Implementation merged to `main`.
- All unit/integration tests pass (coverage ≥ 80 %).
- Documentation (spec, API docs, rollout notes) updated.
- Acceptance criteria verified in a staging environment.

---

**Version:** 1.0.0 | **Ratified:** 2026‑06‑25 | **Last Amended:** 2026‑06‑25
