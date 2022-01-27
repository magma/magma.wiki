[Sentry](https://sentry.io/welcome/) is the error monitoring platform used within the project. It gathers and groups errors (called *events* in Sentry) it receives. Grouped events are called *issue* on Sentry. Each event comes with context information, e.g. tags and *breadcrumbs* (trail of events preceding the error).

Here, we describe how Sentry is used by Magma developers. We distinguish two types of errors

- platform errors ~ bugs and
- application errors ~ user errors (configuration, broken communication etc.).

_Platform errors_ are the type of errors that have to be handled by developers. They can be bugs or unexpected behavior.
_Application errors_ are the kind of errors that have to be resolved by Magma users, that is a failure of a working program for example due to faulty configurations. These types of errors are not unexpected and have to be fixed by the user. 

Magma's Sentry is dedicated to detection and monitoring of platform errors.
You need to have permissions to access the [Magma Sentry](https://sentry.io/organizations/lf-9c/projects/).

## Sentry workflow for new errors

1. Trigger: New error submitted to Sentry as event
1. Sentry automatic message to respective [Magma Slack](https://magmacore.slack.com) channel (`devops-sentry`).
1. Create a Github issue for new Sentry event.
1. Assign a fitting owner to the new Github event. The owner of the issue will also be owner of the Sentry event.
1. Handling the Github issue with one of two outcomes:
   1. A bug was fixed in ${version}.
   1. A user error was excluded from reporting.
1. Closing the Sentry event with the respective status:
   1. Resolve in ${version}.
   1. Ignore.
1. Closing Github issue naming the action taken. (Can be a linked PR, of course.)

## Monitoring Sentry

Sentry makes error tracking easy. But there is still some work to do. Incoming issues need to be reviewed and appropriate actions need to be taken for Sentry to be a valuable helper in the development process. But where to look?

There are two convenient channels, `devops-sentry` and `devops-sentry-python`, in [Magma's Slack](https://magmacore.slack.com) that are connected to lab-agws-native (C/C++) and lab-agws-python Sentry projects. Each channel alerts you on all new issues from the respective project.

Alternatively, the issues can be managed through the 'Issues' section of a project on sentry.io.

Monitoring issues also includes to check their volume regularly. The volume of individual issues can be monitored in the 'Issue' section as well. There is also a 'Stats' section where the overall volume of all projects can be monitored. Both is important to recognize high-volume peaks and avoid exhaustion of Sentry limits in time.

If you feel like discovering more, check out the 'Discover' section of the project that interests you.

## Triaging issues in Sentry (resolving, ignoring, linking and more)

While the last section was about where to look, this section is about what to do. We start with a little more Sentry specific terminology that is helpful to understand the process.

On Sentry, each issue can be in one of three states

- _unresolved_ (default)
- _ignored_
- _resolved_

Unresolved issues can be either new issues, formerly ignored issues that are unignored (because they meet their ignore condition) or issues that re-occur after they have been resolved. They carry a label that gives a way their origin (_'New issue'_, _'Unignored'_ and _'Regression'_).

New unresolved issues should be reviewed on a daily basis. This can be done by monitoring the Sentry Slack channels for new issues.
Furthermore, the 'Issue' section of your Sentry project offers a tab called 'For Review'. It contains a subset of all unresolved issues, by default it contains all new unresolved issues that are assigned to yourself or nobody yet. If not reviewed, issues are removed from the 'For Review'-list after seven days by default.

Triaging of a Sentry issue should include:
- [Creating a GitHub issue to assign an owner](#assigning-issues-to-developers)
- [Handling the issue](#handling-issues) depending on its error type (platform or application error)
- If the issue is resolved: [mark as resolved in respective release](#resolve-issues-on-sentry)
- If the issue should be ignored: [ignore issue](#ignore-issues-on-sentry) and specify the ignore-condition (for example ignore until it has appeared 50 times)

Assigning, resolving and ignoring Sentry issues can be done in the Slack channel directly if you link your Slack account to your Sentry account (type `/sentry link` in Slack).

If an issue has been reviewed its label (e.g. 'New issue') is removed.

Find more info on triaging issues in Sentry [here](https://docs.sentry.io/product/issues/states-triage/).

## Assigning issues to developers

The team that is monitoring Sentry should open a corresponding GH issue for each issue on Sentry (or link it to an existing one) for issues that should be handled. Issues that only appear rarely or are considered known and unimportant should be [marked as ignored](#ignore-issues-on-sentry).

In case you ignore an issue at this stage without an ignore condition, please leave a comment in the "Activity" tab of the issue to explain your decision briefly. 

### Creating and linking GitHub issues to Sentry issues

Integrating Sentry issues into GH is done simply by clicking the button "Link GitHub Issue" in the column on the right hand side. You can either create a new issue or link the Sentry issue to an existing issue.

Please note that the 'sentry-io bot' is author of issues or comments that you create via Sentry. Thus, it should be good practice to leave an additional comment to make your authorship visible. (This can also be done directly in the pop-up that opens when you click on "Link GitHub issue". Use the 'Description' or 'Comment' field.)

To delete a mistakenly created link to a GH issue from Sentry, hit the x-button that appears next to the link.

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

Sentry's resolve mechanism uses release numbers (SemVer format) that are created especially for Sentry and sent with each issue. The releases known to Sentry are listed in the 'Releases' section on sentry.io. Whenever a resolved issue re-occurs, Sentry compares its release with the release in which it was resolved. Only if the release number is newer, the issue shows up again, labeled as 'Regression'.

### Ignore issues on Sentry

To ignore a Sentry issue, you can open the issue on sentry.io and hit the 'Ignore' button at the top. This ignores an issue unconditionally (also possible via the respective Slack channel for example). Please think about defining an ignore condition instead. To do this, hit the drop-down menu next to the button and define the appropriate condition.

In case you ignore an issue unconditionally, please remember to leave a comment on your reasons in the issue's activity section.

## C/C++ native issues