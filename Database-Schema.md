Our planned schema for our database collections.

# Users
# Events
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
