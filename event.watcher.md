# Module

`load event.watcher`


This module provides the [[Event.Watcher|event.watcher#EventWatcher]] class which is the main class of the
[[Event|event#Event]] package.


# Packages

* [[Event|Package Event]]

# Classes

## Event.Watcher


This class is the main class of the [[Event|event#Event]] package. It provides
mechanismes to schedule multiple events.

An instance of [[Event.Watcher|event.watcher#EventWatcher]] schedule a set of events. Severals
instances of the class can be created to manage distinct sets.

The scheduled event objects must provide a `getHandle` method that return
an instance of handle created by the C++ function `mint::create_handle` .


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-` `class` | [PollDescriptor](#EventWatcherPollDescriptor) | Internal poll context structure. |
| `-`  | [events](#EventWatcherevents) | Internal set of watched event objects. |
| `-` `@`  | [g_lib](#EventWatcherg_lib) | Global library handle. |
| `+` `const`  | [new](#EventWatchernew) | Creates a new watcher. The created watcher is empty.  |
| `+` `const`  | [poll](#EventWatcherpoll) | Waits until at least one of the watched events is set. If `timeout` is given,... |
| `+` `const`  | [remove](#EventWatcherremove) | Removes the `event` from the watcher. Returns `true` if `event` is watched by... |
| `+` `const`  | [watch](#EventWatcherwatch) | Adds an `event` to the watcher. The `event` object must provides the `getHan`... |

## Event.Watcher.PollDescriptor

Internal poll context structure.

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [activated](#EventWatcherPollDescriptoractivated) | Activation state. |
| `+`  | [event](#EventWatcherPollDescriptorevent) | Event object. |
| `+`  | [handle](#EventWatcherPollDescriptorhandle) | Event handle. |
| `+` `const`  | [new](#EventWatcherPollDescriptornew) | Creates a new context for the given `event` object. |


# Descriptions

## Event.Watcher.PollDescriptor.activated

`false`

Activation state.

## Event.Watcher.PollDescriptor.event

`none`

Event object.

## Event.Watcher.PollDescriptor.handle

`none`

Event handle.

## Event.Watcher.PollDescriptor.new

`def (self, event)`

Creates a new context for the given `event` object.

## Event.Watcher.events

`null`

Internal set of watched event objects.

## Event.Watcher.g_lib

`lib ('libmint-event')`

Global library handle.

## Event.Watcher.new

`def (self)`


Creates a new watcher. The created watcher is empty.


## Event.Watcher.poll

`def (self, timeout = none)`


Waits until at least one of the watched events is set. If `timeout`
is given, the wait stop after `timeout` milliseconds if no event is
set.

Returns an `iterator` on each setted events. If no event is set, the
iterator has no element.

After a call to this method, the events must be manually reseted.
The `reset` method of the event can be called to ignore the event.


## Event.Watcher.remove

`def (self, event)`


Removes the `event` from the watcher. Returns `true` if `event` is
watched by the watcher; otherwise returns `false` .


## Event.Watcher.watch

`def (self, event)`


Adds an `event` to the watcher. The `event` object must provides the
`getHandle` method.


