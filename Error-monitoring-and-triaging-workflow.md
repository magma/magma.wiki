[Sentry](https://sentry.io/welcome/) is the error monitoring platform that is used within the project. It gathers and groups the errors (called *events* in Sentry) it receives. Grouped events are called *issue* on Sentry. Each event comes with context information, e.g. tags and so called *breadcrumbs* (trail of events preceding the error).

Here, we describe how Sentry is used by Magma developers. We distinguish two types of errors

- platform errors ~ bugs
- application errors ~ user errors (configuration, broken communication etc.).

Platform errors are the type of errors that have to be handled by developers. They can be bugs, unexpected behaviour etc. Application errors are the kind of errors that have to be resolved by Magma users, that is a failure of a working program for example due to faulty configurations. These types of errors are not unexpected and have to be fixed by the user. 

Magma's Sentry is about detecting and monitoring platform errors. 

# Monitoring Sentry

Sentry makes error tracking easy. But there is still some work to do. Incoming issues need to be reviewed and appropriate actions need to be taken for Sentry to be a valuable helper in the development process. But where to look?

There are two convenient channels, `devops-sentry` and `devops-sentry-python`, in [Magma's Slack](https://magmacore.slack.com) that are connected to lab-agws-native (C/C++) and lab-agws-python Sentry projects. Each channel alerts you on all new issues from the respective project.

Alternatively, the issues can be managed through the 'Issues' section of a project on sentry.io.

Monitoring issues also includes to check their volume regularly. The volume of individual issues can be monitored in the 'Issue' section as well. There is also a 'Stats' section where the overall volume of all projects can be monitored. Both is important to recognize high-volume peaks and avoid exhaustion of Sentry limits in time.

If you feel like discovering more, check out the 'Discover' section of the project that interests you.

Finally, there is a 'Releases' section. It lists the releases known to Sentry. Sentry-releases are used by Sentry's resolve mechanism ([see below](#resolving-issues)).

# Triaging issues in Sentry (resolving, ignoring, linking and more)

While the last section was about where to look, this section is about what to do. We start with a little more Sentry specific terminology that is helpful to understand the process.

On Sentry, each issue can be in one of three states

- _unresolved_ (default)
- _ignored_
- _resolved_

Unresolved issues can be either new issues, formerly ignored issues that are unignored (because they meet their ignore condition) or issues that re-occur after they have been resolved. They carry a label that gives a way their origin (_'New issue'_, _'Unignored'_ and _'Regression'_).

New unresolved issues should be reviewed on a daily basis. This can be done by monitoring the Sentry Slack channels for new issues.
Furthermore, the 'Issue' section of your Sentry project offers a tab called 'For Review'. It contains a subset of all unresolved issues, by default it contains all new unresolved issues that are assigned to yourself or nobody yet. If not reviewed, issues are removed from the 'For Review'-list after seven days by default.

Triaging of a Sentry issue should include:
- [assign an owner if it does not have one yet](#assigning-issues-to-developers-on-sentry-and-github)
- if issue needs resolution: [create issue on GitHub (GH) or link to existing GH issue](#creating-and-linking-github-issues-to-sentry-issues)
- if issue should be ignored: ignore issue and specify the ignore-condition (for example ignore until it has appeared 50 times)
- if issue is resolved: [mark as resolved in respective version](#resolving-issues)

Assigning, resolving and ignoring Sentry issues can be done in the Slack channel directly if you link your Slack account to your Sentry account (type `/sentry link` in Slack).

If an issue has been reviewed its label (e.g. 'New issue') is removed.

Find more info on triaging issues in Sentry [here](https://docs.sentry.io/product/issues/states-triage/).

## Assigning issues to developers on Sentry and GitHub

## Creating and linking GitHub issues to Sentry issues

Integrating Sentry issues into GitHub (GH) is easy. To create a new GH issue for a Sentry issue or link it to an existing GH issue you need to open the Sentry issue and click on the button "Link GitHub Issue" in the column on the right hand side. A pop-up appears. It lets you create a new or link an existing GH issue in the [Magma Repo](https://github.com/magma/magma) to the opened Sentry issue. In case you create a new issue it is also possible to directly assign them to someone.

In GH the issue is created by 'sentry-io bot'. If an issue the is linked, the bot leaves a comment in the GH issue with a reference to the Sentry issue. Thus, it should be good practice to also leave a comment in the issue to make your authorship visible. This can also be done in the pop-up, when creating the issue (by modifying the 'Description" field in case you create a GH issue or the 'Comment' field in case you link to a GH issue).

In case you mistakenly created a link you can delete it again by clicking the x-button that appears next to the link.

## Resolving issues

# C/C++ native issues