### :warning: Some commands used in this workflow are not generally safe to use for beginners. Especially branch deletion and force pushes should only be made with care!

## Productivity tools

This is a list of opinionated tools for a git workflow. No tool on the list is strictly required.

- Git
    - [`hub`](https://github.com/github/hub): Git CLI wrapper providing extended functionality, e.g. opening a PR
- GitHub
    - [Refined GitHub](https://github.com/sindresorhus/refined-github): browser extension simplifying GitHub interface and adding some useful features
    - [Notifier for GitHub](https://github.com/sindresorhus/notifier-for-github): browser extension to get GitHub notifications sent to your desktop
    - [Sourcegraph](https://docs.sourcegraph.com/integration/browser_extension): browser extension to add [Sourcegraph](https://sourcegraph.com/github.com/magma/magma) functionality directly to GitHub
        - [Codecov](https://sourcegraph.com/extensions/sourcegraph/codecov): Sourcegraph extension to display code coverage metrics
        - [Code ownership](https://sourcegraph.com/extensions/sourcegraph/code-ownership): Sourcegraph extension to show codeowners for each file
        - [Open in IntelliJ](https://sourcegraph.com/extensions/sourcegraph/open-in-intellij): Sourcegraph extension to open a file in your dev machine's IntelliJ instance
- IntelliJ
    - [Native support for GitHub code reviews](https://www.youtube.com/watch?v=MoXxF3aWW8k&ab_channel=IntelliJIDEAbyJetBrains)

## Workflow

This section provides an opinionated view on how to manage the fork-and-pull-request-workflow, assuming that

- an up-to-date version of git and
- `hub` wrapper command

are installed.

```bash
# Note: see below for the Git and shell aliases used in this code block

###############
# Get started #
###############

# Fork the Magma repo
# ...

# Clone your forked Magma repo
git clone git@github.com:YOUR_USERNAME/magma.git && cd magma

# Set upstream
git remote add upstream git@github.com:magma/magma.git

###########
# Open PR #
###########

# Checkout master and fast-forward to match upstream
git-update

# Create new dev branch on top of latest master
git-update YOUR_NEW_DEV_BRANCH

# Make changes, and package as a *single* commit on your dev branch
# ...

# Open pull request
git open-pr

# Make requested changes, without committing anything
# ...

# Amend the single commit and force-push to update the PR
git amend-pr

# [optional] Rebase PR onto master
git-rebase

# [optional] Rebase PR onto another PR
git-rebase TARGET_BRANCH

# [note] If there's a merge commit during git-rebase, after completing the
# merge, you need to finish updating the reference branches
git-rebase-finish

###############
# Look around #
###############

# Full commit graph -- super helpful for figuring out what's going on
git graph-all

# Diff between PR and trunk
git diff-base

# Diff between local dev branch and origin dev branch
git diff-origin

############
# Clean up #
############

# When you have no open PRs, you can clear all local branches to clean up
# your git commit graph
git delete-local-branches
```

### Necessary aliases

```gitconfig
# ~/.gitconfig

[alias]
	delete-local-branches = !git branch | grep --invert-match master | xargs git branch --delete
	commit-amend = commit --signoff --amend --no-edit
	diff-base = !git diff $(git branch --show-current)_base
	diff-origin = !git diff origin/$(git branch --show-current)
	graph = graph-all --max-count=30
	graph-all = log --graph --all --format=format:'%C(auto)%h%C(reset) %C(cyan)(%cr)%C(reset)%C(auto)%d%C(reset) %s %C(dim white)- %an%C(reset)'
	amend-pr = !git add --all && git commit --signoff --amend --no-edit && git push --force
	open-pr = !git push-branch && git pull-request --browse
	push-branch = push --set-upstream origin HEAD
```

```bashrc
# shell rc file

# git-update updates master with upstream changes, and optionally creates a feature branch.
function git-update() {
    git checkout master && git pull upstream master && git push origin master

    local br=${1}
    if [[ $br != "" ]]; then
        local br_base=${br}_base
        git branch ${br_base}
        git checkout -b ${br}
    fi
}

# git-rebase rebases current branch on master, or the specified target.
# $1    target
# $2+   args passed to rebase command
#
# Note: if there's a merge conflict, after handling the merge conflict,
# you need to finish by running git-rebase-finish.
function git-rebase() {
    local to=${1:-master}
    local args=${@:2}
    local br=$(git branch --show-current)
    local br_base=${br}_base

    # Save values to file in case rebase fails
    echo "${to} ${br} ${br_base}" > ~/.gitrebase

    git rebase --onto ${to} ${br_base} ${br} ${args} && git checkout ${br_base} && git reset --hard ${to} && git checkout ${br}
}

# git-rebase-finish completes the rebase started by git-rebase.
function git-rebase-finish() {
    local vals
    read -r -a vals < ~/.gitrebase
    local to=${vals[0]}
    local br=${vals[1]}
    local br_base=${vals[2]}
    git checkout ${br_base} && git reset --hard ${to} && git checkout ${br}
}
```




```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```