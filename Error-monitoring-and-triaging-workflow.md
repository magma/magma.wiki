# Error monitoring with Sentry

[Sentry](https://sentry.io/organizations/lf-9c/projects/) is the error monitoring platform used within the project. It gathers and groups errors (called *events* in Sentry) it receives. Grouped events are called *issue* on Sentry. Each event comes with context information, e.g. tags and *breadcrumbs* (trail of events preceding the error).

You need to have permissions to access the [Magma Sentry](https://sentry.io/organizations/lf-9c/projects/).

We distinguish two types of errors, **platform errors** and **application errors**.
Magma's Sentry is dedicated to detection and monitoring of platform errors.

### Platform Errors

_Platform errors_ are the type of errors that have to be handled by developers. They can be bugs or unexpected behavior.

### Application Errors

_Application errors_ are the kind of errors that have to be resolved by Magma users, that is a failure of a working program for example due to faulty configurations. These types of errors are not unexpected and have to be fixed by the user. 



## Sentry workflow for new errors

1. Trigger: New issue on Sentry (unknown issue, regression issue or unignored issue)
1. Sentry automatic message to respective [Magma Slack](https://magmacore.slack.com) channel (`devops-sentry`, `devops-sentry-python`).
1. Create a Github issue for new Sentry issue.
1. [Assign a fitting owner to the new Github issue](#assigning-issues-to-developers). The owner of the issue will also be owner of the Sentry issue.
1. [Handling the Github issue](#handling-issues) with one of two outcomes:
   1. A bug was fixed in ${sentry-release}.
   1. An application error was excluded from reporting.
1. Closing the Sentry issue:
   1. Resolve in ${sentry-release}.
   1. Ignore with certain condition.
1. Closing Github issue naming the action taken. (Can be a linked PR, of course.)

## Event volume

:warning: Event volume can vary for existing issues and affect the Sentry subscription, as it is event volume based. Thus event volume should be regularly monitored.

Event volume can be assessed in the [Issue section](https://sentry.io/organizations/lf-9c/issues/) or the [Stats section](https://sentry.io/organizations/lf-9c/stats/) of Sentry.

## Sentry Documentation

Sentry has a good documentation. You are encouraged to use it. Amongst other it tells you about
- [Issues](https://docs.sentry.io/product/issues/)
  - [Issue states and triage](https://docs.sentry.io/product/issues/states-triage/)
  - [Issue ownership and assignees](https://docs.sentry.io/product/issues/issue-owners/)
  - [Issue management and Github integration](https://docs.sentry.io/product/integrations/source-code-mgmt/github/#issue-management)
    - [Resolving issues via Github integration](https://docs.sentry.io/product/integrations/source-code-mgmt/github/#resolve-via-commit-or-pull-request)
- [Search](https://docs.sentry.io/product/sentry-basics/search/) and [Discover Queries](https://docs.sentry.io/product/discover-queries/)

## Best practices 

- If you resolve an issue manually, give a commit or version for which it is resolved. Do _not_ resolve unconditionally.
- If you decide to ignore a Sentry issue, you should use a sensible ignore condition.
- If you decide to ignore a Sentry issue, leave a justification in the "Activity" tab.

## Assigning issues to developers

An owner should be assigned to each Github issue created in Sentry. If it is unclear whom to assign the issue, chose the respective code owners of the affected part of the code.

## Handling issues

Any via Sentry created Github issue needs to be handled. How an issue is handled depends on its category of error.

### Platform Error

If an issue is a __platform error__, it has to be fixed. If a fix is merged the assignee of the Github issue also resolves the issue on Sentry manually giving a commit or automatically via [Github integration](https://docs.sentry.io/product/integrations/source-code-mgmt/github/#resolve-via-commit-or-pull-request).

### Application Error

If an issue is an __application error__ that does not require action by developers, apply one of the following strategies.
When an application error is handled by one of the below options, it should be ignored on Sentry.

#### Opt-out

You can use the _opt-out functionality_ to disconnect the issue from Sentry by tagging the error log message:

```python
from magma.common.sentry import EXCLUDE_FROM_ERROR_MONITORING

logging.error("An application error happened...", extra=EXCLUDE_FROM_ERROR_MONITORING)
```

#### Log level reduction

You can _reduce the log level_ of the error to `warning` or `info`. This should only be done if it is clear that the issue does not need to be communicated to users as an error.

#### Client side filters

In some cases it can also make sense to make use of the existing _filter options_ that block error messages from showing up on Sentry. Error messages can be [_filtered on client side_](https://github.com/magma/magma/blob/master/docs/readmes/lte/configure_sentry.md#client-side-filters-for-error-messages), which prevents them from being sent to Sentry. This option is helpful for third party code for example.

:warning: This option should only be applied with care, if none of the above can be utilized.

#### Server side filters

Issues can be [_filtered on Sentry side_](https://docs.sentry.io/product/data-management-settings/filtering/) as well. This option can be helpful if an issue is causing a lot of noise and should be blocked quickly without going through the review process on Github, but should not be the permanent solution.

With one exception: In case the issue comes from an old release, that does not contain opt-out and client-filter functionality, the server side filters can be used to exclude the issue from Sentry. 

This solution will require elevated rights in Sentry.

:warning: This option should only be applied with care, if the [event volume](#event-volume) spikes and the Sentry quota is likely to be exceeded without immediate action.

## Sentry integration with

### Slack

Assigning, resolving and ignoring Sentry issues can be done in the Slack channel directly if you link your Slack account to your Sentry account (type `/sentry link` in Slack).

## Debugging C/C++ with Sentry
