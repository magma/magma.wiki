[Sentry](https://sentry.io/welcome/) is the error monitoring platform that is used within the project.

# Monitoring Sentry


# Triaging issues in Sentry (resolving, ignoring, linking and more)

Each issue can be in one of three states

- unresolved (default)
- ignored
- resolved

Unresolved issues can be either new issues, formerly ignored issues that are unignored (because they meet their ignore condition) or issues that re-occur after they have been resolved. They carry a label that gives a way their origin ('New issue', 'Unignored' and 'Regression').

New unresolved issues should be reviewed on a daily basis. This can be done by monitoring the Sentry Slack channels for new issues.
Furthermore, the 'Issue' section of your Sentry project offers a tab called 'For Review'. It contains a subset of all unresolved issues, by default it contains all new unresolved issues that are assigned to yourself or nobody yet. If not reviewed, issues are removed from the 'For Review'-list after seven days by default.

Triaging of a Sentry issue should include:
    - assign an owner if it does not have one yet
    - if issue needs resolution: create issue on GitHub (GH) or link to existing GH issue
    - if issue should be ignored: ignore issue and specify the ignore-condition (for example ignore until it has appeared 50 times)
    - if issue is resolved: mark as resolved in respective version

Assigning, resolving and ignoring Sentry issues can be done in the Slack channel directly if you link your Slack account to your Sentry account.

If an issue has been reviewed its label (e.g. 'New issue') is removed.

Find more info on triaging issues in Sentry [here](https://docs.sentry.io/product/issues/states-triage/).

## Assigning issues to developers on Sentry and GitHub

## Creating and linking GitHub issues to Sentry issues

Integrating Sentry issues into GitHub (GH) is easy. To create a new GH issue for a Sentry issue or link it to an existing GH issue you need to open the Sentry issue and click on the button "Link GitHub Issue" in the column on the right hand side. A pop-up appears. It lets you create a new or link an existing GH issue in the [Magma Repo](https://github.com/magma/magma) to the opened Sentry issue. In case you create a new issue it is also possible to directly assign them to someone.

In GH the issue is created by 'sentry-io bot'. If an issue the is linked, the bot leaves a comment in the GH issue with a reference to the Sentry issue. Thus, it should be good practice to also leave a comment in the issue to make your authorship visible. This can also be done in the pop-up, when creating the issue (by modifying the 'Description" field in case you create a GH issue or the 'Comment' field in case you link to a GH issue).

In case you mistakenly created a link you can delete it again by clicking the x-button that appears next to the link.

# C/C++ native issues