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

