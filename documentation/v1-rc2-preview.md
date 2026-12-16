# v1-rc2 preview

`v1-rc2` is the next release candidate of CAMARA Validation and Release Automation. It adds maintenance releases and changes some steps of a release. Selected API repositories use it as pilots before all repositories get it.

It was tested end to end on a test repository. The pilots are its first use for real releases.

## Who should switch

Release Management opens a pull request with the switch in selected repositories. The codeowners of the repository decide whether to merge it.

- **You received a switch PR:** review and merge it, or close it if your team prefers to stay on `v1-rc`.
- **You did not receive one:** you don't need to do anything. Please don't prepare the switch yourself.
- **Your repository was created with the `v1-rc2` workflows:** new API repositories start on `v1-rc2`. You don't need to switch, and this page applies to your releases.
- **You need a maintenance release and have no switch PR:** [open an issue](#help-and-problems). Maintenance releases need `v1-rc2`.

## What is different from v1-rc

| Topic | `v1-rc` | `v1-rc2` |
|---|---|---|
| Publishing an alpha or rc release | Merging the Release PR creates a draft release, `/publish-release` publishes it | Merging the Release PR publishes the release. There is no draft and no `/publish-release` |
| Publishing a public or maintenance release | Draft release, then `/publish-release` | Unchanged |
| Maintenance releases | No maintenance branches, no check against the release being patched | Supported, see [Maintenance releases](#maintenance-releases) |
| README on a release tag | Names the latest public release of the repository, which becomes outdated | Describes that release only: tag, type, API versions |
| README on `main` | Copied from the release tag | Built from the published releases after each publication: the latest public release, and a preview if a later release cycle has a pre-release |
| CHANGELOG section of an API released again with the same version | Empty lists of changes to fill in | Says that the API is unchanged in this release |
| `/sync-issue` on the Release Issue | The reply stays at "Processing" | Replies with the result. If a step after the publication failed, for example the post-release sync PR, it runs these steps again |
| Summary of a Release Automation run | Only in a few cases, for example for the validation before a snapshot | Every run shows what started it, the release and its state, and what it did or why it stopped |

For alpha and rc releases, the approvals on the Release PR are now the last check before publication. Complete the CHANGELOG before you merge.

In CAMARA Validation, two checks for maintenance releases are new, [P-041](https://github.com/camaraproject/tooling/blob/v1-rc2/documentation/validation/faq.md#p-041-release-cycle) and [P-042](https://github.com/camaraproject/tooling/blob/v1-rc2/documentation/validation/faq.md#p-042-maintenance-api-versions). The checks of API definitions and test files are the same.

The release process itself is described in the [Release Process Guide](https://github.com/camaraproject/ReleaseManagement/blob/main/documentation/release-process/lifecycle.md). Where the guide differs from the table above, the table applies to `v1-rc2`.

## Maintenance releases

A maintenance release patches a release cycle `rX` that already has a public release. It contains the same APIs as the release it patches, normally with patch versions only.

- **From `main`:** possible while no release of a later cycle is published, no `maintenance/rX` branch exists, and `main` holds no changes meant for the next cycle.
- **From `maintenance/rX`:** in all other cases. First plan a later cycle in `release-plan.yaml` on `main` (`target_release_type: none` is enough). Then a codeowner creates the branch from `main`: **Actions** → **CAMARA Release Automation** → **Run workflow**, action `create-maintenance-branch`, cycle `rX`. The run summary names the next step, or says why the branch was not created.

A maintenance branch has its own `release-plan.yaml` and its own Release Issue, so `main` can continue with the next cycle.

The slides of the [Release Process Update](https://github.com/camaraproject/ReleaseManagement/blob/main/documentation/SupportingDocuments/2026-10-27_CAMARA_Release_Process_Refactor_Update.pdf) show both cases with examples. They are older than the publication of alpha and rc releases on merge and the new README information; for these, this page applies.

## How to switch

The switch PR replaces both caller workflows with the `v1-rc2` templates, without changes:

| File in your repository | Template |
|---|---|
| `.github/workflows/release-automation.yml` | [release-automation-caller.yml](https://github.com/camaraproject/tooling/blob/v1-rc2/release_automation/workflows/release-automation-caller.yml) |
| `.github/workflows/camara-validation.yml` | [validation-caller.yml](https://github.com/camaraproject/tooling/blob/v1-rc2/validation/workflows/validation-caller.yml) |

1. Check that the PR changes both files and nothing else. A change of `release-plan.yaml` needs its own PR ([P-022](validation/faq.md#p-022-release-plan-exclusivity)).
2. Merge it. You can do this at any time, also during a release.

### If a snapshot is active

The snapshot branch keeps the `v1-rc` workflows it was created with. For this one release:

- The validation of the Release PR and its merge still run on `v1-rc`. The merge creates a draft release, also for alpha and rc, even if the Release Issue says that it publishes the release.
- Publish the draft with `/publish-release --confirm rX.Y`. All commands on the Release Issue already run on `v1-rc2`.

To use `v1-rc2` for the whole release instead, post `/discard-snapshot <reason>` and then `/create-snapshot` after the switch.

## How to go back

Going back is possible, but not tested. Please [open an issue](#help-and-problems) first.

1. Return an active release to PLANNED with `/discard-snapshot <reason>` or `/delete-draft <reason>`. Otherwise its snapshot branch stays on `v1-rc2`.
2. Revert the switch PR, so that both files are back on `v1-rc`.

A release from a `maintenance/rX` branch cannot be continued on `v1-rc`.

## Known limits

- A maintenance branch can only be created for a release that was published by Release Automation.
- Validation does not check whether a maintenance release changes the Commonalities or Identity and Consent Management release, or whether a later cycle already uses the same API version. The rules are under discussion in [ReleaseManagement#768](https://github.com/camaraproject/ReleaseManagement/issues/768).
- The details links of P-041 and P-042 in validation results open the FAQ on `main`, which does not contain these entries yet. Use the links on this page.
- If the publication on merge fails, the bot says so on the Release Issue. The description of the issue still offers to merge the Release PR. Follow the bot comment and [ask for help](#help-and-problems).

## What comes next

1. The pilots complete a few releases on `v1-rc2`.
2. The other repositories get the new version after the pilots. How they switch will be announced.

There is no date for these steps yet.

## Help and problems

[Open an issue in the tooling repository](https://github.com/camaraproject/tooling/issues/new/choose) with `v1-rc2` in the title, and link the Release Issue or the workflow run. This is also the place for questions.

If a release is blocked, also mention `@camaraproject/release-management_maintainers` on the Release Issue.
