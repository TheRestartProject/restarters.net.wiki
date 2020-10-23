# Branching Strategy

We are currently using a [Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) that is almost but not quite [Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). We will most likely move to Git Flow proper, for consistency, and we want to make better use of releases and git-flow covers this.

`master` is always kept in a state that is ready for merging to production and pushing live.

## Development

Bugs and features are submitted via pull requests:

- Developer creates a fork of the `dev2` branch.
- Naming
  - begins with the name of the story in Jira, e.g DOT-1234, following by an underscore, following by short text reasonably indicative of which issue it relates to, in plain english.  
  - e.g. `DOT-1346_safari-timepicker`
- Once first round of dev is complete, a pull request is created against `dev2` from the feature branch
  - Code review discussion takes place on the PR.
  - Review requested from relevant other dev
- When code review complete, merged in to the `dev2` branch and then pushed to testing environment for feature testing.

## Deployment

Changes that have been tested and signed off by QA are merged from `dev2` to `master`, then merged from `master` to `production`, by Neil.

`production` branch is pushed to live environment via a git push to the `live` remote.  See Server & Deployment details for more info.

## TODO

- rename `dev2` to `develop`
- introduce the `release` branch into the process
