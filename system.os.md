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
| [linux](#SystemOSTypelinux) | `0` |  |
| [mac_os](#SystemOSTypemac_os) | `2` |  |
| [windows](#SystemOSTypewindows) | `1` |  |


# Classes

## System.OperatingSystem


This class provides an interface to


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-` `@`  | [g_lib](#SystemOperatingSystemg_lib) |  |
| `+`  | [getType](#SystemOperatingSystemgetType) |  |
| `+`  | [getVersion](#SystemOperatingSystemgetVersion) |  |
| `~`  | [new](#SystemOperatingSystemnew) |  |


# Constants

* [System.OS](#SystemOS)

# Descriptions

## System.OS

`System.OperatingSystem ()`

Global operating system instance

## System.OSType.linux

`0`



## System.OSType.mac_os

`2`



## System.OSType.windows

`1`



## System.OperatingSystem.g_lib

`lib ('libmint-system')`



## System.OperatingSystem.getType

`def (self)`



## System.OperatingSystem.getVersion

`def (self)`



## System.OperatingSystem.new

`none`



