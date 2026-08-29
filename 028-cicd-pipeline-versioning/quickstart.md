# Quickstart: Validating the CI/CD Pipeline & Automatic Versioning

Two of this feature's pieces can genuinely be exercised in this session (no Jenkins or AWS needed);
two cannot, and are validated by careful review instead — stated plainly per scenario, matching this
project's own precedent of not overclaiming what was actually verified.

## Scenario 1 (executable): `build.gradle` accepts an externally-supplied version

1. `cd` into the `appointment-scheduler-backend` repo (a sibling of `appointment-scheduler-specs`,
   not a subfolder of it — research.md #5)
2. `./gradlew.bat build -PappVersion=0.0.1-test123 -x test` (skip tests here — this is checking the
   version property, not re-running the suite)
3. **Expected**: the build succeeds and the resulting jar under `build/libs/` is named
   `appointment-scheduler-backend-0.0.1-test123.jar` — the injected property, not the placeholder
   `0.0.1-SNAPSHOT`.
4. Repeat step 2 with no `-PappVersion` flag at all.
5. **Expected**: the build still succeeds, and the jar falls back to
   `appointment-scheduler-backend-0.0.1-SNAPSHOT.jar` — confirming a normal, non-CI local build is
   completely unaffected (spec.md FR-001's "no manual editing" also implies "and nothing breaks for
   someone who never touches this at all").

## Scenario 2 (executable): `npm version` stamps the frontend without a committed change

1. `cd` into the `appointment-scheduler-web-ui` repo (also a sibling, not a subfolder)
2. `npm version 0.0.1-test123 --no-git-tag-version --allow-same-version`
3. **Expected**: `package.json`'s `"version"` field is now `0.0.1-test123` in the working tree, and
   `git status` shows it as a modified-but-uncommitted file — confirming this is workspace-local,
   not something that gets pushed back to `main` by the pipeline.
4. `git checkout -- package.json` to discard the test change afterward.

## Scenario 3 (review, not executed): `Jenkinsfile` correctness

No Jenkins instance is available in this session to actually run the pipeline. Validate instead by
reading the `Jenkinsfile` and confirming: it explicitly checks out `appointment-scheduler-backend`
and `appointment-scheduler-web-ui` as separate steps (research.md #5 — it lives in
`appointment-scheduler-specs` itself, so neither app repo is present in its workspace by default);
the version is computed from `env.BUILD_NUMBER` (never read from or written to a committed file);
the same computed version string is passed to both the backend (`-PappVersion=`) and frontend
(`npm version`) stages; a Docker image is built and tagged with that version but never pushed
anywhere (no deploy step, per spec.md Assumptions); the pipeline only performs these steps when on
`main`.

## Scenario 4 (review, not executed): the EC2 setup guide's completeness

No EC2 instance was provisioned in this session (a real cloud resource with cost and an ongoing
footprint is not something to stand up as a side effect of writing documentation). Validate the
guide (`appointment-scheduler-specs/cicd-pipeline-setup.md`) by reading it end-to-end and confirming
every step is concrete and ordered (FR-006): the exact Jenkins plugins to install, the exact
port/security-group change, **both** webhook URLs' shape (one per app repo — research.md #5), the
GitHub credential type needed for all three repos — nothing left as "configure this appropriately"
without saying what "appropriately" means.

## Scenario 5 (adversarial): a reset build-number would violate "strictly increasing"

1. Consider what happens if the Jenkins job is ever deleted and recreated (its build-number counter
   would restart from 1) or its build history is purged.
2. **Expected**: the guide explicitly calls this out as the one way this scheme's "no duplicate,
   never-lower" guarantee (FR-003) could be broken, and states the mitigation — don't delete/recreate
   the job casually; if it's ever unavoidable, use Jenkins' own "Next Build Number" plugin/setting to
   seed the counter above the highest version previously released, rather than silently restarting
   from 1.
