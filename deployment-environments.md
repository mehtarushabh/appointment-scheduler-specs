# Deployment & Environment Configuration

This documents how the same backend/frontend build is configured differently across the four
environments this project runs in, and exactly how to run/deploy each one. It assumes the
underlying AWS resources (Aurora cluster, S3 buckets, IAM roles, ECS cluster, CloudFront
distribution) already exist — this is application-configuration documentation, not an
infrastructure-provisioning guide.

## The four environments

| Environment | Backend | Frontend | Database | Object storage |
|---|---|---|---|---|
| **Dev** (a developer's laptop) | `./gradlew bootRun`, local JVM | `ng serve` (`proxy.conf.json`) | Local PostgreSQL | LocalStack (Docker) |
| **Demo** (Ubuntu box, local network) | systemd service, local JVM | nginx, serving `ng build` output | Local PostgreSQL on the same box | LocalStack (Docker) on the same box |
| **Test** (AWS) | ECS/Fargate service | S3 + CloudFront | Aurora PostgreSQL (Test cluster) | Real S3 bucket (Test) |
| **Prod** (AWS) | ECS/Fargate service | S3 + CloudFront | Aurora PostgreSQL (Prod cluster) | Real S3 bucket (Prod) |

**One configuration mechanism everywhere: environment variables.** Every value that differs by
environment — secret or not — is supplied as an environment variable, sourced however that
environment's own platform naturally provides them (an ECS task definition's `environment`/
`secrets` lists, a systemd unit's `EnvironmentFile`, a local shell/`.env` file). Spring Boot already
lets any OS environment variable override the corresponding value in `application.yml` with no code
change — no per-environment `application-{profile}.yml` files are needed at this number of
properties (~11). If the property count grows enough that this table becomes unwieldy, revisit
profile files then; introducing a second mechanism now for values that are all simple, flat
overrides isn't worth the added complexity (Constitution Principle VI).

## Property reference

Every environment-specific value in `application.yml`, and the environment variable that overrides
it (Spring's relaxed binding: the property path, uppercased, with `.`/`-` replaced by `_`).

| `application.yml` property | Environment variable | Secret? | Dev / Demo | Test / Prod |
|---|---|---|---|---|
| `spring.datasource.url` | `SPRING_DATASOURCE_URL` | No | `jdbc:postgresql://localhost:5432/appointment_scheduler` | Aurora cluster endpoint, e.g. `jdbc:postgresql://<test-or-prod-cluster>.cluster-xxxx.us-east-1.rds.amazonaws.com:5432/appointment_scheduler` |
| `spring.datasource.username` | `SPRING_DATASOURCE_USERNAME` | No | local Postgres user | Aurora app user (least-privilege, not the master user) |
| `spring.datasource.password` | `SPRING_DATASOURCE_PASSWORD` | **Yes** | local Postgres password | from Secrets Manager |
| `spring.mail.host` / `.port` | `SPRING_MAIL_HOST` / `SPRING_MAIL_PORT` | No | a local catch-all SMTP dev server | your real SMTP provider (e.g. Amazon SES SMTP endpoint) |
| `appointment-scheduler.security.token-secret` | `APPOINTMENT_SCHEDULER_SECURITY_TOKEN_SECRET` | **Yes** | any non-empty local value | a real random secret, unique per environment, from Secrets Manager |
| `appointment-scheduler.integrations.google-maps.api-key` | `APPOINTMENT_SCHEDULER_INTEGRATIONS_GOOGLE_MAPS_API_KEY` | **Yes** | dev-restricted key | env-restricted key (from Secrets Manager, or a Google Cloud key restricted by HTTP referrer to that environment's domain) |
| `appointment-scheduler.integrations.s3.region` | `APPOINTMENT_SCHEDULER_INTEGRATIONS_S3_REGION` | No | `us-east-1` (arbitrary — LocalStack ignores it) | the real region your bucket lives in |
| `appointment-scheduler.integrations.s3.bucket` | `APPOINTMENT_SCHEDULER_INTEGRATIONS_S3_BUCKET` | No | any local bucket name | that environment's own bucket, e.g. `appointment-scheduler-photos-test` / `-prod` — **never share one bucket across environments** |
| `appointment-scheduler.integrations.s3.endpoint-override` | `APPOINTMENT_SCHEDULER_INTEGRATIONS_S3_ENDPOINT_OVERRIDE` | No | `http://localhost:4566` (LocalStack) | **unset** — blank means "talk to real AWS S3" |
| — (SDK default credential chain) | `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | **Yes**, Dev/Demo only | `test` / `test` (LocalStack doesn't validate these) | **do not set these** — the ECS task's IAM role supplies credentials automatically (`S3Config.java`'s own doc comment already calls this out); a static key/secret in Test/Prod would be a standing credential to leak |

Not in this table (`server.port`, `management.health.mail.enabled`, `token-expiry-minutes`) because
there's no current reason for them to differ by environment — leave them at their `application.yml`
defaults everywhere unless a real need comes up.

## Same-origin frontend/API routing (all four environments)

The Angular app calls the backend with **relative** URLs (`/api/v1/...`, see
`proxy.conf.json`/every `HttpClient` call) — there is no `environment.ts` base-URL switch and no
CORS configuration anywhere in the backend. That's deliberate and keeps the app itself identical
across environments; it does mean **every environment's front door must place the built frontend
and the backend under the same origin**, routing `/api/*` to the backend and everything else to the
static frontend. The mechanism differs per environment, but the rule is the same everywhere:

- **Dev**: `ng serve`'s dev server, using `proxy.conf.json` to forward `/api` to
  `http://localhost:8080`.
- **Demo**: nginx on the Ubuntu box, serving the built Angular files directly and reverse-proxying
  `/api/` to the locally-running backend (`localhost:8080`).
- **Test/Prod**: a single CloudFront distribution with two origins — S3 (default behavior, the
  built frontend) and the ALB in front of the ECS service (`/api/*` behavior, no caching). See
  below.

If a future consumer needs the API from a genuinely different origin (a mobile app, a partner
integration), that's new scope — add CORS then, deliberately, rather than building it in now for a
need that doesn't exist yet.

## Dev (laptop)

Already documented in this project's backend repo, at
[`README.md`](../appointment-scheduler-backend/README.md#local-development) (a sibling repo to this
`appointment-scheduler-specs` one — see that repo's own "Local Development" section): local
Postgres, `./gradlew bootRun` for the backend, `npm start` for the frontend, LocalStack for S3.
Nothing in this doc changes that — it's the same property table above, just with every value
pointing at `localhost`.

## Demo (Ubuntu box, local network)

Single machine, everything running locally on it, reachable only over the local network — closest
in spirit to Dev, but running unattended as services rather than from a terminal.

**Prerequisites**: Java 25, Docker (for LocalStack — same image/setup as Dev), PostgreSQL, nginx.

1. **Database**: install PostgreSQL on the box and create the `appointment_scheduler` database/user,
   same as Dev's local Postgres setup. Flyway applies all migrations automatically on the backend's
   first startup.
2. **S3 (LocalStack)**: run the exact same `docker run`/bucket-creation commands as
   [the backend README's LocalStack section](../appointment-scheduler-backend/README.md#profile-photo-uploads-s3-via-localstack),
   on the Ubuntu box itself. Same known-good `3.8.1` tag — avoid `latest` for the same
   licensing-token reason documented there.
3. **Backend**: build a runnable jar (`./gradlew bootJar`) and run it as a systemd service, with an
   `EnvironmentFile` supplying this environment's values from the property table above (as plain
   `KEY=value` lines — same as the Dev section's PowerShell `$env:` variables, just in a file
   instead). Keep that file out of git (`chmod 600`, owned by the service user) since it holds
   `SPRING_DATASOURCE_PASSWORD` and `APPOINTMENT_SCHEDULER_SECURITY_TOKEN_SECRET`.
4. **Frontend**: `npm run build`, run inside the `appointment-scheduler-web-ui` repo, produces
   static files at `dist/appointment-scheduler-web-ui/browser/` (relative to that repo's own root).
   Point nginx's document root at that directory, with:
   - a `try_files $uri $uri/ /index.html;` fallback so Angular's client-side router handles deep
     links correctly on a direct request or refresh
   - a `location /api/ { proxy_pass http://localhost:8080; }` block forwarding API calls to the
     backend service

## Test and Prod (AWS)

Both environments use the identical architecture — an Aurora PostgreSQL cluster, a dedicated S3
bucket, an ECS/Fargate service behind an ALB, and a CloudFront distribution serving the frontend
from S3 — just pointed at that environment's own resources and its own values from the property
table above. Provisioning those resources (the Aurora cluster, buckets, ECS cluster/service, IAM
roles, CloudFront distribution, ACM certificates) is out of scope here; this section covers how the
already-built application is configured against them.

### Backend — ECS/Fargate

- Build the backend as a Docker image (a `Dockerfile` isn't in the `appointment-scheduler-backend`
  repo yet — a standard multi-stage build: `gradle bootJar` in a build stage, then `COPY` the jar
  into an `eclipse-temurin:25-jre` runtime stage, is enough for a plain Spring Boot jar with no
  application-specific quirks to account for).
- One ECS task definition per environment (Test/Prod), each specifying:
  - **`environment`**: the non-secret values from the property table (datasource URL, S3
    region/bucket, mail host/port) — plain key/value pairs.
  - **`secrets`**: the values marked "Secret? Yes" in the table (`SPRING_DATASOURCE_PASSWORD`,
    `APPOINTMENT_SCHEDULER_SECURITY_TOKEN_SECRET`, the Google Maps key), each a `valueFrom`
    reference to that environment's own AWS Secrets Manager secret ARN — never a literal value in
    the task definition. ECS injects these as environment variables at container start, same as any
    other env var from the application's point of view.
  - **No `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`, and no `S3_ENDPOINT_OVERRIDE`** — leave both
    unset. `S3Config.java`'s AWS SDK client then falls back to the default credential provider
    chain, which on ECS resolves to the task's own IAM role automatically. Grant that role's policy
    `s3:PutObject`/`s3:GetObject`/`s3:DeleteObject` on that environment's bucket only.
- One ECS service per environment, running that task definition behind an Application Load Balancer
  (health check against any existing unauthenticated GET route, or add a lightweight one if none
  exists yet).

### Frontend — S3 + CloudFront

You asked which is better for the frontend, S3+CloudFront or a Docker container: **S3 + CloudFront**
is the right fit here, not a container. This is a plain client-side Angular SPA (no server-side
rendering) — `ng build` already produces static files with nothing left to execute server-side, so
running a container just to serve unchanging static files adds an ECS service, an ALB listener, and
scaling/health-check overhead to manage, with no capability a static host doesn't already give you.
S3 + CloudFront instead gives you a CDN with edge caching and free TLS via ACM, scales to zero
operational effort, and is materially cheaper for content that's the same for every visitor.
Reach for a container for the frontend only if this ever becomes server-rendered — it isn't today.

- Build: `npm run build` (production configuration), producing
  `dist/appointment-scheduler-web-ui/browser/` (relative to the `appointment-scheduler-web-ui`
  repo's own root).
- Sync that directory's contents to that environment's frontend bucket (`aws s3 sync ... --delete`).
  This bucket is unrelated to, and must not be confused with, the *profile-photo* bucket in the
  property table above — two different S3 buckets, two different purposes.
- One CloudFront distribution per environment, with:
  - **Default behavior** (`/*`): origin = the frontend S3 bucket (via Origin Access Control, bucket
    not public), with a custom error response mapping both 403 and 404 to `/index.html` with an
    HTTP 200 — this is what makes Angular's client-side routing work for a direct link or a page
    refresh on any route, not just `/`.
  - **`/api/*` behavior**: origin = the ALB in front of the ECS service, all HTTP methods allowed,
    caching disabled (or minimal, per-endpoint) — this is what satisfies the same-origin routing
    rule above with zero Angular code changes, since `/api/...` calls already resolve relative to
    whatever domain the page was loaded from.
- Point that environment's domain (e.g. `test.example.com` / `app.example.com`) at the CloudFront
  distribution, with an ACM certificate for TLS.

## New-environment checklist

Adding a fifth environment later (a second Demo box, a staging tier, etc.) means, in order:

1. Provision (or identify) its database, S3 bucket, and — for an AWS environment — its ECS
   service/task definition and IAM role.
2. Fill in every row of the property table above for that environment; store secrets in that
   environment's own secrets mechanism (Secrets Manager for AWS, a gitignored env file otherwise) —
   never a literal value committed to this repo.
3. Confirm the same-origin routing rule holds — whatever's in front of this environment routes
   `/api/*` to the backend and everything else to the built frontend, on one origin.
4. Run the `quickstart.md` scenarios (or at minimum: log in, view a page that reads from the
   database, upload a profile photo) against the new environment once it's live.
