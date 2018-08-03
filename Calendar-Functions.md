The calendar functionality of the MCP794xx series keeps track of the last two digits of the year, month, date, and the day of the week. The following describes the usage of each calendar-related function.

***

### `void setYear(int year);`
This function sets the year by recording the last two digits of the current year. The function rounds up or down invalid values to prevent errors occurring.

Parameter|Description
---------|-----------
`int year`| the last two digits of the year


Usage:
```
MCP794xx RTC;

RTC.setYear(45); // Sets the year to xx45

RTC.setYear(3); // Sets the year to xx03

RTC.setYear(123); // Sets the year to xx99

RTC.setYear(-34); // Sets the year to xx00
```

***

### `void setMonth(int month);`

This function sets the month. The function rounds up or down invalid values to prevent errors occurring.

Parameter|Description
---------|-----------
`int month`| the current month (values 1-12)

There are also definitions for this function built into the library. This is to assist with plain language programming. The following table lists the set of definitions which can be used for the `int month` parameter.

Def.|Month
---------|-----------
`_JAN`| January
`_FEB`| February
`_MAR`| March
`_APR`| April
`_MAY`| May
`_JUN`| June
`_JUL`| July
`_AUG`| August
`_SEPT`| September
`_OCT`| October
`_NOV`| November
`_DEC`| December

Usage:
```
MCP794xx RTC;

RTC.setMonth(3); // Sets the month to March

RTC.setMonth(_OCT); // Sets the month to October

RTC.setMonth(23); // Sets the month to December

RTC.setMonth(-1); // Sets the month to January
```

***

### `void setDate(int date);`

This function sets the date of the month, i.e. 24'th, 10'th, 2'nd,... The function rounds up or down invalid values to prevent errors occurring.

Parameter|Description
---------|-----------
`int date`| the date of the month

_**Note**_: This function cannot check for valid dates, it only conforms inputs to a 1-31 valid input value. For example it cannot check if Feburary 31'st is an invalid date.


Usage:
```
MCP794xx RTC;

RTC.setDate(23); // Sets the date to the 23'rd

RTC.setDate(6); // Sets the date to the 5'th

RTC.setDate(44); // Sets the date to the 31'st

RTC.setDate(-3); // Sets the date to the 1'st
```

***

### `void setWeekday(int weekday);`

This function sets the weekday. The function rounds up or down invalid values to prevent errors occurring.

Parameter|Description
---------|-----------
`int weekday`| the current day of the week. (value 1-7; user defined)

There are also definitions for this function built into the library. This is to assist with plain language programming. The following table lists the set of definitions which can be used for the `int weekday` parameter. If the definitions are not used, the value representation is otherwise user defined.

Def.|Month
---------|-----------
`_MON`| Monday
`_TUE`| Tuesday
`_WED`| Wednesday
`_THUR`| Thursday
`_FRI`| Friday
`_SAT`| Saturday
`_SUN`| Sunday


Usage:
```
MCP794xx RTC;

RTC.setWeekday(3); // Sets the weekday to Wednesday (if library def. are used)

RTC.setWeekday(_FRI); // Sets the weekday to Friday

RTC.setWeekday(10); // Sets the weekday to Sunday (if library def. are used)

RTC.setWeekday(-1); // Sets the weekdat to Monday (if library def. are used)
```

***

### `void setCalendar(int year, int month, int date);`

This function sets the month. The function rounds up or down invalid values to prevent errors occurring.

Parameter|Description
---------|-----------
`int year`| the last two digits of the year
`int month`| the current month (values 1-12)
`int date`| the date of the month

_**Note**_: This function cannot check for valid dates, it only conforms inputs to probably valid values. For example it cannot check if Feburary 31'st is an invalid date.

There are also definitions for this function built into the library. This is to assist with plain language programming. The following table lists the set of definitions which can be used for the `int month` parameter.

Def.|Month
---------|-----------
`_JAN`| January
`_FEB`| February
`_MAR`| March
`_APR`| April
`_MAY`| May
`_JUN`| June
`_JUL`| July
`_AUG`| August
`_SEPT`| September
`_OCT`| October
`_NOV`| November
`_DEC`| December

Usage:
```
MCP794xx RTC;

RTC.setCalendar(89, 5, 23); // Sets the calendar to year xx89, May 23'rd

RTC.setCalendar(24, _AUG, 7); // Sets the calendar to year xx24, August 7'th

RTC.setCalendar(150, 14, 35); // Sets the calendar to year xx99, December 31'st

RTC.setCalendar(-2, -12, -7); // Sets the calendar to year xx00, Janurary 1'st
```

***

### `int getYear();`

This function returns the year value from the RTC.

Parameter|Description
---------|-----------
return value| integer value, returns the last two digits for the year from the RTC module

Usage:
```
MCP794xx RTC;
int year;

RTC.setYear(45); // Sets the year to xx45

year = RTC.getYear(); // Returns 45

RTC.setYear(3); // Sets the year to xx03

year = RTC.getYear(); // Returns 3

RTC.setYear(123); // Sets the year to xx99

year = RTC.getYear(); // Returns 99

RTC.setYear(-34); // Sets the year to xx00

year = RTC.getYear(); // Returns 0

```

***

### `int getMonth();`

This function returns the month value from the RTC.

Parameter|Description
---------|-----------
return value| integer value, returns the month from the RTC module

Usage:
```
MCP794xx RTC;

int month;

RTC.setMonth(3); // Sets the month to March

month = RTC.getMonth(); // Returns 3 -> _MAR -> March

RTC.setMonth(_OCT); // Sets the month to October

month = RTC.getMonth(); // Returns 10 -> _OCT -> October

RTC.setMonth(23); // Sets the month to December

month = RTC.getMonth(); // Returns 12 -> _DEC -> December

RTC.setMonth(-1); // Sets the month to January

month = RTC.getMonth(); // Returns 1 -> _JAN -> January
```


***

### `int getDate();`

This function returns the date value from the RTC.

Parameter|Description
---------|-----------
return value| integer value, returns the date from the RTC module

Usage:
```
MCP794xx RTC;

int date;

RTC.setDate(23); // Sets the date to the 23'rd

date = RTC.getDate(); // Returns 23

RTC.setDate(6); // Sets the date to the 5'th

date = RTC.getDate(); // Returns 5

RTC.setDate(44); // Sets the date to the 31'st

date = RTC.getDate(); // Returns 31

RTC.setDate(-3); // Sets the date to the 1'st

date = RTC.getDate(); // Returns 1
```

***

### `int getWeekday();`

This function returns the weekday value from the RTC.

Parameter|Description
---------|-----------
return value| integer value, returns the day of the week from the RTC module

Usage:
```
MCP794xx RTC;

int weekday;

RTC.setWeekday(3); // Sets the weekday to Wednesday (if library def. are used)

weekday = RTC.getWeekday(); // Returns 3 -> _WED -> Wednesday

RTC.setWeekday(_FRI); // Sets the weekday to Friday

weekday = RTC.getWeekday(); // Returns 5 -> _FRI -> Friday

RTC.setWeekday(10); // Sets the weekday to Sunday (if library def. are used)

weekday = RTC.getWeekday(); // Returns 7 -> _SUN -> Sunday

RTC.setWeekday(-1); // Sets the weekdat to Monday (if library def. are used)

weekday = RTC.getWeekday(); // Returns 1 -> _MON -> Monday
```