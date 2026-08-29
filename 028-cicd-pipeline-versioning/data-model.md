# Phase 1 Data Model: CI/CD Pipeline & Automatic Versioning

**Not applicable.**

This feature introduces a `Jenkinsfile`, a one-line `build.gradle` change, and a setup guide — no
persistent entity, database table, or in-memory domain model. The "Application Version" named in
spec.md's Key Entities is deliberately never persisted (research.md #1): it exists only for the
duration of one pipeline run, carried by that run's build artifacts, not stored as data anywhere.

`contracts/` is likewise not produced: this feature consumes an existing external contract (GitHub's
own webhook payload format) rather than defining a new one of its own.
