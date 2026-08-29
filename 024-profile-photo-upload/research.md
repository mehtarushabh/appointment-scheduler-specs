# Phase 0 Research: Profile Photo Upload

This is the first feature in this project to introduce an external, non-PostgreSQL data store —
there is no prior feature's research.md to build directly on for S3 itself, though the read side
reuses 022-role-details-endpoints' already-established lean, cached `/me/profile` fetch (research.md
#5 below) rather than inventing a new one.

## 1. AWS SDK and credentials

**Decision**: AWS SDK for Java v2 (`software.amazon.awssdk:s3`), with the `S3Client` bean built
from the SDK's default credential provider chain — no access key/secret anywhere in configuration
or code.

**Rationale**: SDK v2 is AWS's current, actively-developed Java SDK (v1 is in maintenance-only
mode). The default credential provider chain resolves, in order, environment variables → a local
`~/.aws/credentials` profile → (in AWS) the compute environment's own IAM role — meaning the exact
same `S3Client` bean configuration works unchanged in every environment: a developer's machine, a
Testcontainers LocalStack run, and production. In production this project already deploys the
backend as a Docker image on AWS ECS (Technology Stack Requirements) — attaching an IAM role to
that ECS task, scoped to only this one bucket's `s3:PutObject`/`s3:GetObject`/`s3:DeleteObject`
actions, is the standard, credential-free way to grant access there.

**Alternatives considered**: Static access key/secret in configuration — rejected outright; this
is the exact anti-pattern the default credential chain exists to avoid, and there's no reason to
introduce a long-lived secret when an IAM role covers production and a local profile covers dev.

