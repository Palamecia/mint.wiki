# Module `system.event`

## Description

`load system.event`

This module provides the [System.Event](system.event#SystemEvent) class which provides a basic event
implementation.

## Packages

* [[System|Package System]]

## Classes

### System.Event

This class provides a basic event implementation that can only be set or reset.

> This type is not copyable

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [clear](#SystemEventclear) | Resets the event.  |
| `const`  | [getHandle](#SystemEventgetHandle) | Returns the handle used by `System.Event.System.Event`.  |
| `const`  | [getPollEvent](#SystemEventgetPollEvent) | Returns the event's poll event as an instance of `mint::poll_event_t*`.  |
| `const`  | [isSet](#SystemEventisSet) | Returns `true` if the event is set; otherwise returns `false`.  |
| `const`  | [new](#SystemEventnew) | Creates a new event. The created event is not set. Raises `System.Event.Except`... |
| `const`  | [reset](#SystemEventreset) | Reset the internal event state  |
| `const`  | [set](#SystemEventset) | Sets the event.  |
| `const`  | [wait](#SystemEventwait) | Waits until the event is set. If `timeout` is given, the wait stop after `timeout`... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [clone](#SystemEventclone) | Disable object copy.  |
| `final`  | [d_ptr](#SystemEventd_ptr) | Object data.  |
| `@` `const`  | [g_lib](#SystemEventg_lib) | Global library handle.  |



## Descriptions

### System.Event.clear

`def (self)`

Resets the event.

### System.Event.clone

`none`

Disable object copy.

### System.Event.d_ptr

`null`

Object data.

### System.Event.g_lib

`lib ('libmint-system')`

Global library handle.

### System.Event.getHandle

`def (const self)`

Returns the handle used by [System.Event](system.event#SystemEvent).

### System.Event.getPollEvent

`def (const self)`

Returns the event's poll event as an instance of `mint::poll_event_t*`.

### System.Event.isSet

`def (const self)`

Returns `true` if the event is set; otherwise returns `false`.

### System.Event.new

`def (self)`

Creates a new event. The created event is not set.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) if no event can be created.

### System.Event.reset

`def (self)`

Reset the internal event state

### System.Event.set

`def (self)`

Sets the event.

### System.Event.wait

`def (self, timeout = none)`

Waits until the event is set. If `timeout` is given, the wait stop after
`timeout` milliseconds if the event is still not set.

Returns `true` if the event is set; otherwise returns `false` if the
wait timed out.

After a call to this method, the event is reset.

