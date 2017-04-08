Our planned schema for our database collections.

# Users
- Email _(String)_
- Preferred Busy Times _(Array)_
  - Start time _(Float)_
  Stored in unix time
  - End time _(Float)_
  Stored in unix time
  - Timezone _(Int)_
- Calendars<sup>1</sup> _(Array)_ 
  - CalendarID _(String)_
  - Timezone _(Int)_

<sup>1</sup>This is the list of calendars that the user wants considered. I.E. "Princeton Powerlifting" "Princeton Ballet." Need this info to recreate calendar for Jimmy when Cindy logs in.

# Meetings
- duration (_float_) - in seconds to interface well with UNIX time
- windowStartDate (_float_) - UNIX time for possible dates for this meeting
- windowEndDate (_float_) - UNIX time for possible dates for this meeting
- participants - array
  - name - string
  - email - string
  - ID - string
  - accepted - boolean
    - true iff user has accepted email invite and uploaded calendar
    - true for meeting creator
  - selector - boolean
    - true iff this participant is the one who selects the best meeting time
- availableTimes - array - filtered down as new people add their calendars
  - startTime - float -  UNIX timestamp format
  - endTime - float -  UNIX timestamp format
  - timeZone - integer - offset from UTC (ex: -4 for America/New York timezone)
  - selected - boolean
- comments - array
  - userID - string
  - text - string
  - timestamp - float - UNIX timestamp format
