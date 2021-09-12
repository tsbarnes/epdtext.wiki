# Configuring epdtext

Your settings for `epdtext` are stored in `local_settings.py`. There's an example, `local_settings.py.example`, included in the repository. The options are documented there as well, but for reference the available options are also described here.

## local_settings.py

* `DEBUG` - set to True to enable debug messages (default: False)
* `LOGFILE` - file path to save the logs to a file, set to None to disable (default: None)
* `LOGO` - path to the logo displayed on the `uptime` screen (default: "/home/pi/epdtext/logo.png")
* `FONT` - path to a TTF font file to use (default: "/usr/share/fonts/truetype/dejavu/DejaVuSansMono.ttf")
* `TIME` - amount of time in seconds to wait between automatic reloads (default: 900)
* `CALENDAR_URLS` - a list of calendars with type and URL of the calendar (default: empty list)
  * each entry in the list should have both the `type` and `url` fields
  * For example, to access a CalDAV calendar on example.com:
    * `{ type: 'caldav', url: 'http://example.com/caldav' }`
* `CALENDAR_REFRESH` - amount of time in seconds to wait between fetching calendar events from the servers (default: 900)
* `TIMEZONE` - sets the timezone to use for calendar and tasks (default: system timezone)
* `SCREENS` - the list of screens to load and use (default: load all screens located in the `screens/` directory)
* `AFFIRMATIONS` - a list of messages to be randomly displayed on the `affirmations` screen
