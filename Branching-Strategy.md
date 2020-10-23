We are currently using a [Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) that is almost but not quite [Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). We will most likely move to Git Flow proper, for consistency, and we want to make better use of releases and git-flow covers this.

`master` is always kept in a state that is ready for merging to production and pushing live.

# Development

## Features and non-urgent bugs

Bugs and features are submitted via pull requests:

- Developer creates a fork of the `dev2` branch.
- Naming
  - begins with the name of the story in Jira, e.g DOT-1234, following by an underscore, following by short text reasonably indicative of which issue it relates to, in plain english.  
  - e.g. `DOT-1346_safari-timepicker`
- Once first round of dev is complete, a pull request is created against `dev2` from the feature branch
  - Code review discussion takes place on the PR.
  - Review requested from relevant other dev
- When code review complete, merged in to the `dev2` branch and then pushed to testing environment for feature testing.

## Urgent bugs

We use hotfix branches off of master for this.

- when done, merged into `master` and `develop`
- and push to production too, if critical

# Releases/Deployment

## Current
Changes that have been tested and signed off by QA are merged from `dev2` to `master`, then merged from `master` to `production`.

`production` branch is pushed to live environment via a git push to the `live` remote.  See Server & Deployment details for more info.

## To incorporate git flow...

- in terms of feature and hotfixes, nothing changes
- changes completed and signed off from `dev2` would go into a release branch for the sprint
  - named `release/X.X.X` 
  - when to create this?  
    - technically just before release, so maybe end of Monday before sprint finishes
- when `release/X.X.X` branch is ready, merge it in to `master`
    - tag it with with a version number
    - then delete the `release/X.X.X` branch
- although git flow doesn't say anything about pushing to production, it would appear as if deployments are from from master
  - we should maybe remove the `production`, although I'm tempted to keep that as the place where we do npm build / composer installs while those are still in the source tree


# TODO

- rename `dev2` to `develop`
- introduce the `release` branch into the process
- Review if we want to do rebasing
  - "Utilizing git rebase during the review and merge stages of a feature branch will create enforce a cohesive Git history of feature merges." (https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
  - "But, if you’re partial to a linear history, it’s possible to rebase the feature onto the tip of master before executing the merge, resulting in a fast-forward merge." (https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
- git flow doesn't say anything about how to manage QA of multiple feature branches at once
