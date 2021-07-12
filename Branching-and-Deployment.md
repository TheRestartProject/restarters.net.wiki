We are using a simplified branching structure (not Git Flow) because development typically only involves 1-2 people.

`master` is always kept in a state that is ready for merging to production and pushing live.

# Development

## Features and non-urgent bugs

Features and bug fixes are worked on on branches, and submitted via pull requests.

### If you work for Restart

If you have write access to the repo.

- Developer creates a branch off of the `develop` branch.
- Naming
  - begins with the name of the story in Jira, e.g DOT-1234, following by an underscore, following by short text reasonably indicative of which issue it relates to, in plain english.  
  - e.g. `DOT-1346_safari-timepicker`
- During dev, push the branch to restarters.dev, and check out to that branch for someone to feature test - we have multiple app instances available to test features concurrently
- Regularly (e.g. daily) merge develop in to the feature branch, so the feature branch doesn't diverge too far away
- When the feature has been signed off by the tester, a pull request is created against `develop` from the feature branch
  - Code review discussion takes place on the PR.
  - Review requested from relevant other dev
- When code review complete, merged in to the `develop` branch

### If you are helping out

- via fork and pull request - see [Forking Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow).

## Urgent bugs

We make any hotfixes directly on the live server:
* Make the fix on the live server on the production branch.
* Push the changes to master.
* Merge master into develop.
* Run the smoke test as per below.
* Notify whoever needs to know that the hotfix is now live via Slack (as well as Jira).

# Releases/Deployment

The code on the live server is deployed by pushing to a "live" repo which lives on the live server under /var/repo/restarters.git.  You'll need to have set that up as a remote if you're doing this for the first time.

## Preparing the release

```
git checkout develop
git pull
git checkout master
git pull
git merge develop
git push origin master
```
This will trigger a build on [CircleCI](https://app.circleci.com/pipelines/github/TheRestartProject/restarters.net) - wait and check this works.

## Pushing to production

### From local machine
This assumes you've already done something like this:

`git remote add live ssh://restarters/var/repo/restarters.git`

```
git checkout production
git pull
git merge master
cp .env.example .env
php composer.phar install --no-dev
npm install
export NODE_OPTIONS=--max-old-space-size=8192; npm run prod
git add public resources vendor composer.lock composer.json package.json package-lock.json
# Note: next step may fail with 'nothing to commit, working tree clean' if npm run prod didn't produce any changes
git commit -m "Build assets" 
git push origin production
git push live production
```

### On server

- run migrations

```
cd /srv/users/serverpilot/apps/restarters/
php artisan migrate # type 'yes' when prompted
```
- translations

Import newly added translations to the translation manager:

```
php artisan translations:import
```

### Smoke test

First check top level sections look OK. (i.e. click through Fixometer, Events, Groups sections), and anything relevant to the specific release that might need an extra look at.

Then run through tests at https://github.com/TheRestartProject/restarters.net/wiki/Regression-Testing.

## Tidying up

Make sure `develop` has latest changes from `master` for our new sprint:

```
git checkout develop
git merge master
```

- although git flow doesn't say anything about pushing to production, it would appear as if deployments are from from master
  - `production` exists because it is currently the only place where we check in changes to the built assets (e.g. via npm build / composer installs)
  - ideally we remove `production`, but only after we have entirely removed built assets from the source tree

- `production` branch is pushed to live environment via a git push to the `live` remote.  See Server & Deployment details for more info.


# TODO

- [X] IN PROGRESS: rename `dev2` to `develop`
- [ ] Review if we want to do rebasing
  - "Utilizing git rebase during the review and merge stages of a feature branch will create enforce a cohesive Git history of feature merges." (https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
  - "But, if you’re partial to a linear history, it’s possible to rebase the feature onto the tip of master before executing the merge, resulting in a fast-forward merge." (https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
- [X] DONE: introduce the `release` branch into the process
- [X] DONE: git flow doesn't say anything about how to manage QA of multiple feature branches at once
  - We can push to different branches on dev, accessible by different ports.
