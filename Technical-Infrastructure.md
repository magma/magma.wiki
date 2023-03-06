This page documents external services and frameworks that are used in the technical and organizational infrastructure of Magma. 

# Slack
A Magma Slack to engage with the community is hosted at https://slack.magmacore.org/. The Slack is also used for CI notifications, e.g., [#ci](https://magmacore.slack.com/archives/C01QKHUEP8V) where various workflows report failures of runs.

## Support

If you have issues with using the Magma Slack, feel free to ask for support in public channels. If you have a general problem connecting to the Magma Slack, you can open an issue at https://github.com/magma/magma/issues.

# GitHub

Magma uses GitHub at https://github.com/magma/magma to host the Magma source code. This includes, among others, pull request workflows, CI, docker artifacts (for CI), and issue tracking. The workflows use GitHub's built-in caching solution to reduce workflow run times.

## Support

Admin access to the account is managed by the TSC (can be contacted via Slack at [#governance-tsc](https://magmacore.slack.com/archives/C01Q1T14YJ2)).

# Artifactory

Release and CI artifacts are hosted at https://linuxfoundation.jfrog.io. The artifactory is maintained by the Linux Foundation. Write access is restricted to credentials which are deposited as GitHub secrets. This is, only workflows that run on the GitHub Magma account have write access. 

## Support

The workflows that push artifacts are owned by [@magma/approvers-infra](https://github.com/orgs/magma/teams/approvers-infra). Linux Foundation maintainers can be contacted in the Magma Slack, but this should usually be accompanied by opening a ticket in the Linux Foundation service desk: https://jira.linuxfoundation.org/plugins/servlet/desk.

# 1Password

Magma uses a [1Password account](https://magmacorefoundation.1password.com) for sharing credentials in a team.

## Support

You can discuss access to the account with Kendall Waters Perez, Projects Coordinator at the Linux Foundation (mail: kperez@linuxfoundation.org, Slack: @ Kendall Waters Perez).

# CI Dashboard and Firebase

Results of selected workflows that run after a pull request is merged to master are summarized on an external CI dashboard at https://magma-ci.web.app/. The board displays results of GitHub CI workflows, but also results of external CI systems can be published. The data transfer happens via a Firebase (https://firebase.google.com/) account.

The code and documentation for the dashboard can be found at https://github.com/magma/ci-dashboard.

## Support

For Magma workflows that publish to the dashboard, find the owner group of respective workflows in the workflow definitions. But in general [@magma/approvers-infra](https://github.com/orgs/magma/teams/approvers-infra) is a good group to find support.

# AWS

There is a Linux Foundation AWS account that was used for test deployments and various CI functionality. As of 01/2023 all running services were shut down. Further usage of this AWS account is under discussion.

## Support

For general question contact TSC or Linux Foundation members in Slack. For technical issues use the Linux Foundation service desk: https://jira.linuxfoundation.org/plugins/servlet/desk.

# Vagrant Cloud

Magma has a Vagrant Cloud account that can be found at https://app.vagrantup.com/magmacore. Hosted images are pre-built for CI workflows and local development. See https://github.com/magma/magma/wiki/Creating,-Testing,-and-Publishing-Magma-VM-Base-Images for documentation on how these images are created and updated.

## Support

Generally [@magma/approvers-infra](https://github.com/orgs/magma/teams/approvers-infra) can be contacted for issues. Getting access is currently managed by existing members. For technical issues use the Linux Foundation service desk: https://jira.linuxfoundation.org/plugins/servlet/desk.

# Confluence

A Confluence hosted by the Linux Foundation can be accessed at https://wiki.magmacore.org. The Confluence is currently mostly used to document meetings and related documents. But it can also used for other purposes. The Confluence has read accesses without login, but a self sign-up is possible in order to contribute.

## Support

Login via self sign-up. Contact Linux Foundation members in Slack for additional questions.

# Dependabot

Magma uses Dependabot (https://docs.github.com/en/code-security/dependabot) for automated pull requests with suggested dependency upgrades.

## Support

Dependabot is currently running in its default configuration. For general integration into the Magma repository you can contact people with admin access to the Magma GitHub account (TSC via Slack).

# Codecov.io

Results of code coverage analyses are published to [Codecov.io](https://app.codecov.io/gh/magma/magma). This is also integrated in the Magma CI checks where code coverage metrics of subsequent revisions are compared. The checks fail if thresholds, configured in codecov.yml (root of Magma repository) are exceeded.

## Support

In general people in [@magma/approvers-infra](https://github.com/orgs/magma/teams/approvers-infra) can be contacted for questions. It is possible to do a self sign-up and link your GitHub account, but in general this should not be necessary. The Codevov.io account is linked by to the Magma GitHub account (GitHub admin access needed).

# Sentry

[Sentry](https://sentry.io) is integrated into various parts of Magma, but needs to be enabled and configured in order to send data to a Sentry account. The intended use case is to enable Sentry for HWIL environments (currently this is not used). See the official [Magma documentation](https://magma.github.io/magma/docs/next/lte/configure_sentry#sentry--magma-agw) for technical details

## Support

Linux Foundation maintainers can be contacted in the Magma Slack, but this should usually be accompanied by opening a ticket in the Linux Foundation service desk: https://jira.linuxfoundation.org/plugins/servlet/desk.