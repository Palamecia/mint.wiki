# Module

`load system.os`


This module provides tools to manage the operating system informations.


# Packages

* [[System|Package System]]

# Enums

## System.OSType


This enum describe each supported operating system types.


| Constant | Value | Description |
|----------|-------|-------------|
| [Linux](#SystemOSTypeLinux) | `0` | Linux family operating system type. |
| [MacOs](#SystemOSTypeMacOs) | `2` | Mac OS family operating system type. |
| [Windows](#SystemOSTypeWindows) | `1` | Windows family operating system type. |


# Classes

## System.OperatingSystem


This class provides an interface to


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-` `@`  | [g_lib](#SystemOperatingSystemg_lib) | Global library handle. |
| `+` `const`  | [getEnvironment](#SystemOperatingSystemgetEnvironment) | Returns the value of the environment variable `name` if exists; otherwise ret... |
| `+` `const`  | [getName](#SystemOperatingSystemgetName) | Returns the operating system current name.  |
| `+` `const`  | [getType](#SystemOperatingSystemgetType) | Returns the operating system type as a value of System.OSType.  |
| `+` `const`  | [getVersion](#SystemOperatingSystemgetVersion) | Returns the operating system current version.  |
| `~` `const`  | [new](#SystemOperatingSystemnew) | Internal constructor. |
| `+` `const`  | [setEnvironment](#SystemOperatingSystemsetEnvironment) | Sets the value of the environment variable `name` to `value` . An instance of... |
| `+` `const`  | [unsetEnvironment](#SystemOperatingSystemunsetEnvironment) | Removes the value of the environment variable `name` . An instance of SystemE... |


# Constants

* [System.OS](#SystemOS)

# Descriptions

## System.OS

`System.OperatingSystem ()`

Global operating system instance

## System.OSType.Linux

`0`

Linux family operating system type.

## System.OSType.MacOs

`2`

Mac OS family operating system type.

## System.OSType.Windows

`1`

Windows family operating system type.

## System.OperatingSystem.g_lib

`lib ('libmint-system')`

Global library handle.

## System.OperatingSystem.getEnvironment

`def (const self, name, default_value = none)`


Returns the value of the environment variable `name` if exists;
otherwise returns `default_value` .


## System.OperatingSystem.getName

`def (const self)`


Returns the operating system current name.


## System.OperatingSystem.getType

`def (const self)`


Returns the operating system type as a value of [[System.OSType|system.os#SystemOSType]].


## System.OperatingSystem.getVersion

`def (const self)`


Returns the operating system current version.


## System.OperatingSystem.new

`none`

Internal constructor.

## System.OperatingSystem.setEnvironment

`def (const self, name, value)`


Sets the value of the environment variable `name` to `value` .

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.OperatingSystem.unsetEnvironment

`def (self, name)`


Removes the value of the environment variable `name` .

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


