# Phase 0 Research: Environment Setup Guide

## 1. Tool versions cited in the README come from this repo's own build files, not invented

**Decision**: Every version number in the README (Java, Spring Boot, Gradle, Angular, npm,
PostgreSQL, LocalStack) is copied from where this project already pins it, not stated from memory:

| Tool | Version | Source in this repo |
|---|---|---|
| Java | 25 | `appointment-scheduler-backend/build.gradle` (`JavaLanguageVersion.of(25)`) |
| Spring Boot | 3.5.16 | same `build.gradle` |
| Gradle (wrapper) | 9.5.1 | `appointment-scheduler-backend/gradle/wrapper/gradle-wrapper.properties` |
| Angular | ^21.0.5 (CLI) / ^21.0.0 (framework) | `appointment-scheduler-web-ui/package.json` |
| npm | 11.16.0 | same `package.json`'s `packageManager` field |
| PostgreSQL | 16 | `AbstractIntegrationTest.java`'s Testcontainers pin (`postgres:16-alpine`) — the version this project's own integration tests already validate against, so it's the correct version for every environment, not a separately-chosen one |
| LocalStack | 3.8.1 | `appointment-scheduler-backend/README.md`'s existing Local Development section (already documents the `:latest`-tag licensing trap) |

**Rationale**: FR-002/FR-003 require the README to be accurate and runnable, not generic —
citing the repo's own pinned versions is the only way a reader ends up with a toolchain that
actually matches what the code was built against. Node.js itself has no explicit version pin
anywhere in this repo (no `.nvmrc`/`engines` field) — the README states "a Node.js version
compatible with Angular 21" rather than inventing a specific number the repo doesn't itself commit
to.

**Alternatives considered**: Stating versions generically ("a recent Java version") — rejected,
fails FR-002's "not just the tools' names" bar and risks a reader hitting a toolchain mismatch the
README should have caught.

## 2. A backend Dockerfile is a missing prerequisite for the Test/Prod section, and belongs in this feature

**Finding**: The Constitution's Technology Stack Requirements already mandates "The backend MUST be
built and shipped as a Docker image; this is how it is deployed to AWS ECS" — but no `Dockerfile`
exists anywhere in this repository today (confirmed by a repo-wide search). Without one, the
Test/Prod section's `docker build` step in the README would document a command that doesn't
actually run (violates FR-003's "runnable commands, not prose").

**Decision**: Add a minimal `Dockerfile` at
`appointment-scheduler-backend/Dockerfile` as part of this feature's implementation — a
standard multi-stage build (a Gradle build stage producing the boot jar via `./gradlew bootJar`,
then an `eclipse-temurin:25-jre` runtime stage copying just that jar) — and reference it from the
README's Test/Prod section.

**Rationale**: This is an application build artifact the documented commands depend on, not AWS
resource provisioning — spec.md's Assumptions scope out Terraform/CloudFormation/Console
provisioning of the Aurora cluster, buckets, ECS cluster, and CloudFront distribution specifically,
not a file inside this repository that the app's own Constitution already requires to exist.
Skipping it would leave FR-003 unsatisfied for the one section that most needs a genuinely runnable
command.

**Alternatives considered**: Documenting the `docker build` step without a Dockerfile, leaving
"create one" as an unstated prerequisite — rejected, this is exactly the kind of command that
"fails as written" SC-001/SC-003 exist to prevent.

## 3. Demo's backend/frontend process management: systemd + nginx, matching `deployment-environments.md`

**Decision**: Reuse the exact shape already decided in `deployment-environments.md`'s Demo
section — the backend jar (`./gradlew bootJar`) runs as a systemd service with an `EnvironmentFile`
holding that machine's config values; the frontend's built static files
(`npm run build` → `dist/appointment-scheduler-web-ui/browser/`) are served by nginx, which also
reverse-proxies `/api/` to the local backend to satisfy the same-origin routing rule already
established there. The README's Demo section gives the literal commands (`gradlew bootJar`,
`systemctl enable --now`, `npm run build`, the nginx `location` block) rather than re-deriving the
architecture, which `deployment-environments.md` already covers and the README links to per
FR-005.

**Rationale**: This decision was already made in this project (this same session,
`deployment-environments.md`) — Principle I requires citing that precedent rather than
re-deriving it, not proposing a second, potentially-inconsistent approach.

**Alternatives considered**: None re-evaluated here — see `deployment-environments.md` for the
original alternatives considered (a container on the Demo box, etc.), which this feature doesn't
revisit.

## 4. Test/Prod deploy commands use placeholder resource identifiers, clearly marked

**Decision**: The README's Test/Prod commands (`docker build`/`docker push` to ECR,
`aws ecs update-service --force-new-deployment`, `aws s3 sync` for the frontend build, a CloudFront
invalidation) use obviously-named placeholders (`<test-or-prod-ecr-repo>`, `<cluster-name>`,
`<service-name>`, `<frontend-bucket>`, `<distribution-id>`) rather than inventing specific-looking
fake AWS resource names or IDs that could be mistaken for real ones.

**Rationale**: spec.md's Assumptions already scope this feature to configuring/deploying against
resources that already exist, not provisioning them — since this feature doesn't create those
resources, it cannot know their real names/IDs. A placeholder makes the substitution point obvious;
a plausible-looking fake value risks someone copy-pasting it as though it were real.

**Alternatives considered**: Omitting the AWS CLI commands entirely and only describing them in
prose — rejected, fails FR-003 the same way skipping the Dockerfile would have.

## 5. File location: `appointment-scheduler-specs/README.md`

**Finding**: Already decided in `spec.md`'s Assumptions (top level of `appointment-scheduler-specs/`,
not nested under this feature's own numbered subfolder) — restated here only for continuity per
Principle I; not re-derived.
