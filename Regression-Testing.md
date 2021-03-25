Critical tests to check against https://restarters.dev after each release.

At present, these must be tested manually.  Each links to a feature specification file that can be followed manually to perform the test.

These are written in the Gherkin format, with the long-term intention of being automated, e.g. with [BrowserStack and CucumberJs](https://www.browserstack.com/docs/automate/selenium/getting-started/nodejs/cucumber-js#introduction).

# Log in and account creation

## Account creation

- [Registering a new account](https://github.com/TheRestartProject/restarters.net/blob/master/features/02-Login_Register_Onboarding/02-Register/Registering-a-new-account.feature)
   
## Log in

- [Logging in](https://github.com/TheRestartProject/restarters.net/blob/master/features/02-Login_Register_Onboarding/03-SignIn.feature)

## SSO
  
- [Automatic login to Talk](https://github.com/TheRestartProject/restarters.net/blob/master/features/02-Login_Register_Onboarding/SSO/Login-to-Discourse.feature)
- [Automatic login to the Wiki](https://github.com/TheRestartProject/restarters.net/blob/master/features/02-Login_Register_Onboarding/SSO/Login-to-Wiki.feature)

# Dashboard

- [Dashboard](https://github.com/TheRestartProject/restarters.net/blob/master/features/03-Dashboard/Dashboard.feature)

# Fixometer

- [View global impact](https://github.com/TheRestartProject/restarters.net/blob/master/features/06-Fixometer/ViewGlobalImpact.feature)
- [View list of items](https://github.com/TheRestartProject/restarters.net/blob/master/features/06-Fixometer/ViewAllItems.feature)
- [Filter list of items](https://github.com/TheRestartProject/restarters.net/blob/master/features/06-Fixometer/FilterItems.feature)
  
# Events

- [View my event listings](https://github.com/TheRestartProject/restarters.net/blob/master/features/04-Events/Listings/ViewMyEvents.feature)
- can create a new event
- can edit event details
- can add devices to a past event
- can RSVP to an event

# Groups

- can view list of groups
- can create a new group
- can edit group details
- can follow a group
