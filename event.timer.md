# Module

`load event.timer`


This module provides the [[Event.Timer|event.timer#EventTimer]] class which provides a waitable timer
implementation.


# Packages

* [[Event|Package Event]]

# Enums

## Event.Timer.ClockType


This enum describe the clock precision.


| Constant | Value | Description |
|----------|-------|-------------|
| [Monotonic](#EventTimerClockTypeMonotonic) | `0` |  |


# Classes

## Event.Timer


This class provides a waitable timer implementation that trigger an event
when the timer timeout.

The timer's clock can be adjusted by using a value of the
[[Event.Timer.ClockType|event.timer#EventTimerClockType]] enum.

> This type is not copyable


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `enum` | [ClockType](#EventTimerClockType) | This enum describe the clock precision.  |
| `+` `const`  | [clear](#EventTimerclear) | Resets the timout event.  |
| `+` `const`  | [delete](#EventTimerdelete) | Cleans up the timer instance.  |
| `-`  | [duration](#EventTimerduration) | Internal timer duration. |
| `-`  | [event_handle](#EventTimerevent_handle) | Internal handle. |
| `-` `@`  | [g_lib](#EventTimerg_lib) | Global library handle. |
| `+` `const`  | [getHandle](#EventTimergetHandle) | Returns the handle used by Event.Watcher.  |
| `+` `const`  | [isRunning](#EventTimerisRunning) | Returns `true` if the timer is running; otherwise returns `false` .  |
| `+` `const`  | [new](#EventTimernew) | Creates a new timer. The created timer is not started. The `clock_type` can b... |
| `+` `const`  | [reset](#EventTimerreset) | Reset the internal event state  |
| `+` `const`  | [restart](#EventTimerrestart) | Restarts the timer with the same timeout duration than the previous call to s... |
| `+` `const`  | [start](#EventTimerstart) | Starts or restarts the timer with a timeout of duration `duration` millisecon... |
| `+` `const`  | [stop](#EventTimerstop) | Stops the timer.  |
| `+` `const`  | [wait](#EventTimerwait) | Waits until the timer timeout. If `timeout` is given, the wait stop after `t`... |


# Descriptions

## Event.Timer.ClockType.Monotonic

`0`



## Event.Timer.clear

`def (self)`


Resets the timout event.


## Event.Timer.delete

`def (self)`


Cleans up the timer instance.


## Event.Timer.duration

`none`

Internal timer duration.

## Event.Timer.event_handle

`none`

Internal handle.

## Event.Timer.g_lib

`lib ('libmint-event')`

Global library handle.

## Event.Timer.getHandle

`def (const self)`


Returns the handle used by [[Event.Watcher|event.watcher#EventWatcher]].


## Event.Timer.isRunning

`def (const self)`


Returns `true` if the timer is running; otherwise returns `false` .


## Event.Timer.new

`def (self, clock_type = Timer.ClockType.Monotonic)`


Creates a new timer. The created timer is not started.

The `clock_type` can be a value of [[Event.Timer.ClockType|event.timer#EventTimerClockType]] that
describe the timer's clock precision.

If no timer can be created, `none` is returned.


## Event.Timer.reset

`def (self)`


Reset the internal event state


## Event.Timer.restart

`def (self)`


Restarts the timer with the same timeout duration than the previous
call to [start](#EventTimerstart). The timeout event is reseted.

Returns `true` if a previous timeout duration can be found; otherwise
`false` is returned and the timer is not started.


## Event.Timer.start

`def (self, duration)`


Starts or restarts the timer with a timeout of duration `duration`
milliseconds.


## Event.Timer.stop

`def (self)`


Stops the timer.


## Event.Timer.wait

`def (self, timeout = none)`


Waits until the timer timeout. If `timeout` is given, the wait
stop after `timeout` milliseconds if the timer has still not timed
out.

Returns `true` if the timer timed out; otherwise returns `false` if
the wait timed out.

After a call to this method, the event is reseted.


