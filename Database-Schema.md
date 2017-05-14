Our planned schema for our database collections.

# User.profile
Client-side can only access the specific `user.profile` of a logged in user.
- Email _(String)_
- Access Token
- Refresh Token
- Timezone (_Int_) - recalculated from where?
- Calendar Busy Times (_Array_)
  - Start time (_Float_)
  - End time (_Float_)
- Calendar Available Times _(Array)_
  - Start time (_Float_)
  - End time (_Float_)
- Additional Busy Times _(Array)_
  - Start time _(Float)_
  Stored in unix time
  - End time _(Float)_
  Stored in unix time
- meetRange _(Object)_ - Indicates the earliest and latest a user wants to meet
  - earliest _(TimeString?)_ - defaults 9am
  - latest _(TimeString?)_ - Defaults 10pm
- Calendars<sup>1</sup> _(Dictionary {id: {title: (String), considered (bool)})_ 
  - id _(String)_
  - title _(String)_
  - considered _(Boolean)_ - Whether or not this calendar should be considered busy or not
- meetingInvitesSent - array of Meeting ID strings from Mongo
- meetingInvitesReceived - array of Meeting ID strings from Mongo
- finalizedMeetings (_Array_) - Meeting ID strings from Mongo

<sup>1</sup>This is the list of calendars that the user wants considered. I.E. "Princeton Powerlifting" "Princeton Ballet." Need this info to recreate calendar for Jimmy when Cindy logs in.

# Temp
Client-side cannot access.
- Email (String, regex check)
- meetingInvitesReceived - array of Meeting ID strings from Mongo

# Meetings
Client-side can only access Meetings in which the current logged in user is a participant of.
- ID - generated when you insert into Mongo
- title (_string_) - Purpose of meeting
- duration (_float_) - in seconds to interface well with UNIX time
- windowStartDate (_Date_)
- windowEndDate (_Date_)
- isFinalized (_Boolean_) - False until the selector has chosen a final time for the meeting to take place (and every other detail is "final"
- readyToFinalize (_Boolean_) - True when enough people have accepted the invite (100% acceptance for now), so the selector needs to pick the final time now
- addedToGCal (_Boolean_) - True when a user has hit to push the event to GCal
- participants - array
  - ID - string (null if they aren't a user?)
  - email - string
  - accepted - boolean
    - true iff user has accepted email invite and uploaded calendar
    - true for meeting creator
  - selector - boolean
    - true iff this participant is the one who selects the best meeting time
  - creator - boolean
    - did this person create the meeting
- availableTimes - array - filtered down as new people add their calendars
  - startTime - float -  JS Date object
  - endTime - float -  JS Date object
- durationLongAvailableTimes - array - list of possible meeting times that are the correct duration
  - startTime - float -  JS Date object
  - endTime - float -  JS Date object
- selectedBlock - final meeting time that was chosen
  - startTime (_JS Date object_)
  - endTime (_JS Date object_)
- comment - associate this to a comment object