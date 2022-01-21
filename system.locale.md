# Module

`load system.locale`



# Packages

* [[System|Package System]]

# Enums

## System.Locale.FormatType



| Constant | Value | Description |
|----------|-------|-------------|
| [long](#SystemLocaleFormatTypelong) | `0` |  |
| [narrow](#SystemLocaleFormatTypenarrow) | `2` |  |
| [short](#SystemLocaleFormatTypeshort) | `1` |  |


# Classes

## System.Locale



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [!=](#SystemLocale-1) |  |
| `+`  | [==](#SystemLocale-2) |  |
| `+` `enum` | [FormatType](#SystemLocaleFormatType) |  |
| `+` `@`  | [current](#SystemLocalecurrent) | Returns the locale used by this application.  |
| `+`  | [dateFormat](#SystemLocaledateFormat) | Returns the format string for System.Date.toString used by this locale.  |
| `-` `@`  | [g_lib](#SystemLocaleg_lib) |  |
| `+`  | [getName](#SystemLocalegetName) | Returns the name of the locale.  |
| `-`  | [name](#SystemLocalename) |  |
| `+`  | [new](#SystemLocalenew) | Creates a new object for the locale identified by `desc` .  |
| `+` `@`  | [setCurrent](#SystemLocalesetCurrent) | Changes the locale used by this application to `locale` . Returns `true` on s... |


# Descriptions

## System.Locale.!=

`def (self, other)`



## System.Locale.==

`def (self, other)`



## System.Locale.FormatType.long

`0`



## System.Locale.FormatType.narrow

`2`



## System.Locale.FormatType.short

`1`



## System.Locale.current

`def ()`


Returns the locale used by this application.


## System.Locale.dateFormat

`def (self, type = System.Locale.FormatType.long)`


Returns the format string for [[System.Date.toString|system.date#SystemDatetoString]] used by this locale.


## System.Locale.g_lib

`lib ('libmint-system')`



## System.Locale.getName

`def (self)`


Returns the name of the locale.


## System.Locale.name

`''`



## System.Locale.new

`def (self, desc)`


Creates a new object for the locale identified by `desc` .


## System.Locale.setCurrent

`def (self, locale)`


Changes the locale used by this application to `locale` . Returns `true` on
success; otherwise returns `false` .