**Zero-code-change environment switch**: development explicitly does not use a real AWS account at
all — LocalStack only (research.md #6) — while the same code must run unmodified once tested
against real AWS. `S3Config.java`'s bean takes its region and an *optional* endpoint-override
purely from configuration (`appointment-scheduler.integrations.s3.*`, following the same
externalized pattern this project's Google Maps API key already uses): when
`endpoint-override` is set (local/test, pointed at LocalStack) the client talks to that URL
instead of real AWS; when it's unset (production), the SDK falls back to its own default,
real-AWS endpoints for the configured region. One more LocalStack-specific detail the client must
get right for this to actually be seamless: S3 bucket addressing. Real AWS defaults to
virtual-hosted-style URLs (`https://{bucket}.s3.{region}.amazonaws.com/...`); LocalStack only
supports path-style (`http://localhost:4566/{bucket}/...`). `S3Config.java` sets
`.forcePathStyle(true)` on the client builder *only when an endpoint-override is present* — so the
same bean, same code, same jar, correctly addresses LocalStack locally and real AWS in production,
switched purely by which environment variables are set, never by a code change or a build-time
flag. `research.md`'s "Testing" section (#6) and `quickstart.md` both codify "development never
touches real AWS" as the standing local setup — no AWS account, no real bucket, no real
credentials are ever needed to build, run, or test this feature locally.

## 2. Upload path: backend-proxied vs. presigned URL

**Decision**: The browser sends the file as a normal `multipart/form-data` POST to the backend;
the backend validates it (size, genuine image content — research.md #3) and only then streams it
to S3 via `PutObject`. The backend never buffers the whole file into a single in-memory byte array
— it reads the multipart part as a stream and hands that stream directly to the S3 `PutObject`
call's request body.

**Rationale**: FR-002 requires rejecting a file that "isn't a genuine photo... regardless of its
file name or extension" — verifying that requires reading the actual bytes, which is only
straightforward to do *before* the object is written anywhere if the backend is the one receiving
the upload. A presigned-URL flow (browser uploads directly to S3, bypassing the backend) would
mean either trusting the browser's self-reported content type (not a real security boundary) or
validating *after* the object already exists in S3 and deleting it if invalid — a messier,
after-the-fact version of the same check. A backend-proxied upload is also simply less to build:
one request, one response, no second "confirm the upload happened" round trip.

**Alternatives considered**: Presigned PUT URL (browser uploads directly to S3) — the standard
AWS-recommended approach for very large or very high-volume uploads, and worth revisiting if this
feature's 40MB-through-the-backend ever becomes a measured bottleneck; rejected for this version
both because genuine-content validation is much simpler with the backend in the loop, and because
this application's traffic profile (Constitution Principle VI: a low-threat, low-scale clinic
scheduling system) gives no reason to add that complexity pre-emptively.

## 3. Accepted image formats

**Decision**: Only genuine JPEG and PNG are accepted, verified by attempting to decode the
uploaded bytes with Java's built-in `javax.imageio.ImageIO` — if `ImageIO.read(...)` returns
`null` or throws, the upload is rejected regardless of what the client claimed the file was.

**Rationale**: `ImageIO` ships with the JDK and has built-in readers for JPEG and PNG — no new
dependency needed for either. It has **no built-in WebP reader** — WebP support would require an
additional third-party decoder library for marginal benefit (WebP is comparatively rare for
personal photo uploads, versus its more common use as a web-optimization format for images the
application itself serves). Given Constitution Principle VI's anti-complexity stance, JPEG/PNG
alone is the proportionate choice for this version. This narrows spec.md's original
JPEG/PNG/WebP-accepting Assumption — updated there in place, per Constitution Principle I, rather
than silently diverging between the two documents.

**Alternatives considered**: Trusting the client-supplied `Content-Type` header or file extension
alone — rejected outright; this provides no real guarantee and is exactly what FR-002 explicitly
requires *not* relying on. A third-party WebP decoder — rejected per the rationale above; can be
added later if a real need for it emerges.

## 4. Where the photo reference lives

**Decision**: One new nullable column, `users.profile_photo_key`, holding only the S3 object key
(e.g. a random UUID plus file extension) — never a full URL. `User.java` gains a
`profilePhotoKey` field with a getter/setter, not a constructor parameter, matching the same
post-construction-settable shape every other optional `User` field already uses (`biologicalSex`,
022-role-details-endpoints research.md #1).

**Rationale**: Storing only the key, not a full URL, means the bucket name, region, or CDN
hostname in front of it can change later without a data migration — the full URL is constructed at
read time (research.md #5) from the key plus current configuration. The key itself is a random
UUID, not derived from the user's own id — so it isn't enumerable/guessable from a user's known
account id, even though the object itself is publicly readable (research.md #5).

## 5. Serving reads: plain public S3 URL, no authenticated proxy

**Decision**: The photo's S3 object is publicly readable at its random, unguessable key.
`GET /me/profile`'s `MyProfileResponse` gains `profilePhotoUrl` — the backend constructs the plain
`https://{bucket}.s3.{region}.amazonaws.com/{key}` (or, locally, the LocalStack/dev endpoint
equivalent) and returns it directly. The frontend just binds it straight into an `<img [src]>` —
no signed URL to refresh, no `Authorization` header to attach (which a plain `<img>` tag can't send
anyway), no blob-URL fetch-and-convert dance. Public read is granted by a **bucket policy** on
this bucket (`s3:GetObject` for every object, i.e. `arn:aws:s3:::{bucket}/*`), set up once as part
of the bucket's own infrastructure — **not** a per-object ACL set by the application at upload
time: S3 buckets created after April 2023 have ACLs disabled by default (the "Bucket owner
enforced" setting), so `PutObject` calls that try to set a public-read ACL fail against a
default-configured modern bucket. A bucket policy has no such default-disabled trap and is the
current AWS-recommended way to grant this kind of blanket public read.

**Rationale**: FR-009 confines this version's photo display to the uploading user's own title
bar — nobody else ever sees it through this feature, so there is no cross-user exposure this
public-but-unguessable-key approach would newly create. This is a common, proportionate pattern
for exactly this kind of low-sensitivity, self-facing asset (Constitution Principle VI: security
complexity should match this application's assessed low-threat profile). Reusing the *existing*,
already-cached `GET /me/profile` fetch (022-role-details-endpoints research.md #7) rather than a
new endpoint means the title bar's photo needs zero new network calls beyond what `AppShellComponent`
already makes for every role today.

**Alternatives considered**: A presigned, time-limited GET URL — rejected as unnecessary
complexity (expiry handling, refresh-on-expiry) for content that isn't sensitive and isn't shown
to anyone but its own owner. An authenticated backend proxy endpoint
(`GET /me/profile-photo` streaming the S3 object through the backend) — rejected: works, but adds
a second endpoint, a second round trip, and load on the backend for something a plain public URL
already serves correctly and more cheaply; worth reconsidering only if/when this photo needs to be
shown to *other* users (FR-009's explicitly out-of-scope future extension), at which point
authorization actually matters.

## 6. Local and automated testing: Testcontainers LocalStack, scoped to this one test class

**Decision**: `ProfilePhotoControllerIT` (extends `AbstractIntegrationTest`, inheriting the shared
Postgres container) additionally starts its own LocalStack container, following the exact same
"start once statically, don't stop between tests" pattern `AbstractIntegrationTest.POSTGRES`
already uses — not folded into `AbstractIntegrationTest` itself.

**Rationale**: Every other existing IT test class would pay LocalStack's container-startup cost on
every run for a dependency they don't use if it were added to the shared base — that's the wrong
place for it with exactly one consumer today (Constitution Principle VI: don't extract/share a
resource before more than one place genuinely needs it). Using the real LocalStack S3 API (via
Testcontainers, the same mechanism already governing this project's Postgres testing per
Constitution Principle V) instead of a mocked `S3Client` means the actual `PutObject`/`GetObject`
calls, bucket/key behavior, and error responses are exercised faithfully, not assumed.

**Local interactive dev (`bootRun`)**: documented in quickstart.md — run a LocalStack container
(or point at a real, disposable dev S3 bucket) and set the endpoint-override/bucket name via the
same environment-variable-override mechanism this project's `application.yml` already uses for the
Google Maps API key.

## 7. Multipart size limits

**Decision**: Raise Spring Boot's `spring.servlet.multipart.max-file-size` and
`max-request-size` to `45MB` (a small margin above the 40MB business limit for multipart framing
overhead) in `application.yml`. `ProfilePhotoService` additionally checks the actual upload size
against the exact 40MB business rule and returns this project's normal structured error response
if it's exceeded, rather than relying solely on Spring's own generic
`MaxUploadSizeExceededException` — keeping the user-facing message consistent with every other
validation error in this application.

**Rationale**: Spring's default multipart limit (1MB) exists to protect the server from
unbounded uploads by default — it must be deliberately raised for this feature's stated 40MB
requirement (FR-003), and the raised ceiling should sit slightly above 40MB so the framework
itself never rejects a request the business rule would otherwise accept.

## 8. Replacing a photo deletes the old S3 object

**Decision**: When `ProfilePhotoService` successfully stores a new photo for a user who already
had one, it deletes the previous S3 object (by its previously-recorded key) after the new upload
and database update both succeed.

**Rationale**: FR-006 states the prior photo "is not kept anywhere" once replaced — an orphaned S3
object matching the old key would violate that. Deleting only after the new upload is confirmed
avoids ever leaving a user with no photo object at all if the new upload were to fail partway.
