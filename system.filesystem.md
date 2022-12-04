# Module `system.filesystem`

## Description

`load system.filesystem`

This module provides tools to manage the file system informations.

## Packages

* [[System|Package System]]

## Enums

### System.StandardPath

This enum represent a standard path type that can be used to query a standard
path to the file system.

| Constant | Value | Description |
|----------|-------|-------------|
| [Applications](#SystemStandardPathApplications) | `8` | An application location like `'/usr/bin'` or `'C:/Program Files'`  |
| [Cache](#SystemStandardPathCache) | `11` | A cache location like `'~/.cache'` or `'C:/Users/<user>/AppData/Local/Cache'`  |
| [Config](#SystemStandardPathConfig) | `16` | A configuration location like `'~/.config'` or `'C:/Users/<user>/AppData/Local/???'` |
| [Data](#SystemStandardPathData) | `13` | A data location like `'~/???'` or `'C:/Users/<user>/AppData/Roaming'`  |
| [Desktop](#SystemStandardPathDesktop) | `2` | A desktop location like `'~/Desktop'` or `'C:/Users/<user>/Desktop'`  |
| [Documents](#SystemStandardPathDocuments) | `3` | A document location like `'~/Documents'` or `'C:/Users/<user>/Documents'`  |
| [Download](#SystemStandardPathDownload) | `7` | A download location like `'~/Downloads'` or `'C:/Users/<user>/Downloads'`  |
| [Fonts](#SystemStandardPathFonts) | `10` | A font location like `'/usr/share/fonts'` or `'C:/Windows/Fonts'`  |
| [GlobalCache](#SystemStandardPathGlobalCache) | `12` | A global cache location like `'/var/cache'` or `'C:/ProgramData/???'`  |
| [GlobalConfig](#SystemStandardPathGlobalConfig) | `17` | A global configuration location like `'/???'` or `'C:/ProgramData/???'`  |
| [GlobalData](#SystemStandardPathGlobalData) | `15` | A global data location like `'/usr/share'` or `'C:/ProgramData'`  |
| [Home](#SystemStandardPathHome) | `1` | An home location like `'~'` or `'C:/Users/<user>'`  |
| [LocalData](#SystemStandardPathLocalData) | `14` | A local data location like `'~/.local/share'` or `'C:/Users/<user>/AppData/Local'`  |
| [Movies](#SystemStandardPathMovies) | `5` | A document location like `'~/Movies'` or `'C:/Users/<user>/Movies'`  |
| [Musics](#SystemStandardPathMusics) | `4` | A music location like `'~/Musics'` or `'C:/Users/<user>/Musics'`  |
| [Pictures](#SystemStandardPathPictures) | `6` | A picture location like `'~/Pictures'` or `'C:/Users/<user>/Pictures'`  |
| [Root](#SystemStandardPathRoot) | `0` | The system root location like `'/'` or `'C:'`  |
| [Temporary](#SystemStandardPathTemporary) | `9` | A temporary location like `'/tmp'` or `'C:/Users/<user>/AppData/Local/Temp'`  |

## Classes

### System.FileSystem

This class provides an interface to interact with the file system and
access standard locations.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [PathSeparator](#SystemFileSystemPathSeparator) | Native environment path list separator: `':'` on Unix and `';'` on Windows.  |
| `@` `const`  | [Separator](#SystemFileSystemSeparator) | Native directory separator: `'/'` on Unix and `'\\'` on Windows.  |
| `@` `const`  | [SeparatorPattern](#SystemFileSystemSeparatorPattern) | Pattern used to match a directory separator in a path.  |
| `const`  | [findStandardPath](#SystemFileSystemfindStandardPath) | Returns the most significant existing `path` under a root that matches the given ``... |
| `const`  | [findStandardPaths](#SystemFileSystemfindStandardPaths) | Returns an array of each existing `path` under a root that matches the given `type`... |
| `const`  | [getStandardPath](#SystemFileSystemgetStandardPath) | Returns the most significant path that matches the given `type`. The `type` param... |
| `const`  | [getStandardPaths](#SystemFileSystemgetStandardPaths) | Returns an array of each path that matches the given `type`. The `type` parameter... |

#### Package members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [new](#SystemFileSystemnew) | Internal constructor.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [g_lib](#SystemFileSystemg_lib) | Global library handle.  |



## Constants

* [System.FS](#SystemFS)

## Descriptions

### System.FS

`System.FileSystem ()`

Global file system instance

### System.FileSystem.PathSeparator

`none`

Native environment path list separator: `':'` on Unix and `';'` on Windows.

### System.FileSystem.Separator

`none`

Native directory separator: `'/'` on Unix and `'\\'` on Windows.

### System.FileSystem.SeparatorPattern

`none`

Pattern used to match a directory separator in a path.

### System.FileSystem.findStandardPath

`def (const self, % type, path)`

Returns the most significant existing `path` under a root that matches
the given `type`. The `type` parameter must be a value from
[System.StandardPath](system.filesystem#SystemStandardPath).

### System.FileSystem.findStandardPaths

`def (const self, % type, path)`

Returns an array of each existing `path` under a root that matches the
given `type`. The `type` parameter must be a value from
[System.StandardPath](system.filesystem#SystemStandardPath).

### System.FileSystem.g_lib

`lib ('libmint-system')`

Global library handle.

### System.FileSystem.getStandardPath

`def (const self, % type)`

Returns the most significant path that matches the given `type`. The
`type` parameter must be a value from [System.StandardPath](system.filesystem#SystemStandardPath).

`def (const self, % type, path)`

Returns the most significant `path` with a root that matches the given
`type`. The `type` parameter must be a value from [System.StandardPath](system.filesystem#SystemStandardPath).

### System.FileSystem.getStandardPaths

`def (const self, % type)`

Returns an array of each path that matches the given `type`. The `type`
parameter must be a value from [System.StandardPath](system.filesystem#SystemStandardPath).

### System.FileSystem.new

`none`

Internal constructor.

### System.StandardPath.Applications

`8`

An application location like `'/usr/bin'` or `'C:/Program Files'`

### System.StandardPath.Cache

`11`

A cache location like `'~/.cache'` or `'C:/Users/<user>/AppData/Local/Cache'`

### System.StandardPath.Config

`16`

A configuration location like `'~/.config'` or `'C:/Users/<user>/AppData/Local/???'`

### System.StandardPath.Data

`13`

A data location like `'~/???'` or `'C:/Users/<user>/AppData/Roaming'`

### System.StandardPath.Desktop

`2`

A desktop location like `'~/Desktop'` or `'C:/Users/<user>/Desktop'`

### System.StandardPath.Documents

`3`

A document location like `'~/Documents'` or `'C:/Users/<user>/Documents'`

### System.StandardPath.Download

`7`

A download location like `'~/Downloads'` or `'C:/Users/<user>/Downloads'`

### System.StandardPath.Fonts

`10`

A font location like `'/usr/share/fonts'` or `'C:/Windows/Fonts'`

### System.StandardPath.GlobalCache

`12`

A global cache location like `'/var/cache'` or `'C:/ProgramData/???'`

### System.StandardPath.GlobalConfig

`17`

A global configuration location like `'/???'` or `'C:/ProgramData/???'`

### System.StandardPath.GlobalData

`15`

A global data location like `'/usr/share'` or `'C:/ProgramData'`

### System.StandardPath.Home

`1`

An home location like `'~'` or `'C:/Users/<user>'`

### System.StandardPath.LocalData

`14`

A local data location like `'~/.local/share'` or `'C:/Users/<user>/AppData/Local'`

### System.StandardPath.Movies

`5`

A document location like `'~/Movies'` or `'C:/Users/<user>/Movies'`

### System.StandardPath.Musics

`4`

A music location like `'~/Musics'` or `'C:/Users/<user>/Musics'`

### System.StandardPath.Pictures

`6`

A picture location like `'~/Pictures'` or `'C:/Users/<user>/Pictures'`

### System.StandardPath.Root

`0`

The system root location like `'/'` or `'C:'`

### System.StandardPath.Temporary

`9`

A temporary location like `'/tmp'` or `'C:/Users/<user>/AppData/Local/Temp'`

