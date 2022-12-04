# Module `system.timezone`

## Description

`load system.timezone`

This module provides the [System.TimeZone](system.timezone#SystemTimeZone) class which provides access to the
time zones informations.

## Packages

* [[System|Package System]]

## Classes

### System.TimeZone

This class provides a stateless calculator for time zone conversions between
UTC and a specific time zone.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!=](#SystemTimeZone-1) | Returns `false` if the time zone described by `other` and this object are the sam... |
| `const`  | [==](#SystemTimeZone-2) | Returns `true` if the time zone described by `other` and this object are the same... |
| `@` `const`  | [current](#SystemTimeZonecurrent) | Returns the current system time zone.  |
| `const`  | [getName](#SystemTimeZonegetName) | Returns the time zone ID for the time zone.  |
| `const`  | [isDaylightTimeFromMilliseconds](#SystemTimeZoneisDaylightTimeFromMilliseconds) | Returns `true` if daylight-saving was in effect at the given date and time; oth... |
| `const`  | [isDaylightTimeFromSeconds](#SystemTimeZoneisDaylightTimeFromSeconds) | Returns `true` if daylight-saving was in effect at the given date and time; oth... |
| `@` `const`  | [list](#SystemTimeZonelist) | Returns a list of all available time zone IDs on this system.  |
| `const`  | [millisecondsSinceEpoch](#SystemTimeZonemillisecondsSinceEpoch) | Returns the amount of milliseconds since 1970-01-01T00:00:00.000Z from the gi... |
| `const`  | [new](#SystemTimeZonenew) | Creates a new object for the time zone specified by `timezone`. The `timezone` va... |
| `const`  | [secondsSinceEpoch](#SystemTimeZonesecondsSinceEpoch) | Returns the amount of seconds since 1970-01-01T00:00:00Z from the given date ... |
| `const`  | [timeFromMilliseconds](#SystemTimeZonetimeFromMilliseconds) | Returns an iterator containing the year, month, day, hours, minutes, seconds ... |
| `const`  | [timeFromSeconds](#SystemTimeZonetimeFromSeconds) | Returns an iterator containing the year, month, day, hours, minutes, seconds ... |
| `@` `const`  | [utc](#SystemTimeZoneutc) | Returns the UTC time zone.  |
| `const`  | [weekDayFromMilliseconds](#SystemTimeZoneweekDayFromMilliseconds) | Returns the weekday in this timezone for the given date and time. The date an... |
| `const`  | [weekDayFromSeconds](#SystemTimeZoneweekDayFromSeconds) | Returns the weekday in this timezone for the given date and time. The date an... |
| `const`  | [yearDayFromMilliseconds](#SystemTimeZoneyearDayFromMilliseconds) | Returns the day in the year in this timezone for the given date and time. The... |
| `const`  | [yearDayFromSeconds](#SystemTimeZoneyearDayFromSeconds) | Returns the day in the year in this timezone for the given date and time. The... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#SystemTimeZoned_ptr) | Internal time zone informations.  |
| `@` `const`  | [g_lib](#SystemTimeZoneg_lib) | Global library handle.  |



## Functions

* [toTimeZone](#toTimeZone)

## Descriptions

### System.TimeZone.!=

`def (const self, other)`

Returns `false` if the time zone described by `other` and this object are
the same time zone; otherwise returns `true`.

### System.TimeZone.==

`def (const self, const other)`

Returns `true` if the time zone described by `other` and this object are
the same time zone; otherwise returns `false`.

### System.TimeZone.current

`def ()`

Returns the current system time zone.

### System.TimeZone.d_ptr

`null`

Internal time zone informations.

### System.TimeZone.g_lib

`lib ('libmint-system')`

Global library handle.

### System.TimeZone.getName

`def (const self)`

Returns the time zone ID for the time zone.

### System.TimeZone.isDaylightTimeFromMilliseconds

`def (const self, milliseconds)`

Returns `true` if daylight-saving was in effect at the given date and
time; otherwise returns `false`. The date and time given by `milliseconds`
must be expressed in milliseconds elapsed since 1970-01-01T00:00:00.000Z
or be an instance of [System.Date](system.date#SystemDate).

### System.TimeZone.isDaylightTimeFromSeconds

`def (const self, seconds)`

Returns `true` if daylight-saving was in effect at the given date and
time; otherwise returns `false`. The date and time given by `seconds`
must be expressed in seconds elapsed since 1970-01-01T00:00:00Z or be an
instance of [System.Date](system.date#SystemDate).

### System.TimeZone.list

`def ()`

Returns a list of all available time zone IDs on this system.

### System.TimeZone.millisecondsSinceEpoch

`def (const self, year, month, day, h = 0, min = 0, sec = 0, ms = 0)`

Returns the amount of milliseconds since 1970-01-01T00:00:00.000Z from
the given date and time in this timezone.

* `year` is the year of the date and must be a number.
* `month` is the month of the date and must be a number between 1 and 12.
* `day` is the day of the date and must be a number between 1 and 31.
* `h` is the amount of hours of the time and must be a number between 0 and 23.
* `min` is the amount of minutes of the time and must be a number between 0 and 59.
* `sec` is the amount of seconds of the time and must be a number between 0 and 60.
* `ms` is the amount of milliseconds of the time and must be a number between 0 and 999.


### System.TimeZone.new

`def (self, timezone)`

Creates a new object for the time zone specified by `timezone`.

The `timezone` value can be any time zone identifier supported by the system, a IANA time zone ID or an offset 
from UTC like "-05:30".

Raises [Exception.ValueError](exception.exception#ExceptionValueError) if the `timezone` value is not valid or not supported by the system.

Raises [Exception.RuntimeError](exception.exception#ExceptionRuntimeError) if the system time zone database is not available or not supported by the system.

### System.TimeZone.secondsSinceEpoch

`def (const self, year, month, day, h = 0, min = 0, sec = 0)`

Returns the amount of seconds since 1970-01-01T00:00:00Z from the given
date and time in this timezone.

* `year` is the year of the date and must be a number.
* `month` is the month of the date and must be a number between 1 and 12.
* `day` is the day of the date and must be a number between 1 and 31.
* `h` is the amount of hours of the time and must be a number between 0 and 23.
* `min` is the amount of minutes of the time and must be a number between 0 and 59.
* `sec` is the amount of seconds of the time and must be a number between 0 and 60.


### System.TimeZone.timeFromMilliseconds

`def (const self, milliseconds)`

Returns an iterator containing the year, month, day, hours, minutes, seconds
and milliseconds in this timezone for the given date and time. The date and
time given by `milliseconds` must be expressed in milliseconds elapsed since 
1970-01-01T00:00:00.000Z or be an instance of [System.Date](system.date#SystemDate).

### System.TimeZone.timeFromSeconds

`def (const self, seconds)`

Returns an iterator containing the year, month, day, hours, minutes, seconds
and milliseconds in this timezone for the given date and time. The date and
time given by `seconds` must be expressed in seconds elapsed since 
1970-01-01T00:00:00Z or be an instance of [System.Date](system.date#SystemDate).

### System.TimeZone.utc

`def ()`

Returns the UTC time zone.

### System.TimeZone.weekDayFromMilliseconds

`def (const self, milliseconds)`

Returns the weekday in this timezone for the given date and time. The
date and time given by `milliseconds` must be expressed in milliseconds
elapsed since 1970-01-01T00:00:00.000Z or be an instance of [System.Date](system.date#SystemDate).

The [System.WeekDay](system.locale#SystemWeekDay) enum can be used to check returned values.

### System.TimeZone.weekDayFromSeconds

`def (const self, seconds)`

Returns the weekday in this timezone for the given date and time. The
date and time given by `seconds` must be expressed in seconds elapsed
since 1970-01-01T00:00:00Z or be an instance of [System.Date](system.date#SystemDate).

The [System.WeekDay](system.locale#SystemWeekDay) enum can be used to check returned values.

### System.TimeZone.yearDayFromMilliseconds

`def (const self, milliseconds)`

Returns the day in the year in this timezone for the given date and time.
The date and time given by `milliseconds` must be expressed in milliseconds
elapsed since 1970-01-01T00:00:00.000Z or be an instance of [System.Date](system.date#SystemDate).

### System.TimeZone.yearDayFromSeconds

`def (const self, seconds)`

Returns the day in the year in this timezone for the given date and time.
The date and time given by `seconds` must be expressed in seconds elapsed
since 1970-01-01T00:00:00Z or be an instance of [System.Date](system.date#SystemDate).

### toTimeZone

`def (self)`

Converts `self` to [System.TimeZone](system.timezone#SystemTimeZone). If `value` is already a [System.TimeZone](system.timezone#SystemTimeZone), the object is returned; otherwise,
if it provides a `toTimeZone` method, the result of the method call is returned; otherwise, a new object is created.

