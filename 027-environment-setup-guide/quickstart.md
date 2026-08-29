# Quickstart: Validating the Environment Setup Guide

No automated test applies to a README (Technical Context/Constitution Check above) — validation is
manually following each environment's section, exactly as written, and confirming every command
succeeds. One scenario per environment, plus one adversarial case, per the Testing Standards'
guidance to include a "try to break it" check alongside the happy paths.

## Prerequisites

- A copy of this repository, at the commit where `appointment-scheduler-specs/README.md` and
  `appointment-scheduler-backend/Dockerfile` were added.
- For Scenario 1 (Dev): a machine with none of the project's tools pre-installed, or the discipline
  to follow the steps as if that were true.
- For Scenario 2 (Demo): a fresh (or freshly reset) Ubuntu machine reachable on a local network.
- For Scenario 3 (Test/Prod): access to an already-provisioned Test or Prod AWS environment
  (Aurora, S3 bucket, ECS cluster/service, CloudFront distribution) and AWS CLI credentials scoped
  to it.

## Scenario 1: Dev setup from a clean machine (spec.md User Story 1)

1. Open `appointment-scheduler-specs/README.md`'s Dev section.
2. Install exactly the tools it lists, in the order given — nothing more.
3. Run its commands in order.
4. **Expected**: a running backend, a running frontend, a local PostgreSQL database with all
   migrations applied, and a local S3 stand-in (LocalStack) — reachable the same way the existing
   `appointment-scheduler-backend/README.md` Local Development section describes, since the
   Dev section links into it rather than duplicating it.
5. **Expected**: no command in this section required a value, flag, or path not already given by
   the README itself.

## Scenario 2: Demo setup from a fresh Ubuntu machine (spec.md User Story 2)

1. On a fresh Ubuntu machine, open the README's Demo section.
2. Install exactly the tools it lists (matching `deployment-environments.md`'s Demo
   architecture: PostgreSQL, Docker for LocalStack, nginx).
3. Run its commands in order (database setup, LocalStack, `bootJar` + systemd service, `npm run
   build` + nginx config).
4. **Expected**: the application is reachable over HTTP from a second machine on the same local
   network, survives the terminal session ending, and comes back up if the machine restarts
   (systemd-managed).

## Scenario 3: Configuring Test/Prod against already-provisioned AWS resources (spec.md User Story 3)

1. With a Test (or Prod) environment's AWS resources already provisioned, open the README's
   Test/Prod section.
2. Follow it to build the backend's Docker image (using the new `Dockerfile`, research.md #2), push
   it, and deploy.
3. Follow it to build the frontend and sync it to that environment's S3 bucket + CloudFront
   invalidation.
4. **Expected**: every application-level configuration value needed is named, along with whether
   it's a plain value or a secret (matching `deployment-environments.md`'s property table,
   linked rather than repeated) — nothing is discovered only by trial and error.
5. **Expected**: a second run of the same steps (e.g., deploying a new build) uses the identical
   commands — nothing about the first deploy was a manual, undocumented one-off.

## Scenario 4 (adversarial): confirm which AWS environment a command is about to touch

1. Before running any Test/Prod deploy command from the README, follow its own instruction for
   confirming the active AWS CLI profile/account matches the intended environment (e.g.,
   `aws sts get-caller-identity`, or an explicit `--profile`/region flag shown in the command
   itself).
2. **Expected**: the README's Test/Prod commands are explicit about environment identity (profile,
   region, resource-name placeholders per research.md #4) rather than ambient/implicit — so running
   a Test command can't silently touch Prod resources because whichever AWS CLI profile happened to
   be active locally.
