Internal workings that we'd like to change, but that aren't urgent.  (Anything *more* urgent will be in Jira).

- Upgrade to recent Laravel.
- move away from moment.js
  - https://momentjs.com/docs/#/-project-status/ 
- should we use https://github.com/pnoeric/discourse-api-php 
  - feels a bit like we're just slowly rolling our own version of it
- We should probably be using Laravel passport for authorisation of API calls, but we had trouble with this, probably because we're on an old version of Laravel.  Meanwhile we've rolled our own using api_token.