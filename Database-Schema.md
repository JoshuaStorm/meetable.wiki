Our planned schema for our database collections.

# Users
- Email _(String)_
- Access Token
- Refresh Token
- Timezone (_Int_) - recalculated from where?
- Calendar Busy Times (_Array_)
  - Start time (_Float_)
  - End time (_Float_)
- Additional Busy Times _(Array)_ - **deferred discussion**
  - Start time _(Float)_
  Stored in unix time
  - End time _(Float)_
  Stored in unix time
- Calendars<sup>1</sup> _(Array)_ 
  - CalendarID _(String)_
  - Timezone _(Int)_
- scheduledMeetings - arra of Meeting ID strings from Mongo
- invitedMeetings - array of Meeting ID strings from Mongo

- Invitations

<sup>1</sup>This is the list of calendars that the user wants considered. I.E. "Princeton Powerlifting" "Princeton Ballet." Need this info to recreate calendar for Jimmy when Cindy logs in.

# Meetings
- ID
- duration (_float_) - in seconds to interface well with UNIX time
- windowStartDate (_float_) - UNIX time for possible dates for this meeting
- windowEndDate (_float_) - UNIX time for possible dates for this meeting
- participants - array
  - ID - string
  - accepted - boolean
    - true iff user has accepted email invite and uploaded calendar
    - true for meeting creator
  - selector - boolean
    - true iff this participant is the one who selects the best meeting time
  - creator - boolean
    - did this person create the meeting
- availableTimes - array - filtered down as new people add their calendars
  - startTime - float -  UNIX timestamp format
  - endTime - float -  UNIX timestamp format
  - selected - boolean
- selectedStartTime - float -  UNIX timestamp format
- comments - array
  - userID - string
  - text - string
  - timestamp - float - UNIX timestamp format
