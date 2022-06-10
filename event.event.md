# Module

`load event.event`


This module provides the [[Event.Event|event.event#EventEvent]] class which provides a basic event
implementation.


# Packages

* [[Event|Package Event]]

# Classes

## Event.Event


This class provides a basic event implementation that can only be setted
or reseted.

> This type is not copyable


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [clear](#EventEventclear) | Resets the event.  |
| `+` `const`  | [delete](#EventEventdelete) | Cleans up the event instance.  |
| `-`  | [event_handle](#EventEventevent_handle) | Internal handle. |
| `-` `@`  | [g_lib](#EventEventg_lib) | Global library handle. |
| `+` `const`  | [getHandle](#EventEventgetHandle) | Returns the handle used by Event.Watcher.  |
| `+` `const`  | [isSet](#EventEventisSet) | Returns `true` if the event is set; otherwise returns `false` .  |
| `+` `const`  | [new](#EventEventnew) | Creates a new event. The created event is not setted. If no event can be crea... |
| `+` `const`  | [reset](#EventEventreset) | Reset the internal event state  |
| `+` `const`  | [set](#EventEventset) | Sets the event.  |
| `+` `const`  | [wait](#EventEventwait) | Waits until the event is set. If `timeout` is given, the wait stop after `ti`... |


# Descriptions

## Event.Event.clear

`def (self)`


Resets the event.


## Event.Event.delete

`def (self)`


Cleans up the event instance.


## Event.Event.event_handle

`none`

Internal handle.

## Event.Event.g_lib

`lib ('libmint-event')`

Global library handle.

## Event.Event.getHandle

`def (const self)`


Returns the handle used by [[Event.Watcher|event.watcher#EventWatcher]].


## Event.Event.isSet

`def (const self)`


Returns `true` if the event is set; otherwise returns `false` .


## Event.Event.new

`def (self)`


Creates a new event. The created event is not setted.

If no event can be created, `none` is returned.


## Event.Event.reset

`def (self)`


Reset the internal event state


## Event.Event.set

`def (self)`


Sets the event.


## Event.Event.wait

`def (self, timeout = none)`


Waits until the event is set. If `timeout` is given, the wait stop after
`timeout` milliseconds if the event is still not set.

Returns `true` if the event is set; otherwise returns `false` if the
wait timed out.

After a call to this method, the event is reseted.


