# Feature Specification: Environment Setup Guide

**Feature Branch**: `027-environment-setup-guide`

**Created**: 2026-08-29

**Status**: Draft

**Input**: User description: "Create a readme file in appointment-scheduler-specs folder, to set up the project, what tools are needed to run, in each environment. The steps for each environment and the commands."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Setting up a local development environment (Priority: P1)

A developer joining the project (or an existing developer on a new machine) wants to get the
backend, frontend, database, and file-storage stand-in all running on their own laptop. They open
the setup README, follow the Dev section's tool list and ordered commands, and end up with a
working local instance with no prior knowledge of the project beyond what the README says.

**Why this priority**: This is the environment every contributor needs before touching anything
else — without it, no other environment matters yet. It's also the fastest to verify, since the
person following it is right there to notice if a step is wrong.

**Independent Test**: Hand the README to someone with a clean machine (or ask an existing developer
to follow it literally, ignoring what they already know) and confirm they reach a running
backend + frontend + database + local S3 stand-in using only the README's own steps.

**Acceptance Scenarios**:

1. **Given** a developer with none of the project's tools installed, **When** they follow the Dev
   section's tool list, **Then** they know exactly what to install before running any command.
2. **Given** those tools installed, **When** they follow the Dev section's steps in order, **Then**
   they reach a working local backend, frontend, database, and S3 stand-in.
3. **Given** a command in the Dev section, **When** they run it as written, **Then** it succeeds
   without needing to guess a missing flag, path, or value.

---

### User Story 2 - Setting up the Demo environment (Priority: P2)

Someone preparing the Ubuntu machine that will run the Demo environment on the local network wants
to know what to install on that box and what commands turn it into a working, unattended instance
of the application — database, S3 stand-in, backend, and frontend all running as services rather
than from a developer's terminal.

**Why this priority**: Demo is a single, self-contained machine — the next-simplest environment
after Dev, and the next one to actually need this README rather than tribal knowledge.

**Independent Test**: Hand the README's Demo section to someone with a fresh Ubuntu machine on the
local network and confirm they end up with the application reachable from another machine on that
network, using only the README's steps.

**Acceptance Scenarios**:

1. **Given** a fresh Ubuntu machine, **When** the person follows the Demo section's tool list,
   **Then** they know exactly what to install (including anything Dev's list doesn't already cover,
   like a systemd service definition or a web server for the frontend).
2. **Given** those tools installed, **When** they follow the Demo section's steps in order,
   **Then** the application is reachable from another machine on the same local network, running
   unattended (survives a terminal closing, restarts with the machine).

---

### User Story 3 - Setting up Test and Prod on AWS (Priority: P3)

Someone responsible for the Test or Prod environment wants a single reference for which AWS-side
tools/accounts they need (CLI access, an AWS account with the right permissions, etc.) and which
commands/configuration values apply once the underlying AWS resources already exist, so they're not
piecing this together from several different conversations or documents.

**Why this priority**: Test and Prod both depend on AWS resources that are provisioned separately
(not part of this README) and are the least frequently *set up from scratch* — most days, these
environments already exist and only need a new deploy, not a new setup. Useful, but not the
blocking case the way Dev and Demo are.

**Independent Test**: Hand the README's Test/Prod section to someone who already has the AWS
resources (Aurora, S3, ECS, CloudFront) provisioned and confirm they can configure and deploy the
application against them using only the README's steps, with no other document needed for the
application-configuration part.

**Acceptance Scenarios**:

1. **Given** the AWS resources for Test (or Prod) already exist, **When** the person follows that
   section's steps, **Then** they know every application-level value that must be set for that
   environment and where it comes from (plain config vs. a secret).
2. **Given** a fresh deploy of a new backend/frontend build, **When** the person follows the
   section's commands, **Then** the new build reaches that environment following the same steps
   each time — nothing environment-specific is a one-off, undocumented action.

---

### Edge Cases

