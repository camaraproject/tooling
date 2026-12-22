# Branching and Versioning Model

**Last Updated**: 2026-12-22

`tooling/main` is the only long-lived branch. All development happens on fork branches that merge into `main` via pull request.

## 1. v1-rc — RA + VF release candidate (current)

`v1-rc` is a floating lightweight tag on `main` covering the unified validation framework and release automation. API repositories pin `@v1-rc` from their caller workflows. The tag advances after each change is validated against the gates below.

With the merge of `release-automation-refactor`, `v1-rc` stays on the previous version and no longer follows `main`. Until its support ends, it gets only fixes for faults that block a pull request or a release, and for security or platform problems. Each fix is made on `main` first and then cherry-picked to a branch cut from the `v1-rc` commit. The tag moves after Tooling CI and a validation regression run on ReleaseTest pinned to that branch; a release-automation change also needs the manual end-to-end test. The tag is deleted once no caller workflow uses it. `v1-rc2` follows `main`, and the tag-move gates below apply to it.

### Tag-move gates

| Change scope | Required signal before tag move |
|---|---|
| `.github/workflows/`, `release_automation/`, `shared-actions/`, `tooling_lib/` | Full manual end-to-end test on [`camaraproject/ReleaseTest`](https://github.com/camaraproject/ReleaseTest) (`/create-snapshot` → release-review merge → draft build → `/publish-release` → cleanup) |
| `validation/rules/`, `validation/engines/python_checks/`, `validation/context/` (rule-metadata only), `linting/` (Spectral rulesets and functions) | Validation Regression canary green |
| Documentation only | Tag does not move |

### Regression workflows

Two canaries verify the framework on every push to `main` that touches their declared paths:

| Workflow | Scope |
|---|---|
| [`validation-regression.yml`](../../.github/workflows/validation-regression.yml) | Diffs validation findings against committed expected fixtures on each `regression/*` branch of [`camaraproject/ReleaseTest`](https://github.com/camaraproject/ReleaseTest) |
| [`release-automation-regression.yml`](../../.github/workflows/release-automation-regression.yml) | sync-issue (dispatch and slash), a `sync-issue` dispatch on a `maintenance/rX` branch when the test repository has one (`main`'s Release Issue must stay untouched), a rejected command, a `/create-snapshot` + `/discard-snapshot` round-trip with issue-close auto-reopen, and a closing issue close that recreates the Release Issue on ReleaseTest, matched against expected bot replies |

Both use a short-lived `camara-validation` GitHub App installation token for cross-repo access to ReleaseTest.

### Mandatory E2E for release-automation changes

The Release Automation Regression canary is publish-free — it does not exercise publish, draft build, or release artifact creation. Any change touching `release-automation-reusable.yml`, `release_automation/`, or related publish-side code requires a full manual E2E on ReleaseTest before `v1-rc` advances.

## 2. v1 — GA (planned)

`v1` is tagged with semver `v1.0.0` after the merge of `release-automation-refactor`. Repositories on `@v1-rc` switch directly to `@v1` with one pull request that replaces both caller workflows. Repositories on `@v1-rc2` switch in the same way. The legacy `v0` tag remains available for repositories not yet onboarded to v1.

## 3. Feature development

Standard CAMARA contribution flow:

1. Fork `camaraproject/tooling`.
2. Create a branch on the fork.
3. Open a pull request against `main`.
4. Codeowner review per [`CODEOWNERS`](../../CODEOWNERS).
5. Merge after review and required checks pass.

Long-lived feature branches in the upstream repository are not the default. They may be appropriate for cross-cutting initiatives whose scope justifies the additional coordination overhead (sync PRs, configuration parallelism, regression-canary pinning), and are decided case-by-case.

Current long-lived branch: `release-automation-refactor` — restructures `release-automation-reusable.yml` into Python-backed phase jobs and adds maintenance releases on `maintenance/rX` branches of API repositories; its RA canary runs on pushes to the branch against [`camaraproject/ReleaseTest2`](https://github.com/camaraproject/ReleaseTest2), which keeps a `maintenance/r1` branch next to `main`, and pilot repositories use it through the tag `v1-rc2`. The tag-move gates above apply to `v1-rc2` with ReleaseTest2 in place of ReleaseTest; a change to the maintenance-branch paths (base-branch routing, `create-maintenance-branch`, publication and sync from a maintenance branch) needs its end-to-end run on the branch as well as on `main`.

## 4. Hotfixes

When a critical fix cannot wait for a regular feature cycle:

1. Branch `fix/<description>` from `main`.
2. Implement and validate the fix.
3. Place a hotfix tag on the validated commit so consumers can pin to an immutable reference.
4. Merge the branch back into `main` as soon as possible — the fix must not stay isolated on the hotfix branch.

## Appendix: development history

Two long-lived feature branches preceded the current single-branch model, and a third is in progress:

- **`release-automation`** — release-automation development. Merged into `main` 2026-03-27 ([#135](https://github.com/camaraproject/tooling/pull/135)); the `ra-v1-rc` tag was retired with the merge.
- **`validation-framework`** — validation framework and release-automation integration. Merged into `main` 2026-05-05 ([#260](https://github.com/camaraproject/tooling/pull/260)). The unified `v1-rc` tag spanned the merge unchanged.
- **`release-automation-refactor`** *(pending until the exit merge)* — `release-automation-reusable.yml` restructured into four Python-backed phase jobs (`plan`, `snapshot`, `act`, `finalize`). Consumed through the floating tag `v1-rc2` and validated by the branch's own RA canary on [`camaraproject/ReleaseTest2`](https://github.com/camaraproject/ReleaseTest2). Merge date and pull request are recorded here when it merges into `main`. The branch is then deleted; `v1-rc` stays on the previous version, and `v1-rc2` follows `main`, so callers pinned to `@v1-rc2` keep working until `v1` takes over.

The first two branches are retired.
