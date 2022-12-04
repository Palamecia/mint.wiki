# Module `system.timer`

## Description

`load system.timer`

This module provides the [System.Timer](system.timer#SystemTimer) class which provides an awaitable timer
implementation.

## Packages

* [[System|Package System]]

## Enums

### System.Timer.ClockType

This enum describe the clock precision.

| Constant | Value | Description |
|----------|-------|-------------|
| [Monotonic](#SystemTimerClockTypeMonotonic) | `0` |  |

## Classes

### System.AsyncTimer

This class provides asynchronous waits using the runtime scheduler.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `class` | [WaitOperation](#SystemAsyncTimerWaitOperation) |  |
| `const`  | [new](#SystemAsyncTimernew) |  |
|  | [wait](#SystemAsyncTimerwait) | Wait asynchronously for `delay` milliseconds.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [g_lib](#SystemAsyncTimerg_lib) |  |
| `final`  | [scheduler](#SystemAsyncTimerscheduler) |  |
| `final`  | [timer](#SystemAsyncTimertimer) |  |


### System.AsyncTimer.WaitOperation

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#SystemAsyncTimerWaitOperationcheck) |  |
| `const`  | [new](#SystemAsyncTimerWaitOperationnew) |  |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#SystemAsyncTimerWaitOperationsetup) |  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [timer](#SystemAsyncTimerWaitOperationtimer) |  |


### System.Timer

This class provides an awaitable timer implementation that trigger an event
when the timer timeout.

The timer's clock can be adjusted by using a value of the
[System.Timer.ClockType](system.timer#SystemTimerClockType) enum.

> This type is not copyable

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `enum` | [ClockType](#SystemTimerClockType) | This enum describe the clock precision.  |
| `const`  | [clear](#SystemTimerclear) | Resets the timeout event.  |
| `const`  | [getDelay](#SystemTimergetDelay) | Returns the timer delay in milliseconds as a number.  |
| `const`  | [getHandle](#SystemTimergetHandle) | Returns the handle used by `System.Timer.System.Poller`.  |
| `const`  | [getPeriod](#SystemTimergetPeriod) | Returns the timer period in milliseconds as a number.  |
| `const`  | [getPollEvent](#SystemTimergetPollEvent) | Returns the event's poll event as an instance of `mint::poll_event_t*`.  |
| `const`  | [isPeriodic](#SystemTimerisPeriodic) | Returns `true` if the timer is periodic; otherwise returns `false`.  |
| `const`  | [isRunning](#SystemTimerisRunning) | Returns `true` if the timer is running; otherwise returns `false`.  |
| `const`  | [new](#SystemTimernew) | Creates a new timer. The created timer is not started. The `clockType` can be a... |
| `const`  | [reset](#SystemTimerreset) | Reset the internal event state  |
| `const`  | [restart](#SystemTimerrestart) | Restarts the timer with the same timeout delay than the previous call to `Syst`... |
| `const`  | [start](#SystemTimerstart) | Starts or restarts a timer that will timeout after a delay of `delay` milliseco... |
| `const`  | [stop](#SystemTimerstop) | Stops the timer.  |
| `const`  | [wait](#SystemTimerwait) | Waits until the timer timeout. If `timeout` is given, the wait stop after `timeout`... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [clone](#SystemTimerclone) | Disable object copy.  |
| `final`  | [d_ptr](#SystemTimerd_ptr) | Object data.  |
| `final`  | [delay](#SystemTimerdelay) | Internal timer delay.  |
| `@` `const`  | [g_lib](#SystemTimerg_lib) | Global library handle.  |
| `final`  | [period](#SystemTimerperiod) | Internal timer period.  |



## Descriptions

### System.AsyncTimer.WaitOperation.check

`def (self, result)`

### System.AsyncTimer.WaitOperation.new

`def (self, timer)`

### System.AsyncTimer.WaitOperation.setup

`def (self, scheduler)`

### System.AsyncTimer.WaitOperation.timer

`null`

### System.AsyncTimer.g_lib

`lib ('libmint-system')`

### System.AsyncTimer.new

`def (self, scheduler, clockType = System.Timer.ClockType.Monotonic)`

### System.AsyncTimer.scheduler

`null`

### System.AsyncTimer.timer

`null`

### System.AsyncTimer.wait

`def (self, delay)`

Wait asynchronously for `delay` milliseconds.

### System.Timer.ClockType.Monotonic

`0`

### System.Timer.clear

`def (self)`

Resets the timeout event.

### System.Timer.clone

`none`

Disable object copy.

### System.Timer.d_ptr

`null`

Object data.

### System.Timer.delay

`none`

Internal timer delay.

### System.Timer.g_lib

`lib ('libmint-system')`

Global library handle.

### System.Timer.getDelay

`def (const self)`

Returns the timer delay in milliseconds as a number.

### System.Timer.getHandle

`def (const self)`

Returns the handle used by [System.Poller](system.poller#SystemPoller).

### System.Timer.getPeriod

`def (const self)`

Returns the timer period in milliseconds as a number.

### System.Timer.getPollEvent

`def (const self)`

Returns the event's poll event as an instance of `mint::poll_event_t*`.

### System.Timer.isPeriodic

`def (const self)`

Returns `true` if the timer is periodic; otherwise returns `false`.

### System.Timer.isRunning

`def (const self)`

Returns `true` if the timer is running; otherwise returns `false`.

### System.Timer.new

`def (self, clockType = System.Timer.ClockType.Monotonic)`

Creates a new timer. The created timer is not started.

The `clockType` can be a value of [System.Timer.ClockType](system.timer#SystemTimerClockType) that
describe the timer's clock precision.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) if the timer cannot be created.

### System.Timer.period

`none`

Internal timer period.

### System.Timer.reset

`def (self)`

Reset the internal event state

### System.Timer.restart

`def (self)`

Restarts the timer with the same timeout delay than the previous
call to [start](#SystemTimerstart). The timeout event is reset.

Returns `true` if a previous timeout delay can be found; otherwise
`false` is returned and the timer is not started.

### System.Timer.start

`def (self, delay)`

Starts or restarts a timer that will timeout after a delay of `delay` milliseconds.

`def (self, delay, period)`

Starts or restarts a timer that will timeout after a delay of `delay` milliseconds then every `period`
milliseconds.

### System.Timer.stop

`def (self)`

Stops the timer.

### System.Timer.wait

`def (self, timeout = none)`

Waits until the timer timeout. If `timeout` is given, the wait
stop after `timeout` milliseconds if the timer has still not timed
out.

Returns `true` if the timer timed out; otherwise returns `false` if
the wait timed out.

After a call to this method, the event is reset.

