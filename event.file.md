# Module

`load event.file`


This module provides the [[Event.File|event.file#EventFile]] class which provides a waitable file
implementation.


# Packages

* [[Event|Package Event]]

# Enums

## Event.File.Change


This enum describes the differents modifications that can be watched
on a file.


| Constant | Value | Description |
|----------|-------|-------------|
| [Attributes](#EventFileChangeAttributes) | `2` | The attributes of the file has changed |
| [Data](#EventFileChangeData) | `1` | The content of the file has changed |
| [Name](#EventFileChangeName) | `0` | The file name has changed |


# Classes

## Event.File


This class provides a waitable file implementation that trigger an event
when the file is modified.

This class only provides basic file mecanisme as write and read raw data.
To perform extanded operations on files, use [[System.File|system.file#SystemFile]].

> This type is not copyable


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `enum` | [Change](#EventFileChange) | This enum describes the differents modifications that can be watched on a file.  |
| `+` `const`  | [delete](#EventFiledelete) | Cleans up the file instance.  |
| `-`  | [event_handle](#EventFileevent_handle) | Internal handle. |
| `-`  | [file_handle](#EventFilefile_handle) | Internal file access handle. |
| `-` `@`  | [g_lib](#EventFileg_lib) | Global library handle. |
| `+` `const`  | [getHandle](#EventFilegetHandle) | Returns the handle used by Event.Watcher.  |
| `+` `const`  | [new](#EventFilenew) | Creates a new file. The file is automaticaly opened. The `path` parameter mus... |
| `+` `const`  | [read](#EventFileread) | Returns the data contained in the file from the current position to the end o... |
| `+` `const`  | [reset](#EventFilereset) | Reset the internal event state  |
| `+` `const`  | [wait](#EventFilewait) | Waits until the file is modified. If `timeout` is given, the wait stop after ... |
| `+` `const`  | [write](#EventFilewrite) | Writes the `data` in the file at the current position. This method moves the ... |


# Descriptions

## Event.File.Change.Attributes

`2`

The attributes of the file has changed

## Event.File.Change.Data

`1`

The content of the file has changed

## Event.File.Change.Name

`0`

The file name has changed

## Event.File.delete

`def (self)`


Cleans up the file instance.


## Event.File.event_handle

`none`

Internal handle.

## Event.File.file_handle

`none`

Internal file access handle.

## Event.File.g_lib

`lib ('libmint-event')`

Global library handle.

## Event.File.getHandle

`def (const self)`


Returns the handle used by [[Event.Watcher|event.watcher#EventWatcher]].


## Event.File.new

`def (self, path, mode, flags = File.Change.Data)`


Creates a new file. The file is automaticaly opened.

The `path` parameter must be a string containing the path to the file
to open.

The `mode` parameter must be a string containing one or more flag
character describing how to open the file. The following flag
characters are supported :
| Flag | Description |
|------|-------------|
| `r` | The openned file is readable. |
| `w` | The openned file is writeable. If the file exists, it will be truncated. |
| `a` | The openned file is writeable. If the file exists, data will be appended at the end of the file. |
| `+` | If the file is readable, write operations are also available. If the file is writable, read operations are also available. |

The `flags` parameter must be a combination of values from the
[[Event.File.Change|event.file#EventFileChange]] enum and describes the watched events types.

If no file can be openned at the given `path` with the given `mode` ,
`none` is returned.


## Event.File.read

`def (self)`


Returns the data contained in the file from the current position to
the end of the file. This method moves the current position to the
end of the file.

The file's data is contained in an instance of [[DataStream|serializer.datastream#DataStream]].


## Event.File.reset

`def (self)`


Reset the internal event state


## Event.File.wait

`def (self, timeout = none)`


Waits until the file is modified. If `timeout` is given, the wait
stop after `timeout` milliseconds if the file is still not modified.

Returns `true` if the file is modified; otherwise returns `false` if
the wait timed out.

After a call to this method, the event is reseted.


## Event.File.write

`def (self, data)`


Writes the `data` in the file at the current position. This method
moves the current position to the end of the `data` .


