# Module

`load system.timezone`


This module provides the [[System.TimeZone|system.timezone#SystemTimeZone]] class which provides access to the
time zones informations.


# Packages

* [[System|Package System]]

# Enums

## System.WeekDay


This enum provides the day of week values as returned by [[System.TimeZone.weekDayFromSeconds|system.timezone#SystemTimeZoneweekDayFromSeconds]]
or [[System.TimeZone.weekDayFromMilliseconds|system.timezone#SystemTimeZoneweekDayFromMilliseconds]].


| Constant | Value | Description |
|----------|-------|-------------|
| [friday](#SystemWeekDayfriday) | `5` |  |
| [monday](#SystemWeekDaymonday) | `1` |  |
| [saturday](#SystemWeekDaysaturday) | `6` |  |
| [sunday](#SystemWeekDaysunday) | `0` |  |
| [thursday](#SystemWeekDaythursday) | `4` |  |
| [tuesday](#SystemWeekDaytuesday) | `2` |  |
| [wednesday](#SystemWeekDaywednesday) | `3` |  |


# Classes

## System.TimeZone


This class provides a stateless calculator for time zone conversions between
UTC and a specific time zone.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [!=](#SystemTimeZone-1) |  |
| `+`  | [==](#SystemTimeZone-2) |  |
| `+` `@`  | [current](#SystemTimeZonecurrent) | Returns the current system time zone.  |
| `-` `@`  | [g_lib](#SystemTimeZoneg_lib) |  |
| `+`  | [getAbbreviation](#SystemTimeZonegetAbbreviation) |  |
| `+`  | [getName](#SystemTimeZonegetName) |  |
| `+` `@`  | [list](#SystemTimeZonelist) | Returns a list of all available IANA time zone IDs on this system.  |
| `+`  | [millisecondsSinceEpoch](#SystemTimeZonemillisecondsSinceEpoch) |  |
| `-`  | [name](#SystemTimeZonename) |  |
| `+`  | [new](#SystemTimeZonenew) | Creates a new object for the time zone specified by `timezone` . The `timezo`... |
| `+`  | [secondsSinceEpoch](#SystemTimeZonesecondsSinceEpoch) |  |
| `+`  | [timeFromMilliseconds](#SystemTimeZonetimeFromMilliseconds) |  |
| `+`  | [timeFromSeconds](#SystemTimeZonetimeFromSeconds) |  |
| `+`  | [weekDayFromMilliseconds](#SystemTimeZoneweekDayFromMilliseconds) |  |
| `+`  | [weekDayFromSeconds](#SystemTimeZoneweekDayFromSeconds) |  |
| `+`  | [yearDayFromMilliseconds](#SystemTimeZoneyearDayFromMilliseconds) |  |
| `+`  | [yearDayFromSeconds](#SystemTimeZoneyearDayFromSeconds) |  |
| `-`  | [zoneinfo](#SystemTimeZonezoneinfo) |  |


# Descriptions

## System.TimeZone.!=

`def (self, other)`



## System.TimeZone.==

`def (self, other)`



## System.TimeZone.current

`def ()`


Returns the current system time zone.


## System.TimeZone.g_lib

`lib ('libmint-system')`



## System.TimeZone.getAbbreviation

`def (self, dst = false)`



## System.TimeZone.getName

`def (self)`



## System.TimeZone.list

`def ()`


Returns a list of all available IANA time zone IDs on this system.


## System.TimeZone.millisecondsSinceEpoch

`def (self, year, month, day, h = 0, min = 0, sec = 0, ms = 0)`



## System.TimeZone.name

`''`



## System.TimeZone.new

`def (self, timezone)`


Creates a new object for the time zone specified by `timezone` . The `timezone`
value can be any time zone identifier supported by the system, a IANA time zone
ID or an offset from UTC like "-05:30". The `timezone` value can also be an
instance of [[System.TimeZone|system.timezone#SystemTimeZone]].


## System.TimeZone.secondsSinceEpoch

`def (self, year, month, day, h = 0, min = 0, sec = 0)`



## System.TimeZone.timeFromMilliseconds

`def (self, milliseconds)`



## System.TimeZone.timeFromSeconds

`def (self, seconds)`



## System.TimeZone.weekDayFromMilliseconds

`def (self, milliseconds)`



## System.TimeZone.weekDayFromSeconds

`def (self, seconds)`



## System.TimeZone.yearDayFromMilliseconds

`def (self, milliseconds)`



## System.TimeZone.yearDayFromSeconds

`def (self, seconds)`



## System.TimeZone.zoneinfo

`null`



## System.WeekDay.friday

`5`



## System.WeekDay.monday

`1`



## System.WeekDay.saturday

`6`



## System.WeekDay.sunday

`0`



## System.WeekDay.thursday

`4`



## System.WeekDay.tuesday

`2`



## System.WeekDay.wednesday

`3`



