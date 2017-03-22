# 3/21/17 - Video call meeting  
- Merge Casey's branch.  
- Distribute jobs:   
     - Casey: configure database for user accounts;  
     - David: Gcal permissions  
     - Shayan: calendar display  
     - Josh: configure emails

# 3/20/17 Casey's initial website setup
It has a home page with Google login and 'useraccounts' package (but no saving information on database yet).

Key decisions to note:
- twbs:bootstrap
- replace accounts-ui with useraccounts-bootstrap for better appearance and full login page instead of just the dropdown
- Flow Router with BlazeLayout (we have an App_body template which contains a "main" section, which renders different templates, i.e. login-page, based on the url routing)