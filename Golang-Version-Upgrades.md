Major version upgrades of Go have been a significant challenge in the past:
* [Upgrade to 1.13](https://github.com/magma/magma/pull/2331)
* [Upgrade to 1.18](https://github.com/magma/magma/pull/12151)

This page will give an overview of the necessary steps for such an upgrade.

## 1. Upload the Go release to Artifactory

Get the target release from https://go.dev/dl/ and upload it to:
* https://artifactory.magmacore.org/ui/repos/tree/General/generic

Talk to [CI code owner](https://github.com/orgs/magma/teams/approvers-ci/members) if you don't have permission to upload files.

## 2. Replace Go version in Docker, Ansible and CI config

TBD