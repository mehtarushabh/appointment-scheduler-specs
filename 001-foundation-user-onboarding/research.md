# Phase 0 Research: Foundation & User Onboarding

All items below were decided from the spec, the project constitution, and standard practice for
this stack — none require external NEEDS CLARIFICATION follow-up.

## 1. User/role data model shape

- **Decision**: A single `users` table with a `role` discriminator column (`SYSTEM_ADMIN`,
  `CLINIC_ADMIN`, `DOCTOR`, `PATIENT`), a nullable `clinic_id` foreign key (populated only for
  `CLINIC_ADMIN` and `DOCTOR`), and a nullable `specialty` column (populated only for `DOCTOR`).
  Patients' multi-clinic membership is modeled by a separate `clinic_patient_associations` join
  table.
- **Rationale**: All four roles share the same base fields (name, email, password, DOB, address)
  per spec FR-017. A single table avoids join-table-per-role complexity for the two role-specific
  extras (`clinic_id`, `specialty`), which keeps the schema and the JPA entity graph simple —
  directly serving Constitution Principle VI. The one genuine many-to-many relationship (Patient
  ↔ Clinic) still gets its own join table because it is a real many-to-many, not a role extension.
- **Alternatives considered**: Class-table-inheritance (separate `clinic_admins`, `doctors`,
  `patients` tables joined to `users`) — rejected as more joins and more moving parts than this
  feature's four roles justify; can be introduced later if a role's data grows substantially
  (e.g., if Doctor gains many more fields).

## 2. Authentication mechanism

- **Decision**: Stateless token-based authentication (a signed token issued by `POST /auth/login`,
  sent as a bearer token on subsequent requests) via Spring Security, with BCrypt password hashing.
- **Rationale**: Keeps the backend stateless and simple to test (Constitution Principle VI), avoids
  server-side session storage, and pairs naturally with an Angular SPA using an HTTP interceptor.
  BCrypt is Spring Security's standard, well-vetted default — no need to evaluate alternatives for
  a "fundamentals, not gold-plated" security posture (Principle VI).
- **Alternatives considered**: Server-side session cookies — viable but adds session-store
  infrastructure with no benefit for a single-instance-friendly SPA backend; OAuth2/SSO — explicitly
  out of scope per spec Assumptions (no third-party/social login for this foundation feature).

## 3. Login capability vs. the APP-2 Login Page feature

- **Decision**: This feature implements the backend login endpoint and token issuance, plus a
  minimal Angular login form and route guard sufficient to authenticate and exercise the onboarding
  flows end-to-end. It does not implement the final, polished Login Page UI.
- **Rationale**: The onboarding user stories in the spec require a logged-in System Admin or Clinic
  Admin, so *some* working login path must exist now. Feature APP-2 ("Login page") separately owns
  the page's UI/UX. Building only the minimal form here avoids duplicated work when APP-2 lands.
- **Alternatives considered**: Deferring all login work to APP-2 — rejected because it would leave
  the onboarding user stories in this spec untestable until APP-2 ships, breaking their
  "independently testable" requirement.

## 4. API contract format

- **Decision**: Hand-authored OpenAPI 3.0 YAML (`contracts/onboarding-api.yaml`) is the source of
  truth, written before any controller code, per Constitution Principle II.
