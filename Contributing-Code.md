This page will describe the steps and setup needed to be able to contribute code changes to any of the project repositories

# Overview of Code Base
## Repository Structure
## Programming Languages

# Development Environment

Essentially there are two different Integrated Development Environments (IDEs) used within the project, [IntelliJ](https://www.jetbrains.com/de-de/idea/) and [Visual Studio Code (VSCode)](https://code.visualstudio.com/).

IntelliJ works well with the virtual machine setup as described [here](Contributing-Code-with-IntelliJ).
VSCode works well with the devcontainer setup as described [here](Contributing-Code-with-VSCode). You can use devcontainer locally as well as in the cloud with [Github codespaces](https://github.com/features/codespaces).

# Coding Guidelines

As coding guidelines are quite extensive, you can find them in the separate page about [Contributing Conventions](Contributing-Code-Conventions).

# Developing Workflow

Magma follows the standard "fork and pull-request" development workflow. For more information on this workflow, consider the following resources.

- [Github Documentation](https://docs.github.com/en/get-started/quickstart/contributing-to-projects)
- [How To: Fork a GitHub Repository & Submit a Pull Request](https://jarv.is/notes/how-to-pull-request-fork-github/)
- [GitHub Standard Fork & Pull Request Workflow (text only version)](https://gist.github.com/Chaser324/ce0505fbed06b947d962)

Once your pull-request has been [approved and passed all CI checks](#code-review-process), use the [`ready2merge`](https://github.com/magma/magma/labels/ready2merge) label to indicate the maintainers can merge it.

## Commit and pull-request guidelines

### Required

#### Signed-off commits

You must sign-off all commits on the originating branch for a pull-request. There is a CI check that will fail if any commit in your branch has an unsigned commit or an invalid signature.
Git has a [build in flag for sign-off](https://git-scm.com/docs/git-commit#Documentation/git-commit.txt--s).

#### Pull-request and commit message title and following [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/#summary) format

- Supported scopes and types can be found in the [CI check definition](https://github.com/magma/magma/blob/master/.github/workflows/semantic-pr.yml). The list is based on [the original one from conventional commits project](https://github.com/commitizen/conventional-commit-types/blob/v3.0.0/index.json).
- In short, the format is `type(scope): Title`, e.g. `fix(agw): Fix pyroute2 dependency`.

#### Labeled backward-breaking pull requests

Backward-breaking pull-requests must use the [`breaking change` label](https://github.com/magma/magma/issues?q=label%3A%22breaking+change%22+). All breaking changes and their mitigation steps will be aggregated in the subsequent release notes. A breaking change fits one or more of the following criteria.

1. The change will require manual intervention on the next upgrade (e.g. a data migration script).
2. The change will break the southbound interfaces between AGW and Orchestrator in a way that will require both components to upgrade in a coordinated way.

### Desired

#### Convincing test plan

For non-trivial pull-requests, codeowners will require you to include a test plan detailing any manual verification steps you took.

#### [Imperative mood](https://chris.beams.io/posts/git-commit/) for pull-request title and description

A simple way to check this is to mentally prepend the phrase "This commit will ..." to the title and each bullet point of your description.


# Code Review Process
# Testing Code Changes Locally
# Testing Code Changes Upstream

## Continuous Integration (CI) / Continuous Deployment (CD)

When a pull request (PR) is submitted to the Magma repository, a suite of Continuous Integration tests and analysis are executed. Checks marked as _required_ must pass for a PR to merge.

Most of the checks are implemented as [Github Actions](https://github.com/magma/magma/actions), which need to run successfully. Anything not in Github to date, is planned to be migrated in the future.
