Internal workings that we'd like to change, but that aren't urgent.  (Anything *more* urgent will be in Jira).

- [X] Upgrade to recent Laravel.
- [ ] move away from moment.js
  - https://momentjs.com/docs/#/-project-status/ 
- [ ] should we use https://github.com/pnoeric/discourse-api-php 
  - feels a bit like we're just slowly rolling our own version of it
- [ ] We should probably be using Laravel Passport and CreateFreshApiToken for authorisation of API calls, which is the idiomatic way to authorise API calls.  We had trouble with this, perhaps because we're on an old version of Laravel.  Meanwhile we're using the more basic method of ensuring an api_token exists for the user in suitable cases.