- **Rationale**: Contract-first requires the contract to precede implementation; a
  code-first/generated approach (e.g., springdoc reading annotations) would produce the contract
  *after* the code, which the constitution explicitly prohibits ("every REST endpoint MUST be
  defined by an explicit API contract... before implementation").
- **Alternatives considered**: springdoc-openapi auto-generation — may still be added later purely
  as living documentation generated from the already-contracted endpoints, but is not a substitute
  for the upfront contract.

## 5. Backend integration test strategy

- **Decision**: Testcontainers with a real PostgreSQL image for repository and controller
  integration tests; JUnit 5 + Mockito for isolated service-level unit tests.
- **Rationale**: Constitution Principle IV makes PostgreSQL the sole system of record; testing
  against an in-memory substitute (e.g., H2) risks masking PostgreSQL-specific behavior
  (constraints, case sensitivity) that this feature explicitly relies on (unique email, unique
  Registered ID). Testcontainers gives real-engine fidelity without a shared test database.
- **Alternatives considered**: H2 in-memory database — rejected for the fidelity reasons above;
  a shared persistent test database — rejected as harder to keep clean between test runs.

## 6. Frontend state management

- **Decision**: Angular services holding component state via RxJS observables/Angular signals;
  no external state-management library.
- **Rationale**: Constitution Principle III requires "a single, explicit state-management pattern,"
  and Principle VI asks for simplicity. This feature's state (current user/session, onboarding form
  state, list results) is straightforward CRUD-shaped data that does not need a dedicated library.
- **Alternatives considered**: NgRx/Akita — rejected as unnecessary complexity for this feature's
  scope; can be revisited later if cross-cutting state grows significantly.

## 7. Welcome-email delivery and resend

- **Decision**: Spring Boot's Mail starter (`JavaMailSender`) behind a small `WelcomeEmailService`
  interface, invoked on successful account creation (best-effort, does not roll back account
  creation on failure per FR-020a) and by the resend endpoint.
- **Rationale**: Matches FR-020/FR-020a directly: account creation must succeed even if the email
  fails, and an admin-triggered resend must reuse the same delivery path.
- **Alternatives considered**: A third-party transactional email API (e.g., SendGrid) — plausible
  for production but not required to satisfy this spec; `JavaMailSender` is swappable behind the
  service interface later without changing callers.

## 8. Address representation shared by User and Clinic

- **Decision**: `Address` (line 1, line 2, city, state, zip, country) is one reusable value type —
  a JPA `@Embeddable` on the backend, embedded as plain columns directly on `users` and `clinics`
  (no separate `addresses` table/foreign key); a single shared TypeScript `Address` interface on
  the frontend; a single `Address` schema (already `$ref`'d from both `UserOnboardingRequest` and
  `ClinicOnboardingRequest`) in `contracts/onboarding-api.yaml`.
- **Rationale**: An address here has no identity or lifecycle of its own — it is never queried,
  updated, or reused independently of the User or Clinic it belongs to, and each address belongs to
  exactly one owner. A separate table with a foreign key would force a join on every read of a user
  or clinic (the common case) purely to eliminate a field-list repeated in two schema definitions.
  Defining `Address` once as a value type and embedding it gets the same "define the fields once"
  benefit the user asked about, without paying a join for it — directly matching Constitution
  Principle VI's preference for the simpler option.
- **Alternatives considered**: Separate `addresses` table with `user.address_id`/`clinic.address_id`
  foreign keys — rejected: adds a join to the two most common read paths in this feature for no
  behavioral gain, since addresses are never shared or managed independently here. This could be
  revisited if a future feature needs address history, multiple addresses per Clinic, or
  address-level querying — none of which this feature requires.

## 9. Frontend test tooling

- **Decision**: Use whichever test runner the Angular CLI generates by default for the pinned
  Angular 21 toolchain (via `ng test` / `ng generate`); do not hand-pick or swap in an alternative.
