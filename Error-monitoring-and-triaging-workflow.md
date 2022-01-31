[Sentry](https://sentry.io/welcome/) is the error monitoring platform used within the project. It gathers and groups errors (called *events* in Sentry) it receives. Grouped events are called *issue* on Sentry. Each event comes with context information, e.g. tags and *breadcrumbs* (trail of events preceding the error).

Here, we describe how Sentry is used by Magma developers. We distinguish two types of errors

- platform errors ~ bugs and
- application errors ~ user errors (configuration, broken communication etc.).

_Platform errors_ are the type of errors that have to be handled by developers. They can be bugs or unexpected behavior.
_Application errors_ are the kind of errors that have to be resolved by Magma users, that is a failure of a working program for example due to faulty configurations. These types of errors are not unexpected and have to be fixed by the user. 

Magma's Sentry is dedicated to detection and monitoring of platform errors.
You need to have permissions to access the [Magma Sentry](https://sentry.io/organizations/lf-9c/projects/).

## Sentry workflow for new errors

1. Trigger: New issue on Sentry (unknown issue, regression issue or unignored issue)
1. Sentry automatic message to respective [Magma Slack](https://magmacore.slack.com) channel (`devops-sentry`, `devops-sentry-python`).
1. Create a Github issue for new Sentry issue.
1. [Assign a fitting owner to the new Github issue](#assigning-issues-to-developers). The owner of the issue will also be owner of the Sentry issue.
1. [Handling the Github issue](#handling-issues) with one of two outcomes:
   1. A bug was fixed in ${sentry-release}.
   1. A user error was excluded from reporting.
1. Closing the Sentry issue:
   1. [Resolve in ${sentry-release}.](#resolve-issues-on-sentry)
   1. [Ignore with certain condition.](#ignore-issues-on-sentry)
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

## Best practices 

- If you decide to ignore an Sentry issue, you should use an sensible ignore condition.
- If you decide to ignore an Sentry issue, leave a justification in the "Activity" tab.

### Finding an owner for the GH issue

An owner should be assigned to each such GH issue. It is not always obvious who to assign the GH issue to. For example Sentry issues often do not come with a stack trace and it can require some inspection of the code and its history to figure out whom to address. If this is unclear, you can either assign the issue to the respective code owners or ask for help in the Sentry channels on Magma Slack. Of course you can also assign the issue to yourself.

## Handling issues

After documenting the issues on GH, the issue needs to be handled. How an issue is resolved depends on its category of error. If an issue is a __platform error__, it has to be fixed. If a fix is merged the assignee of the GH issue should also [resolve the issue on Sentry](#resolving-issues-on-sentry).

If an issue is an __application error__ that does not require action by developers, there are several options. You can either use the _opt-out functionality_ to disconnect the issue from Sentry by tagging the error log message:

```python
from magma.common.sentry import EXCLUDE_FROM_ERROR_MONITORING

logging.error("An application error happened...", extra=EXCLUDE_FROM_ERROR_MONITORING)
```

Another option can be to _reduce the log level_ of the error to `warning` or `info`. This should only be done if it is clear that the issue need not be communicated to users as an error.

In some cases it can also make sense to make use of the existing _filter options_ that block error messages from showing up on Sentry. Error messages can be [_filtered on client side_](https://github.com/magma/magma/blob/master/docs/readmes/lte/configure_sentry.md#client-side-filters-for-error-messages), which prevents them from being sent to Sentry. This option is helpful for third party code for example. Issues can be [_filtered on Sentry side_](https://docs.sentry.io/product/data-management-settings/filtering/) as well. This option can be helpful if an issue is causing a lot of noise and should be blocked quickly without going through the review process on GH (but should not be the permanent solution).

When an application error is "resolved" by one of the above options, it should be [ignored on Sentry](#ignore-issues-on-sentry).

### Resolve issues on Sentry

You can resolve an issue on Sentry by opening it on sentry.io and hitting the drop-down menu next to the 'Resolve' button at the top. Please don't resolve an issue unconditionally (by just hitting the 'Resolve' button). Instead use the drop-down menu to choose a release in which the issue is resolved. If your fix has been merged, the option 'The current release' is a good choice.

![Resolve and Ignore Button](assets/Error-monitoring-and-triaging-workflow/resolve-ignore.png)

Sentry's resolve mechanism uses release numbers (SemVer format) that are created especially for Sentry and sent with each issue. The releases known to Sentry are listed in the 'Releases' section on sentry.io. Whenever a resolved issue re-occurs, Sentry compares its release with the release in which it was resolved. Only if the release number is newer, the issue shows up again, labeled as 'Regression'.

### Ignore issues on Sentry

To ignore a Sentry issue, you can open the issue on sentry.io and hit the 'Ignore' button at the top. This ignores an issue unconditionally (also possible via the respective Slack channel for example). Please think about defining an ignore condition instead. To do this, hit the drop-down menu next to the button and define the appropriate condition.

In case you ignore an issue unconditionally, please remember to leave a comment on your reasons in the issue's activity section.

## C/C++ native issues

## Issue Filtering

## Sentry integration with

### Slack

Assigning, resolving and ignoring Sentry issues can be done in the Slack channel directly if you link your Slack account to your Sentry account (type `/sentry link` in Slack).
