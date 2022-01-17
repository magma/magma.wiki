[Sentry](https://sentry.io/welcome/) is the error monitoring platform that is used within the project.

# Monitoring Sentry


# Triaging issues in Sentry (resolving, ignoring, linking and more)

Each issue can be in one of three states

- unresolved (default)
- ignored
- resolved

*Unresolved* issues can be either new issues, formerly ignored issues that are unignored (because they meet their ignore condition) or issues that re-occur after they have been resolved. They carry a label that gives a way their origin ('New issue', 'Unignored' and 'Regression').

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

## Creating and linking GitHub issues to Sentry issues

## Assigning issues to developers on Sentry and GitHub

# C/C++ native issues