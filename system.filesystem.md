# Module

`load system.filesystem`


This module provides tools to manage the file system informations.


# Packages

* [[System|Package System]]

# Enums

## System.StandardPath


This enum represent a standrad path type that can be used to query a standard
path to the file system.


| Constant | Value | Description |
|----------|-------|-------------|
| [applications](#SystemStandardPathapplications) | `7` | An application location like `'/usr/bin'` or `'C:/Program Files'` |
| [cache](#SystemStandardPathcache) | `10` | A cache location like `'~/.cache'` or `'C:/Users/<user>/AppData/Local/Cache'` |
| [config](#SystemStandardPathconfig) | `15` | A configuration location like `'~/.config'` or `'C:/Users/<user>/AppData/Local/???'` |
| [data](#SystemStandardPathdata) | `12` | A data location like `'~/???'` or `'C:/Users/<user>/AppData/Roaming'` |
| [desktop](#SystemStandardPathdesktop) | `1` | A desktop location like `'~/Desktop'` or `'C:/Users/<user>/Desktop'` |
| [documents](#SystemStandardPathdocuments) | `2` | A document location like `'~/Documents'` or `'C:/Users/<user>/Documents'` |
| [download](#SystemStandardPathdownload) | `6` | A download location like `'~/Downloads'` or `'C:/Users/<user>/Downloads'` |
| [fonts](#SystemStandardPathfonts) | `9` | A font location like `'/usr/share/fonts'` or `'C:/Windows/Fonts'` |
| [global_cache](#SystemStandardPathglobal_cache) | `11` | A global cache location like `'/var/cache'` or `'C:/ProgramData/???'` |
| [global_config](#SystemStandardPathglobal_config) | `16` | A global configuration location like `'/???'` or `'C:/ProgramData/???'` |
| [global_data](#SystemStandardPathglobal_data) | `14` | A global data location like `'/usr/share'` or `'C:/ProgramData'` |
| [home](#SystemStandardPathhome) | `0` | An home location like `'~'` or `'C:/Users/<user>'` |
| [local_data](#SystemStandardPathlocal_data) | `13` | A local data location like `'~/.local/share'` or `'C:/Users/<user>/AppData/Local'` |
| [movies](#SystemStandardPathmovies) | `4` | A document location like `'~/Movies'` or `'C:/Users/<user>/Movies'` |
| [musics](#SystemStandardPathmusics) | `3` | A music location like `'~/Musics'` or `'C:/Users/<user>/Musics'` |
| [pictures](#SystemStandardPathpictures) | `5` | A picture location like `'~/Pictures'` or `'C:/Users/<user>/Pictures'` |
| [temporary](#SystemStandardPathtemporary) | `8` | A temporary location like `'/tmp'` or `'C:/Users/<user>/AppData/Local/Temp'` |


# Classes

## System.FileSystem



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [findStandardPath](#SystemFileSystemfindStandardPath) | Returns the most significant existing `path` under a root that matches the gi... |
| `+`  | [findStandardPaths](#SystemFileSystemfindStandardPaths) | Returns an array of each existing `path` under a root that matches the givent... |
| `-` `@`  | [g_lib](#SystemFileSystemg_lib) |  |
| `+`  | [getStandardPath](#SystemFileSystemgetStandardPath) | Returns the most significant path that matches the givent `type` . The `type`... |
| `+`  | [getStandardPaths](#SystemFileSystemgetStandardPaths) | Returns an array of each path that matches the givent `type` . The `type` par... |
| `~`  | [new](#SystemFileSystemnew) |  |


# Constants

* [System.FS](#SystemFS)

# Descriptions

## System.FS

`System`

Global file system instance

## System.FileSystem.findStandardPath

`def (self, type, path)`


Returns the most significant existing `path` under a root that matches
the givent `type` . The `type` parameter must be a value from
[[System.StandardPath|system.filesystem#SystemStandardPath]].


## System.FileSystem.findStandardPaths

`def (self, type, path)`


Returns an array of each existing `path` under a root that matches the
givent `type` . The `type` parameter must be a value from
[[System.StandardPath|system.filesystem#SystemStandardPath]].


## System.FileSystem.g_lib

`lib ('libmint-system')`



## System.FileSystem.getStandardPath

`def (self, type)`


Returns the most significant path that matches the givent `type` . The
`type` parameter must be a value from [[System.StandardPath|system.filesystem#SystemStandardPath]].


`def (self, type, path)`


Returns the most significant `path` with a root that matches the givent
`type` . The `type` parameter must be a value from [[System.StandardPath|system.filesystem#SystemStandardPath]].


## System.FileSystem.getStandardPaths

`def (self, type)`


Returns an array of each path that matches the givent `type` . The `type`
parameter must be a value from [[System.StandardPath|system.filesystem#SystemStandardPath]].


## System.FileSystem.new

`none`



## System.StandardPath.applications

`7`

An application location like `'/usr/bin'` or `'C:/Program Files'`

## System.StandardPath.cache

`10`

A cache location like `'~/.cache'` or `'C:/Users/<user>/AppData/Local/Cache'`

## System.StandardPath.config

`15`

A configuration location like `'~/.config'` or `'C:/Users/<user>/AppData/Local/???'`

## System.StandardPath.data

`12`

A data location like `'~/???'` or `'C:/Users/<user>/AppData/Roaming'`

## System.StandardPath.desktop

`1`

A desktop location like `'~/Desktop'` or `'C:/Users/<user>/Desktop'`

## System.StandardPath.documents

`2`

A document location like `'~/Documents'` or `'C:/Users/<user>/Documents'`

## System.StandardPath.download

`6`

A download location like `'~/Downloads'` or `'C:/Users/<user>/Downloads'`

## System.StandardPath.fonts

`9`

A font location like `'/usr/share/fonts'` or `'C:/Windows/Fonts'`

## System.StandardPath.global_cache

`11`

A global cache location like `'/var/cache'` or `'C:/ProgramData/???'`

## System.StandardPath.global_config

`16`

A global configuration location like `'/???'` or `'C:/ProgramData/???'`

## System.StandardPath.global_data

`14`

A global data location like `'/usr/share'` or `'C:/ProgramData'`

## System.StandardPath.home

`0`

An home location like `'~'` or `'C:/Users/<user>'`

## System.StandardPath.local_data

`13`

A local data location like `'~/.local/share'` or `'C:/Users/<user>/AppData/Local'`

## System.StandardPath.movies

`4`

A document location like `'~/Movies'` or `'C:/Users/<user>/Movies'`

## System.StandardPath.musics

`3`

A music location like `'~/Musics'` or `'C:/Users/<user>/Musics'`

## System.StandardPath.pictures

`5`

A picture location like `'~/Pictures'` or `'C:/Users/<user>/Pictures'`

## System.StandardPath.temporary

`8`

A temporary location like `'/tmp'` or `'C:/Users/<user>/AppData/Local/Temp'`

