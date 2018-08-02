The time functionality of the MCP794xx series keeps track of in either 12 hour or 24-hour format. The following describes the usage of each time-related function.

#### `setHours12(int hour, bool _PM);`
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

RTC.setHours12(3); // Sets the hour to 0300

RTC.setHours12(19); // Sets the hour to 1900

RTC.setHours12(35); // Sets the hour to 2300

RTC.setHours24(24); // Sets the hour to 0000
```



	void setMinutes(int minute);									// Set the minutes
	void setSeconds(int second);									// Set the seconds
	void setTime12(int hour, bool _PM, int minute, int second);		// Set the time in 12 Hour format
	void setTime24(int hour, int minute, int second);				// Set the time in 24 Hour format
	void setYear(int year);											// Set the year
	void setMonth(int month);										// Set the month
	void setDate(int day);											// Set the day of the month
	void setWeekday(int weekday);									// Set the weekday (Monday, Tuesday, ...)
	void setCalendar(int year, int month, int day);					// Set the Date (Weekday must be set seperately)
	int getHours();													// Returns the hour (returns hour, for 12 hour format check PM variable)
	int getMinutes();												// Returns the minute of the hour
	int getSeconds();												// Returns the seconds of the minute
	int getYear();													// Returns the year (Last 2 digits)
	int getMonth();													// Returns the month
	int getDate();													// Returns the day of the month
	int getWeekday();												// Returns the weekday
