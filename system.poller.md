# Module `system.poller`

## Description

`load system.poller`

This module provides the [System.Poller](system.poller#SystemPoller) class which allows to wait for multiple events at the same time.

## Packages

* [[System|Package System]]

## Classes

### System.Poller

This class provides mechanisms to wait for multiple events.

An instance of [System.Poller](system.poller#SystemPoller) watch a set of events. Severals instances of the class can be created to manage
distinct sets.

The watched event objects must provide a `getHandle` method that return an instance of `mint::handle_t`.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [new](#SystemPollernew) | Creates a new poller object. Raises `System.Poller.Exception.SystemError` if th... |
| `const`  | [poll](#SystemPollerpoll) | Waits until at least one of the watched events is set. If `timeout` is given, t... |
| `const`  | [run](#SystemPollerrun) | Runs a polling loop that calls `System.Poller.poll` until no more event is watc... |
| `const`  | [unwatch](#SystemPollerunwatch) | Removes the `object` from the watcher. Returns `true` if `event` is watched by the ... |
| `const`  | [watch](#SystemPollerwatch) | Adds an `object` to the watcher. The `object` object must provides a `getPollEvent`... |

#### Package members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [eventFromObject](#SystemPollereventFromObject) | Returns the event handle from the given `object`. The `object` must provide a `get`... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `class` | [PollDescriptor](#SystemPollerPollDescriptor) | Internal poll context structure.  |
| `final`  | [d_ptr](#SystemPollerd_ptr) | Object data.  |
| `final`  | [events](#SystemPollerevents) | Internal set of watched event objects.  |
| `@` `const`  | [g_lib](#SystemPollerg_lib) | Global library handle.  |


### System.Poller.PollDescriptor

Internal poll context structure.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
|  | [callback](#SystemPollerPollDescriptorcallback) | Callback to call when the event is triggered.  |
|  | [event](#SystemPollerPollDescriptorevent) | Event handle.  |
| `const`  | [new](#SystemPollerPollDescriptornew) | Creates a new context for the given `object`. Returns `none` if the object has no... |
|  | [object](#SystemPollerPollDescriptorobject) | Event object.  |



## Descriptions

### System.Poller.PollDescriptor.callback

`none`

Callback to call when the event is triggered.

### System.Poller.PollDescriptor.event

`null`

Event handle.

### System.Poller.PollDescriptor.new

`def (self, object)`

Creates a new context for the given `object`.

Returns `none` if the object has no active event handle.

### System.Poller.PollDescriptor.object

`null`

Event object.

### System.Poller.d_ptr

`null`

Object data.

### System.Poller.eventFromObject

`def (object)`

Returns the event handle from the given `object`. The `object` must provide a `getHandle` method. If the `object`
provides a `getPollEvent` method, it is called to get the event handle.

### System.Poller.events

`{}`

Internal set of watched event objects.

### System.Poller.g_lib

`lib ('libmint-system')`

Global library handle.

### System.Poller.new

`def (self)`

Creates a new poller object.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) if the poller cannot be created.

### System.Poller.poll

`def (self, timeout = none)`

Waits until at least one of the watched events is set. If `timeout` is given, the wait stop after `timeout`
milliseconds if no event is set. The callback of each set event is called.

Returns `true` if at least one event is set; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Poller.run

`def (self, timeout = 500)`

Runs a polling loop that calls [poll](#SystemPollerpoll) until no more event is watched. The `timeout` parameter is
forwarded to the called method.

### System.Poller.unwatch

`def (self, object)`

Removes the `object` from the watcher. Returns `true` if `event` is watched by the watcher; otherwise returns
`false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Poller.watch

`def (self, object, callback)`

Adds an `object` to the watcher. The `object` object must provides a `getPollEvent` or `getHandle` method.
When the event associated to `object` is triggered, `callback` will ba called by [poll](#SystemPollerpoll). Returns `true`
if `object` is successfully watched; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

