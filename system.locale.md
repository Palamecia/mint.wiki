# Module

`load system.locale`


This module provides the [[System.Locale|system.locale#SystemLocale]] class which provides access to the
locale informations.


# Packages

* [[System|Package System]]

# Enums

## System.DateFormat


This enum describes the different formats that can be used when converting
date and time informations to string.


| Constant | Value | Description |
|----------|-------|-------------|
| [Long](#SystemDateFormatLong) | `1` | Longer format. |
| [Short](#SystemDateFormatShort) | `0` | Shorter format. |

## System.DateType


This enum describes the different types that can be used when converting
date and time informations to string.


| Constant | Value | Description |
|----------|-------|-------------|
| [DateAndTime](#SystemDateTypeDateAndTime) | `0` | Date and time format. |
| [DateOnly](#SystemDateTypeDateOnly) | `1` | Date format. |
| [TimeAmPm](#SystemDateTypeTimeAmPm) | `3` | 12-hour format. |
| [TimeOnly](#SystemDateTypeTimeOnly) | `2` | Time format. |

## System.Month


This enum provides the month values as returned by [[System.Date.getMonth|system.date#SystemDategetMonth]].


| Constant | Value | Description |
|----------|-------|-------------|
| [April](#SystemMonthApril) | `4` | Month number for "April". |
| [August](#SystemMonthAugust) | `8` | Month number for "August". |
| [December](#SystemMonthDecember) | `12` | Month number for "December". |
| [February](#SystemMonthFebruary) | `2` | Month number for "February". |
| [January](#SystemMonthJanuary) | `1` | Month number for "January". |
| [July](#SystemMonthJuly) | `7` | Month number for "July". |
| [June](#SystemMonthJune) | `6` | Month number for "June". |
| [March](#SystemMonthMarch) | `3` | Month number for "March". |
| [May](#SystemMonthMay) | `5` | Month number for "May". |
| [November](#SystemMonthNovember) | `11` | Month number for "November". |
| [October](#SystemMonthOctober) | `10` | Month number for "October". |
| [September](#SystemMonthSeptember) | `9` | Month number for "September". |

## System.WeekDay


This enum provides the day of week values as returned by [[System.TimeZone.weekDayFromSeconds|system.timezone#SystemTimeZoneweekDayFromSeconds]]
or [[System.TimeZone.weekDayFromMilliseconds|system.timezone#SystemTimeZoneweekDayFromMilliseconds]].


| Constant | Value | Description |
|----------|-------|-------------|
| [Friday](#SystemWeekDayFriday) | `5` | Weekday number for "Friday". |
| [Monday](#SystemWeekDayMonday) | `1` | Weekday number for "Monday". |
| [Saturday](#SystemWeekDaySaturday) | `6` | Weekday number for "Saturday". |
| [Sunday](#SystemWeekDaySunday) | `0` | Weekday number for "Sunday". |
| [Thursday](#SystemWeekDayThursday) | `4` | Weekday number for "Thursday". |
| [Tuesday](#SystemWeekDayTuesday) | `2` | Weekday number for "Tuesday". |
| [Wednesday](#SystemWeekDayWednesday) | `3` | Weekday number for "Wednesday". |


# Classes

## System.Locale


This class provides informations about a specific locale.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [!=](#SystemLocale-1) | Returns `false` if the locale described by `other` and this object are the sa... |
| `+` `const`  | [==](#SystemLocale-2) | Returns `true` if the locale described by `other` and this object are the sam... |
| `+` `const`  | [amName](#SystemLocaleamName) | Returns the localized name of the "AM" suffix for times specified using the c... |
| `+` `@` `const`  | [current](#SystemLocalecurrent) | Returns the locale used by this application.  |
| `+` `const`  | [dateFormat](#SystemLocaledateFormat) | Returns the localized format string for System.Date.toString, in the format s... |
| `+` `const`  | [dayName](#SystemLocaledayName) | Returns the localized name of the `day` , in the format specified by `type` .... |
| `-` `@`  | [g_lib](#SystemLocaleg_lib) | Global library handle. |
| `+` `const`  | [getName](#SystemLocalegetName) | Returns the name of the locale.  |
| `+` `@` `const`  | [list](#SystemLocalelist) | Returns a list of all available locale names on this system.  |
| `-`  | [locale](#SystemLocalelocale) | Internal locale informations. |
| `+` `const`  | [monthName](#SystemLocalemonthName) | Returns the localized name of `month` , in the format specified by `type` . T... |
| `-`  | [name](#SystemLocalename) | Internal locale name. |
| `+` `const`  | [new](#SystemLocalenew) | Creates a new object for the locale identified by `desc` . The `desc` paramet... |
| `+` `const`  | [pmName](#SystemLocalepmName) | Returns the localized name of the "PM" suffix for times specified using the c... |
| `+` `@` `const`  | [setCurrent](#SystemLocalesetCurrent) | Changes the locale used by this application to `locale` . An instance of Syst... |


# Descriptions

## System.DateFormat.Long

`1`

Longer format.

## System.DateFormat.Short

`0`

Shorter format.

## System.DateType.DateAndTime

`0`

Date and time format.

## System.DateType.DateOnly

`1`

Date format.

## System.DateType.TimeAmPm

`3`

12-hour format.

## System.DateType.TimeOnly

`2`

Time format.

## System.Locale.!=

`def (const self, const other)`


Returns `false` if the locale described by `other` and this object are
the same locale; otherwise returns `true` .


## System.Locale.==

`def (const self, const other)`


Returns `true` if the locale described by `other` and this object are
the same locale; otherwise returns `false` .


## System.Locale.amName

`def (const self)`


Returns the localized name of the "AM" suffix for times specified using
the conventions of the 12-hour clock.


## System.Locale.current

`def ()`


Returns the locale used by this application.


## System.Locale.dateFormat

`def (const self, type = System.DateType.DateAndTime)`


Returns the localized format string for [[System.Date.toString|system.date#SystemDatetoString]], in the
format specified by `type` .


## System.Locale.dayName

`def (const self, day, type = System.DateFormat.Long)`


Returns the localized name of the `day` , in the format specified by `type` .

The value of `day` can be a value from the [[System.WeekDay|system.locale#SystemWeekDay]] enum.


## System.Locale.g_lib

`lib ('libmint-system')`

Global library handle.

## System.Locale.getName

`def (const self)`


Returns the name of the locale.


## System.Locale.list

`def ()`


Returns a list of all available locale names on this system.


## System.Locale.locale

`null`

Internal locale informations.

## System.Locale.monthName

`def (const self, month, type = System.DateFormat.Long)`


Returns the localized name of `month` , in the format specified by `type` .

The value of `month` can be a value from the [[System.Month|system.locale#SystemMonth]] enum.


## System.Locale.name

`''`

Internal locale name.

## System.Locale.new

`def (self, desc)`


Creates a new object for the locale identified by `desc` . The `desc`
parameter must be a valid locale name or an instance of [[System.Locale|system.locale#SystemLocale]].


## System.Locale.pmName

`def (const self)`


Returns the localized name of the "PM" suffix for times specified using
the conventions of the 12-hour clock.


## System.Locale.setCurrent

`def (self, locale)`


Changes the locale used by this application to `locale` .

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.Month.April

`4`

Month number for "April".

## System.Month.August

`8`

Month number for "August".

## System.Month.December

`12`

Month number for "December".

## System.Month.February

`2`

Month number for "February".

## System.Month.January

`1`

Month number for "January".

## System.Month.July

`7`

Month number for "July".

## System.Month.June

`6`

Month number for "June".

## System.Month.March

`3`

Month number for "March".

## System.Month.May

`5`

Month number for "May".

## System.Month.November

`11`

Month number for "November".

## System.Month.October

`10`

Month number for "October".

## System.Month.September

`9`

Month number for "September".

## System.WeekDay.Friday

`5`

Weekday number for "Friday".

## System.WeekDay.Monday

`1`

Weekday number for "Monday".

## System.WeekDay.Saturday

`6`

Weekday number for "Saturday".

## System.WeekDay.Sunday

`0`

Weekday number for "Sunday".

## System.WeekDay.Thursday

`4`

Weekday number for "Thursday".

## System.WeekDay.Tuesday

`2`

Weekday number for "Tuesday".

## System.WeekDay.Wednesday

`3`

Weekday number for "Wednesday".