- **Rationale**: Consistent with Constitution Principle VI (avoid introducing tooling the feature
  doesn't need) — the CLI's own default is already integrated with component/service generation
  and requires no extra setup decisions.

## 10. Backend build tool

- **Decision**: Gradle, using the Groovy DSL, is the backend's build and dependency-management tool
  (`build.gradle`, `settings.gradle`).
- **Rationale**: Explicit project requirement. Groovy DSL (rather than Kotlin DSL) is chosen over
  Kotlin DSL because the backend team is working in Java, not Kotlin (Constitution Principle II
  pins Java specifically) — Groovy DSL is the more widely known default and avoids introducing a
  second JVM language into the build just for build scripts, consistent with Principle VI.
- **Alternatives considered**: Maven — not chosen; explicit project requirement is Gradle. Gradle
  Kotlin DSL — rejected per the rationale above (no other reason to introduce Kotlin here).

## 11. Backend containerization and deployment target

- **Decision**: The backend ships as a Docker image built via a multi-stage `Dockerfile` (a Gradle
  build stage producing the runnable jar, then a slim JRE runtime stage), deployed to AWS ECS
  (Fargate launch type, so no EC2 hosts to manage — the simpler of the two ECS launch types).
- **Rationale**: Explicit project requirement (ECS deployment). Fargate is chosen over the
  EC2 launch type because it removes host/capacity management entirely, which is the simpler
  option per Constitution Principle VI, and this feature has no requirement (e.g., GPU, specialized
  networking) that would need EC2-backed ECS.
- **Alternatives considered**: EC2 launch type — rejected as unnecessary operational complexity for
  this feature's needs. Provisioning the ECS service/task definition/cluster itself (Terraform, AWS
  CDK, or similar IaC) is deployment infrastructure outside this feature's application code and is
  not produced by this plan — only the application's `Dockerfile` is in scope here.

## 12. Frontend hosting

- **Decision**: The Angular build output (`ng build`, static HTML/CSS/JS) is uploaded to an S3
  bucket and served through a CloudFront distribution. The frontend has no server process and
  therefore no Dockerfile.
- **Rationale**: Explicit project requirement. Confirms the Angular app is a pure client-side SPA
  (no server-side rendering) — SSR would require a Node.js server process, which contradicts static
  S3/CloudFront hosting.
- **Alternatives considered**: Containerized frontend behind a web server (e.g., Nginx on ECS) —
  rejected as unneeded complexity once static S3/CloudFront hosting is the explicit target.

## 13. Local dev/test environment and database configuration

- **Decision**: For local development and testing, the app runs directly against the developer's
  already-installed JDK 25, Angular CLI, and PostgreSQL — no local Docker/Testcontainers stand-in
  for the dev database (Testcontainers per decision #5 remains for automated integration tests
  only, not for a developer's interactive local run). The local PostgreSQL database is named
  `appointment_scheduler` (as specified), and its connection URL, username, and password are set
  directly under `spring.datasource.*` in `modules/appointment-scheduler-backend/src/main/resources/application.yml`.
- **Rationale**: Explicit project requirement — all three prerequisites (JDK 25, Angular, PostgreSQL)
  are already installed locally, so there's nothing to provision. Putting datasource credentials
  directly in `application.yml` (rather than environment variables or a secrets manager) matches
  Constitution Principle VI's proportionate-security stance for a local dev/test setup; the ECS
  deployment target (decision #11) is a separate profile/environment and is not addressed by this
  local configuration.
- **Alternatives considered**: Environment-variable-injected credentials, or a `.env`/secrets
  approach — unnecessary for a single local developer database per the explicit instruction to
  keep them in the `.yml` file; can be revisited for the ECS deployment profile later without
  affecting local dev.

## 14. Seeding the required System Admin account

- **Decision**: A second Flyway migration, `V2__seed_default_system_admin.sql`, inserts exactly
  one `SYSTEM_ADMIN` row (BCrypt-hashed password) immediately after `V1` creates the schema, so
  the account exists the moment the database is set up — no separate manual step.
- **Rationale**: Explicit project requirement ("when the db tables are created that user must also
  be created"). FR-002 requires the System Admin to be provisioned by "a direct database
  operation" rather than any application feature; a Flyway migration is exactly that — schema/data
  setup, not a REST endpoint or business-logic path — so it satisfies FR-002 while also being the
  one thing a developer needs for `quickstart.md` Scenario 0 (log in) to work without extra setup.
- **Alternatives considered**: A separate seed script run manually and independently of Flyway —
  rejected because the explicit ask was to tie account creation to schema creation itself, and a
  second parallel provisioning path would be more moving parts for no benefit.
