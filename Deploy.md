Instructions we used to set this up: https://medium.com/@leonardykris/how-to-run-a-meteor-js-application-on-heroku-in-10-steps-7aceb12de234

Check the meteor settings for our Heroku server by running `heroku config` in your terminal. I don't know how to do it on heroku.com but it's probably possible. These settings worked for me.

METEOR_SETTINGS: 
MONGO_URL:       mongodb://josh:M3etable!@ds159330.mlab.com:59330/meetable-db
ROOT_URL:        https://meetable-us.herokuapp.com/ - if you use "http", it may not work in some browsers

Helpful links about this:
- http://stackoverflow.com/questions/24813130/meteor-oauth-callback-url-problems-with-heroku-domains
> When meteor boots it uses a ROOT_URL env variable. If you set this to foo.com instead of foo.herokuapp.com it will no longer do this.
> Meteor uses the ROOT_URL environment variable to determine where to redirect to with the oauth plugins