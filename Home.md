# Meetable Project Progress 

## 3/22/17 - Video call meeting  
- To do for rest of spring break:  
     - Everyone: test Casey's and Shayan's pull requests  
     - Josh: manage merge conflicts  
     - Casey: re-organize Flow Router to have Flow Group Routes  
     - David and Shayan: pulling and displaying Google calendar information
- David - started pulling Google Calendar data
     - Current just prints next 10 events from one of the logged in user’s calendars to the meteor terminal
     - Main issue now is figuring out how to print all events from all calendars, because when I try it, there are weird asynchronous data errors

## 3/21/17 - User accounts updates (Casey)
- added an error page for any url that isn't properly routed to (helpful for checking to see if my routes are working) 
- added a dashboard page which pulls the first name of user from Google profile to display a welcome message. ~~Still haven't linked it so that the site automatically goes to this page after signing in.~~ Implemented automatic redirection on sign-in in second commit.
     - one issue with the name feature is that it requires people to have put a first name in their Google profile, which not everyone has (i.e. I never personalized my Princeton account)
- request Cal permissions by doing away with {{> atForm}} and instead rolling out our own Google authentication with Meteor.signinWithGoogle()

## 3/21/17 - Video call meeting  
- Merge Casey's branch.  
- Distribute jobs:   
     - Casey: configure database for user accounts;  
     - David: Gcal permissions  
     - Shayan: calendar display  
     - Josh: configure emails

## 3/20/17 Casey's initial website setup
It has a home page with Google login and 'useraccounts' package (but no saving information on database yet).

Key decisions to note:
- twbs:bootstrap
- replace accounts-ui with useraccounts-bootstrap for better appearance and full login page instead of just the dropdown
- Flow Router with BlazeLayout (we have an App_body template which contains a "main" section, which renders different templates, i.e. login-page, based on the url routing)