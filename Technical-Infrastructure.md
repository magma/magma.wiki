This page documents external services and frameworks that are used in the technical and organizational infrastructure of Magma. 

Calendar: http://calendar.magmacore.org/

Mailing list: https://lists.magmacore.org/g/main

Slack: A Magma Slack to engage with the community is hosted at https://slack.magmacore.org/. The Slack is also used for CI notifications, e.g., [#ci](https://magmacore.slack.com/archives/C01QKHUEP8V) where various workflows report failures of runs.

SCM: Magma uses GitHub at https://github.com/magma/magma to host the Magma source code. This includes, among others, pull request workflows, CI, docker artifacts (for CI), and issue tracking. The workflows use GitHub's built-in caching solution to reduce workflow run times.

Artifacts: Release and CI artifacts are hosted at https://linuxfoundation.jfrog.io. The artifactory is maintained by the Linux Foundation. Write access is restricted to credentials which are deposited as GitHub secrets. This is, only workflows that run on the GitHub Magma account have write access. 

Linux Foundation service desk: https://jira.linuxfoundation.org/plugins/servlet/desk.

Secrets: Magma uses a [1Password account](https://magmacorefoundation.1password.com) for sharing credentials in a team.

CI dashboard: https://magma-ci.web.app ; data transfer happens via a Firebase (https://firebase.google.com/) account. The code and documentation for the dashboard can be found at https://github.com/magma/ci-dashboard.

Publishing to the dashboard: [@magma/approvers-infra](https://github.com/orgs/magma/teams/approvers-infra)

AWS: As of 01/2023 all running services were shut down. Further usage of this AWS account is under discussion.

Linux Foundation service desk: https://jira.linuxfoundation.org/plugins/servlet/desk.

Vagrant Cloud: https://app.vagrantup.com/magmacore. Hosted images are pre-built for CI workflows and local development. See https://github.com/magma/magma/wiki/Creating,-Testing,-and-Publishing-Magma-VM-Base-Images for documentation on how these images are created and updated.

Confluence: https://wiki.magmacore.org. 

SAST: [Codecov.io](https://app.codecov.io/gh/magma/magma). This is also integrated in the Magma CI checks where code coverage metrics of subsequent revisions are compared. The checks fail if thresholds, configured in codecov.yml (root of Magma repository) are exceeded.

Sentry: [Magma documentation](https://magma.github.io/magma/docs/next/lte/configure_sentry#sentry--magma-agw) for technical details