- What happens if a tool listed as a prerequisite is already installed at a different version than
  expected? The README calls out the specific version this project is built against (matching what
  each module's own build files already require) so a mismatch is easy to notice before it causes a
  confusing failure later.
- What happens if someone only wants Dev, and never touches Demo/Test/Prod? Each environment's
  section stands alone — no need to read the others to finish Dev.
- What happens when a new environment is added later (a second Demo box, a staging tier)? The
  README's own structure (tools → steps → commands, per environment) is meant to be extended with
  one more section in the same shape, not restructured.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: A single README file MUST exist in the `appointment-scheduler-specs` folder covering
  project setup for every environment this project runs in today: Dev (a developer's laptop), Demo
  (the local-network Ubuntu machine), Test (AWS), and Prod (AWS).
- **FR-002**: For each environment, the README MUST list every tool/prerequisite that must be
  installed or available before the setup steps can be run (e.g., a specific Java version, Node.js,
  Docker, PostgreSQL, an AWS CLI with appropriate access) — not just the tools' names, but why each
  one is needed if that isn't obvious.
- **FR-003**: For each environment, the README MUST give the setup steps in the order they must be
  performed, as runnable commands (not prose descriptions of what a command "roughly" does).
- **FR-004**: Each environment's section MUST be independently followable — completing Dev's steps
  MUST NOT be a prerequisite for following Demo's, Test's, or Prod's section, and vice versa.
- **FR-005**: The README MUST NOT duplicate content that already lives in another document the
  reader would otherwise have to keep in sync by hand; where a step is already documented in depth
  elsewhere in this repository, the README links to it instead of repeating it, and only repeats the
  short list of tools/commands needed to actually perform that step.
- **FR-006**: The README MUST state what's out of scope for Test/Prod (provisioning the AWS
  resources themselves — the Aurora cluster, S3 buckets, ECS cluster, CloudFront distribution,
  IAM roles) so a reader doesn't mistake "how to configure/deploy against these resources" for
  "how to create them."

### Key Entities

*Not applicable — this feature produces a documentation file, not application data.*

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A developer with a clean machine and no prior context reaches a fully working Dev
  environment (backend, frontend, database, S3 stand-in) using only the README, with zero commands
  that fail as written.
- **SC-002**: A person setting up a fresh Demo machine reaches an application reachable from another
  device on the local network using only the README's Demo section.
- **SC-003**: A person configuring Test or Prod against already-provisioned AWS resources can list
  every application-level configuration value that environment needs, and where each one comes
  from, using only the README's Test/Prod section.
- **SC-004**: Adding a fifth environment later requires adding one new section in the README's
  existing shape (tools, then ordered commands) rather than restructuring the document.

## Assumptions

- **File location**: "In the `appointment-scheduler-specs` folder" is read as the top level of that
  folder (`appointment-scheduler-specs/README.md`) — a single project-wide setup entry point, not
  nested inside this feature's own `027-environment-setup-guide/` subfolder, since the whole point
  is for it to be easy to find alongside the other feature specs, not filed under one of them.
- **Relationship to existing docs**: This repository already has two related documents produced in
  the same conversation as this request: `appointment-scheduler-backend/README.md`'s
  "Local Development" section (detailed LocalStack/Postgres steps for Dev) and
  `deployment-environments.md` (the full per-environment configuration-property reference and
  architecture rationale for Demo/Test/Prod). This new README is the single short "what do I install,
  what do I run, in order" entry point for all four environments, linking into those two documents
  for the deeper reference material (the exact property table, the architecture rationale for
  CloudFront/ECS) rather than repeating it — this satisfies FR-005 and keeps one source of truth per
  kind of detail.
- **Tool versions**: Version numbers called out (Java, Node.js, PostgreSQL, Docker) match what each
  module's own build configuration already requires today, not a new decision made by this feature.
- **AWS CLI access**: For Test/Prod, "what tools are needed" includes the AWS CLI configured with
  credentials/permissions for that environment's resources — the README documents that this access
  is required and what it's used for, not how to obtain AWS account access itself (an
  organizational/IAM decision outside this feature's scope).
- **No new infrastructure**: Consistent with the deployment-environments.md decision already made
  in this project, this README documents commands assuming the AWS resources (Aurora, S3, ECS,
  CloudFront) already exist — it does not include Terraform/CloudFormation or AWS Console
  provisioning steps.
