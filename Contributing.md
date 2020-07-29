We have a few general guidelines for contributors to Magma. Please read the relevant coding style wikis for more information on specific standards for code contributions.

Commits Must be Signed Off
---

You must sign-off *all* the commits on the originating branch for a pull request with the `-s` flag in Git. There is a CI check that will fail if any commit in your branch has an unsigned commit. If you've forgotten to sign-off a commit, you can `git commit --amend -s`, or `git rebase --signoff` to sign-off an entire branch at once.

Tag your Pull Request Titles
---

Tag your PR titles with the relevant parts of the codebase that you're touching. E.g.:

```
[orc8r] Commit message here
[agw][sessiond] Message
[cwag][aaa]
[ci]
[proposal]
```

Use your best judgement and existing precedent for now to pick tags. In the future, we will be more prescriptive with tagging and add some automation to label your PR accordingly.

Use Imperative Mood for Pull Requests
---

Use [imperative mood](https://en.wikipedia.org/wiki/Imperative_mood) for the title and description of your pull requests. A simple way to check this is to mentally prepend the phrase "This commit will ..." to the title and each bullet point of your description. For example:

Bad title:

> [This commit will...] Adds extra logging to Foo component

Good title and description:

> [This commit will...] Add extra logging to Foo component
> - Add extra info logs during startup of Foo

Pull Request Test Plans are Mandatory
---

Fill out the "Test Plan" section of your pull requests with details on how you tested and verified your patch. On a trivial diff, you can simply specify "CI" if your PR has a green CircleCI run. On larger diffs that affect multiple areas of the stack (e.g. AGW + Orchestrator), you should list all of the manual verification steps you took.

This is enforced by reviewers for now but we will enforce this with automation in the future.

Mark Backwards-Breaking Pull Requests as Such
---

The default PR template has a checkbox to indicate if a change is backwards-breaking. A backwards-breaking change fits one or more of the following criteria:

1. Will require a manual intervention on the next upgrade (e.g. data migration script)
2. Breaks backwards-compatibility of a REST API endpoint (e.g. URI change or introduction of a new mandatory field)
3. Will break the southbound interfaces between AGW and Orchestrator in a way that will require both components to upgrade in a coordinated way.

All backwards-breaking changes and their mitigation steps will be aggregated in the next release's release notes.