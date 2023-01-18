This page describes the steps and setup needed to be able to contribute code changes to any of the project repositories.

# Development Environment

Essentially there are two different Integrated Development Environments (IDEs) used within the project, [IntelliJ](https://www.jetbrains.com/de-de/idea/) and [Visual Studio Code (VSCode)](https://code.visualstudio.com/).

- [**IntelliJ** works well with the virtual machine setup](Contributing-Code-with-IntelliJ).
- [**VSCode** works well with the devcontainer setup](Contributing-Code-with-VSCode). You can use devcontainer locally as well as in the cloud with [GitHub Codespaces](https://github.com/features/codespaces).

# Where to start?

You can use the [`good first issue` tag on our GitHub repository to search for good starter tasks](https://github.com/magma/magma/labels/good%20first%20issue). As you are working on your starter task, refer to the subsections of this page for guidance on how to author a pull request (PR) and [Code Contributing Conventions](Contributing-Code-Conventions) for code conventions in Magma. Once your PR is approved and merged, you're now an official contributor to the Magma project!

Also join our community Slack channel via the link from the [Community](https://www.magmacore.org/community/) page and say hello in the `#general` channel. We can point you toward a good starter task or guide you choosing appropriate tasks given your skill set and the Magma roadmap.

Next to the GitHub Wiki also consider the [documentation in DocuSaurus](https://docs.magmacore.org/docs/next/basics/introduction.html) as a valuable information source.

# Coding Guidelines

As coding guidelines are quite extensive, you can find them in the separate page about [Code Contributing Conventions](Contributing-Code-Conventions).

# Developing Workflow

Magma follows the standard "fork and pull-request" development workflow. For more information on this workflow, consider the following resources:

- [GitHub Documentation](https://docs.github.com/en/get-started/quickstart/contributing-to-projects)
- [How To: Fork a GitHub Repository & Submit a Pull Request](https://jarv.is/notes/how-to-pull-request-fork-github/)
- [GitHub Standard Fork & Pull Request Workflow (text only version)](https://gist.github.com/Chaser324/ce0505fbed06b947d962)

Once your PR has been [approved and passed all CI checks](#code-review-process), use the [`ready2merge`](https://github.com/magma/magma/labels/ready2merge) label to indicate the maintainers can merge it.

## Commit and pull-request guidelines

### Required

#### Signed-off commits

You must sign-off all commits on the originating branch for a PR, which certifies that you wrote it or otherwise have the right to pass it on as an open-source contribution.
The rules are pretty simple: if you can certify the below (from [developercertificate.org](https://developercertificate.org/)):

> Developer's Certificate of Origin 1.1
>
> By making a contribution to this project, I certify that:
>
> (a) The contribution was created in whole or in part by me and I
>     have the right to submit it under the open source license
>     indicated in the file; or
>
> (b) The contribution is based upon previous work that, to the best
>     of my knowledge, is covered under an appropriate open source
>     license and I have the right under that license to submit that
>     work with modifications, whether created in whole or in part
>     by me, under the same open source license (unless I am
>     permitted to submit under a different license), as indicated
>     in the file; or
>
> (c) The contribution was provided directly to me by some other
>     person who certified (a), (b) or (c) and I have not modified
>     it.
>
> (d) I understand and agree that this project and the contribution
>     are public and that a record of the contribution (including all
>     personal information I submit with it, including my sign-off) is
>     maintained indefinitely and may be redistributed consistent with
>     this project or the open source license(s) involved.

Then you just add a line to every git commit message:

> Signed-off-by: Joe Smith <joe.smith@email.com>

You need to use your real name to contribute (sorry, no pseudonyms or anonymous contributions).
If you set your user.name and user.email git configs, you can sign your commit automatically with [git commit -s](https://git-scm.com/docs/git-commit#Documentation/git-commit.txt--s).

#### Pull-request and commit message title are following [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/#summary) format

- Supported scopes and types can be found in the [CI check definition](https://github.com/magma/magma/blob/master/.github/workflows/semantic-pr.yml). The list is based on [the original one from the Conventional Commits project](https://github.com/commitizen/conventional-commit-types/blob/v3.0.0/index.json).
- In short, the format is `type(scope): Title`, e.g. `fix(agw): Fix pyroute2 dependency`.

#### Labeled backward-breaking pull requests

Backward-breaking PRs must use the [`breaking change` label](https://github.com/magma/magma/issues?q=label%3A%22breaking+change%22+). All breaking changes and their mitigation steps will be aggregated in the subsequent release notes. A breaking change fits one or more of the following criteria:

1. The change will require manual intervention on the next upgrade (e.g. a data migration script).
2. The change will break the southbound interfaces between AGW and Orchestrator in a way that will require both components to upgrade in a coordinated way.

### Further Guidelines

#### Convincing test plan

For non-trivial PRs, codeowners will require you to include a test plan detailing any manual verification steps you took.

#### [Imperative mood](https://chris.beams.io/posts/git-commit/) for pull-request title and description

A simple way to check this is to mentally prepend the phrase "This commit _will_ ..." to the title and each bullet point of your description.

## Testing code locally

The Magma repository provides different integration tests, [S1AP Integration Test](https://docs.magmacore.org/docs/lte/s1ap_tests) and [S1AP Federated Integration Test](https://docs.magmacore.org/docs/feg/s1ap_federated_test).

During their execution, the integration tests change the configuration in the Magma VM. If the tests are not completed successfully, the changes are not removed and the VM may show a different behaviour. In this case, the VM must be reset to restore the original state. 

In order to avoid this situation, you should always run the `sudo tests` first. Subsequently, the integration tests can be executed. If you swap the execution order, the sudo tests would fail. 

**Workaround**: A VirtualBox snapshot of the Magma VM can be created after provisioning the VM but before running the integration tests.

# Code Review Process

If you create a pull request against the Magma master branch, a codeowner will automatically be assigned to the PR for review. Make sure you know and understand the ["Re-Request Review" functionality of Github](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/requesting-a-pull-request-review) and to *not* ping people on Slack. (A personal message on Slack should only be the last resort, if there is no response on a pull request after a weeks time.) In addition, most pull requests will be tested by an extensive set of CI checks (see below). Once all required CI checks passed and you have at least one approval from the respective codeowners, you can set the `ready2merge` label and a maintainer will get your changes landed.

## Continuous Integration (CI) / Continuous Deployment (CD)

When a PR is submitted to the Magma repository, a suite of CI tests and analysis is executed. Checks marked as _required_ must pass for a PR to be merged.

Most of the checks are implemented as [GitHub Actions](https://github.com/magma/magma/actions), which need to run successfully. Anything not in GitHub to date is planned to be migrated in the future. Before adding or updating an action, familiarize yourself with [Secure Use of Github Actions](https://github.com/magma/magma/wiki/Secure-Use-of-Github-Actions).

See [[this page|Magma CI]] for a technical overview of magma CI workflows.

### Blocking checks

> ToDo: If and when documentation on components is migrated, the links here need to be updated.
> 
> Note: No user mentions in GitHub wiki so far: https://github.com/isaacs/github/issues/205.

Merge blocking CI checks are listed below.

| Check Name             | Purpose                                       | Owner                         | Remediation Steps |
| ---------------------- | --------------------------------------------- | ----------------------------- | ----------------- |
| DCO Check              | Check PR is signed off                        | any maintainer                | [PR guidelines](#commit-and-pull-request-guidelines)
| Semantic PR            | PR format checker                             | any maintainer                | [PR guidelines](#commit-and-pull-request-guidelines)
| mergefreeze            | Stop merges during a code freeze              | @themarwhal                   | N/A
| orc8r-build            | Validate Orc8r builds                         | @magma/approvers-cloud        | [Orc8r build](https://docs.magmacore.org/docs/next/basics/quick_start_guide#terminal-tab-2-build-orchestrator)
| cloud-test             | Run Orc8r unit tests                          | @magma/approvers-cloud        | [Orc8r tests](https://docs.magmacore.org/docs/next/orc8r/dev_testing)
| cloud_lint             | Check Orc8r changes satisfy golint            | @magma/approvers-cloud        | [Orc8r tests](https://docs.magmacore.org/docs/next/orc8r/dev_testing)
| insync-checkin         | Ensure generated files are committed          | @magma/approvers-cloud        | [Orc8r tests](https://docs.magmacore.org/docs/next/orc8r/dev_testing)
| feg-build              | Validate FeG builds                           | @magma/approvers-gw          | [FeG build](https://docs.magmacore.org/docs/next/feg/deploy_build)
| feg-precommit          | Run FeG unit tests                            | @magma/approvers-gw          | [FeG tests](https://docs.magmacore.org/docs/next/feg/dev_testing)
| nms-build              | Validate NMS builds                           | @magma/approvers-cloud          | [NMS build](https://docs.magmacore.org/docs/next/basics/quick_start_guide#using-the-nms-ui)
| eslint                 | Ensure NMS changes satisfy eslint             | @magma/approvers-cloud          | [NMS tests](https://docs.magmacore.org/docs/next/nms/dev_testing)
| nms-flow-test          | Validate NMS changes satisfy flow             | @magma/approvers-cloud          | [NMS tests](https://docs.magmacore.org/docs/next/nms/dev_testing)
| nms-yarn-test          | Run NMS unit tests                            | @magma/approvers-cloud          | [NMS tests](https://docs.magmacore.org/docs/next/nms/dev_testing)
| nms-e2e-test           | Run NMS end to end tests                      | @magma/approvers-cloud          | [NMS tests](https://docs.magmacore.org/docs/next/nms/dev_testing)
| lte-test               | Run AGW Python unit tests                     | @magma/approvers-gw          | [AGW tests](https://docs.magmacore.org/docs/next/lte/dev_unit_testing)
| mme_test               | Run MME and sctpd unit tests                  | @magma/approvers-gw      | [AGW tests](https://docs.magmacore.org/docs/next/lte/dev_unit_testing)
| session_manager_test   | Run SessionD unit tests                       | @magma/approvers-gw | [AGW tests](https://docs.magmacore.org/docs/next/lte/dev_unit_testing)
| orc8r-gateway-test     | Run Golang unit tests for orc8r/gateway       | @magma/approvers-gw          | [AGW tests](https://docs.magmacore.org/docs/next/lte/dev_unit_testing)
| cwag-precommit         | Run CWAG unit tests                           | @magma/approvers-gw          | [CWAG tests](https://docs.magmacore.org/docs/next/cwf/dev_testing)
| Magma-OAI-Jenkins      | OAI's MME integration test run on OAI Jenkins | @rdefosse                     | N/A
| cwf-operator-build     | Validate CWF deployer builds                  | @magma/approvers-gw          | TODO
| cwf-operator-precommit | Run CWF deployer unit tests                   | @magma/approvers-gw          | TODO
| Python Format Check    | Ensure Python changes are formatted           | @themarwhal                   | [AGW formatting](https://docs.magmacore.org/docs/next/lte/dev_unit_testing#format-agw)
| lint-clang-format      | Ensure C++/C changes are formatted            | @magma/approvers-gw          | [AGW formatting](https://docs.magmacore.org/docs/next/lte/dev_unit_testing#format-agw)
| markdown-lint          | Ensure documentation changes are formatted    | @magma/approvers-infra         | [Docs precommit](https://docs.magmacore.org/docs/next/docs/docs_overview#precommit)
| C/C++ unit tests with Bazel | Run all C/C++ tests covered with Bazel   | @magma/approvers-gw          | [AGW tests](https://docs.magmacore.org/docs/next/lte/dev_unit_testing)

### Non-blocking checks

The CI checks listed below do not block merging on failure.

| Check Name                                    | Purpose                                                          | Point of Contact     | Remediation Steps |
| --------------------------------------------- | ---------------------------------------------------------------- | -------------------- | ----------------- |
| Shellcheck by Reviewdog                       | Annotate PRs with shell script static analysis                   | @electronjoe         | N/A
| GCC Warnings & Errors / gen_build_container   | Passive check generates container for GCC builds                 | @electronjoe         | N/A
| GCC Warnings & Errors / build_oai             | Annotate PRs with any GCC warnings or errors for MME             | @electronjoe         | N/A
| GCC Warnings & Errors / build_session_manager | Annotate PRs with any GCC warnings or errors for session_manager | @electronjoe         | N/A
| Jenkins CWAG Libvirt                          | Run CWF integration tests                                        | @themarwhal @mattymo | TODO
| C / C++ code coverage                         | Upload AGW C/C++ code coverage                                   | @electronjoe         | N/A
| Jsonlint gateway.mconfig files                | Syntax check for mconfig jsons                                   | @alexzurbonsen       | validate json syntax
| DP Configuration controller unit tests        | Run configuration-controller Unit tests                          | @magma/approvers-cloud | N/A
| DP Active mode controller unit tests          | Run active-mode controller unit tests                            | @magma/approvers-cloud | N/A
| DP Radio controller unit tests                | Run radio controller unit tests                                  | @magma/approvers-cloud | N/A
| Domain proxy db migration test                | Validate alembic database migrations                             |  @magma/approvers-cloud | Check alembic migrations
| DP DB Service unit tests                      | DB service unit tests                                            | @magma/approvers-cloud | N/A
| Domain proxy integration tests                | Run domain-proxy integration tests                               | @magma/approvers-cloud | N/A
| DP  Helm chart smoke tests                    | Run domain-proxy hel m chart smoke tests                         | @magma/approvers-cloud | N/A

### How to add a new CI check to Magma

To add a non-blocking check,

1. [the table of non-blocking checks](#Non-blocking-checks) must be updated to include the new check with at least the Purpose and PoC filled out.

To add a blocking check,

1. [the table of blocking checks](#Blocking-checks) must be updated to include the new check with all columns filled out.
2. File a proposal to outline the motivation and any relevant timelines and assign to a relevant codeowner or TSC ([An example proposal](https://github.com/magma/magma/issues/7774))
3. Once the proposal is accepted, announce the plan in [#dev](https://magmacore.slack.com/archives/C018J8UMGMR) and coordinate with one of the [repo admins](https://github.com/orgs/magma/teams/repo-magma-admin/members) to make the switch.

### Naming conventions

The convention for naming new workflows is as follows:

__{component} {verbs} {additions}__

with

- {component} in AGW, CWAG, Docs, DP, FeG, Magma, NMS, Orc8r, PR
- {verbs} in Analyse, Backport, Build, Check, Deploy, Format, Generate, Lint, Promote, Publish, Test
- {addition} being a short descriptive addition 

Rules and notes:
- All words in the name should be capitalized.
- {component}:
  - Exactly one component should be chosen for every workflow.
  - "Magma" is intended for workflows relating to multiple Magma components.
  - "PR" is intended for workflows that interact with pull requests.
- {verbs}:
  - In the case that multiple verbs are applicable, the last separator should be an ampersand with one space each side, while any other separator should be a comma followed by one space, e.g. `Build & Test`, `Lint, Build & Test`

# Action on blocked CI

While the `master` branch is protected by (required) CI checks, merging PRs still bears the possibility of breaking the CI workflow, e.g. by not rebasing, failing post-merge workflows or changes in workflows with `pull_request_target` triggers. Reverting a merged PR accompanied by a discussion on Magma's slack may prove a viable option to unblock the CI workflow if the amount of time for a proper fix is significant.
