The time functionality of the MCP794xx series keeps track of in either 12 hour or 24-hour format. The following describes the usage of each time-related function.

### `setHours12(int hour, bool _PM);`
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

### `setHours24(int hour);`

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

### `setMinutes(int minute);`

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

### `setSeconds(int second);`

### `setTime12(int hour, bool _PM, int minute, int second);

### `setTime24(int hour, int minute, int second);`

### `getHours();`

### `getMinutes();`

### `getSeconds();`							