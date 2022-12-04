# Module `system.os`

## Description

`load system.os`

This module provides tools to manage the operating system informations.

## Packages

* [[System|Package System]]

## Enums

### System.OSType

This enum describe each supported operating system types.

| Constant | Value | Description |
|----------|-------|-------------|
| [FreeBSD](#SystemOSTypeFreeBSD) | `2` | FreeBSD family operating system type.  |
| [Linux](#SystemOSTypeLinux) | `0` | Linux family operating system type.  |
| [MacOS](#SystemOSTypeMacOS) | `3` | Mac OS family operating system type.  |
| [Windows](#SystemOSTypeWindows) | `1` | Windows family operating system type.  |

## Classes

### System.OperatingSystem

This class provides an interface to manage the operating system informations.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [getEnvironment](#SystemOperatingSystemgetEnvironment) | Returns the value of the environment variable `name` if exists; otherwise returns ``... |
| `const`  | [getName](#SystemOperatingSystemgetName) | Returns the operating system current name.  |
| `const`  | [getType](#SystemOperatingSystemgetType) | Returns the operating system type as a value of `System.OperatingSystem.System`... |
| `const`  | [getVersion](#SystemOperatingSystemgetVersion) | Returns the operating system current version.  |
| `const`  | [setEnvironment](#SystemOperatingSystemsetEnvironment) | Sets the value of the environment variable `name` to `value`. Raises `System.Opera`... |
| `const`  | [unsetEnvironment](#SystemOperatingSystemunsetEnvironment) | Removes the value of the environment variable `name`. Raises `System.OperatingSy`... |

#### Package members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [new](#SystemOperatingSystemnew) | Internal constructor.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [g_lib](#SystemOperatingSystemg_lib) | Global library handle.  |



## Constants

* [System.OS](#SystemOS)

## Descriptions

### System.OS

`System.OperatingSystem ()`

Global operating system instance

### System.OSType.FreeBSD

`2`

FreeBSD family operating system type.

### System.OSType.Linux

`0`

Linux family operating system type.

### System.OSType.MacOS

`3`

Mac OS family operating system type.

### System.OSType.Windows

`1`

Windows family operating system type.

### System.OperatingSystem.g_lib

`lib ('libmint-system')`

Global library handle.

### System.OperatingSystem.getEnvironment

`def (const self, name, defaultValue = none)`

Returns the value of the environment variable `name` if exists;
otherwise returns `defaultValue`.

### System.OperatingSystem.getName

`def (const self)`

Returns the operating system current name.

### System.OperatingSystem.getType

`def (const self)`

Returns the operating system type as a value of [System.OSType](system.os#SystemOSType).

### System.OperatingSystem.getVersion

`def (const self)`

Returns the operating system current version.

### System.OperatingSystem.new

`def (self)`

Internal constructor.

### System.OperatingSystem.setEnvironment

`def (const self, name, value)`

Sets the value of the environment variable `name` to `value`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.OperatingSystem.unsetEnvironment

`def (self, name)`

Removes the value of the environment variable `name`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

