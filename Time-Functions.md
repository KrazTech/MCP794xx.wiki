The time functionality of the MCP794xx series keeps track of in either 12 hour or 24-hour format. The following describes the usage of each time-related function.

### `void setHours12(int hour, bool _PM);`
This function sets the hour in 12-hour format. The function rounds up or down invalid values to prevent errors occurring.

Parameter|Description
---------|-----------
`int hour`| the hour you wish to set on the MCP794xx module.
`bool _PM`| 1/true if the time is in the PM, i.e. 12 pm, 3 pm...

Usage:
```
MCP794xx RTC;

RTC.setHours12(3, true); // Sets the hour to 3 pm

RTC.setHours12(5, false); // Sets the hour to 5 am

RTC.setHours12(35, true); // Sets the hour to 12 pm, rounds down due to invalid input
```

### `void setHours24(int hour);`

This function sets the hour in 23-hour format. The function rounds up or down invalid values to prevent errors occurring.

Parameter|Description
---------|-----------
`int hour`| the hour you wish to set on the MCP794xx module.

Usage:
```
MCP794xx RTC;

RTC.setHours24(3); // Sets the hour to 0300

RTC.setHours24(19); // Sets the hour to 1900

RTC.setHours24(35); // Sets the hour to 2300

RTC.setHours24(24); // Sets the hour to 0000
```

### `void setMinutes(int minute);`

This function sets the minutes. The function rounds up or down invalid values to prevent errors occurring.

Parameter|Description
---------|-----------
`int minute`| the minute you wish to set on the MCP794xx module.

Usage:
```
MCP794xx RTC;

RTC.setMinutes(3); // Sets the minute to 3

RTC.setMinutes(19); // Sets the minute to 19

RTC.setMinutes(78); // Sets the minute to 59

RTC.setMinutes(-23); // Sets the minute to 0
```

### `void setSeconds(int second);`

This function sets the seconds. The function rounds up or down invalid values to prevent errors occurring.

Parameter|Description
---------|-----------
`int seconds`| the seconds you wish to set on the MCP794xx module.

Usage:
```
MCP794xx RTC;

RTC.setSeconds(32); // Sets the minute to 32

RTC.setSeconds(9); // Sets the minute to 9

RTC.setSeconds(98); // Sets the minute to 59

RTC.setSeconds(-3); // Sets the minute to 0
```

### `void setTime12(int hour, bool _PM, int minute, int second);`

This function sets the time in 12-hour format with one function call. The function rounds up or down invalid values to prevent errors occurring.

Parameter|Description
---------|-----------
`int hour`| the hour you wish to set on the MCP794xx module.
`bool _PM`| 1/true if the time is in the PM, i.e. 12 pm, 3 pm...
`int minute`| the minute you wish to set on the MCP794xx module.
`int seconds`| the seconds you wish to set on the MCP794xx module.

Usage:
```
MCP794xx RTC;

RTC.setTime12(3, false, 38, 21); // Sets the time to 3:38:21 am (hh:mm:ss)

RTC.setTime12(12, true, 21, 00); // Sets the time to 12:21:00 pm (hh:mm:ss)

RTC.setTime12(14, false, 96, 61); // Sets the time to 12:59:59 am (hh:mm:ss)

RTC.setTime12(-3, true,-54, -1); // Sets the time to 1:00:00 pm (hh:mm:ss)
```

### `void setTime24(int hour, int minute, int second);`

This function sets the time in 24-hour format with one function call. The function rounds up or down invalid values to prevent errors occurring.

Parameter|Description
---------|-----------
`int hour`| the hour you wish to set on the MCP794xx module.
`int minute`| the minute you wish to set on the MCP794xx module.
`int seconds`| the seconds you wish to set on the MCP794xx module.

Usage:
```
MCP794xx RTC;

RTC.setTime24(4, 12, 00); // Sets the time to 04:12:00 (hh:mm:ss)

RTC.setTime24(13, 19, 32); // Sets the time to 13:19:32 (hh:mm:ss)

RTC.setTime24(25, 96, 61); // Sets the time to 23:59:59 (hh:mm:ss)

RTC.setTime24(-3, -54, -1); // Sets the time to 00:00:00 (hh:mm:ss)
```

### `int getHours();`

### `int getMinutes();`

### `int getSeconds();`							