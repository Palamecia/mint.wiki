# Module

`load network.scheduler`


This module provides the [Network.Scheduler](network.scheduler#NetworkScheduler) class which manages synchronization
between the network devices.


# Packages

* [[Network|Package Network]]

# Enums

## Network.Scheduler.PollEvent


This enum describe the events that can be watched on a specific channel.


| Constant | Value | Description |
|----------|-------|-------------|
| [Accept](#NetworkSchedulerPollEventAccept) | `0x0004` | This event is set when a new connection is detected. |
| [Close](#NetworkSchedulerPollEventClose) | `0x0010` | This event is set when the connection is closed by the peer. |
| [Error](#NetworkSchedulerPollEventError) | `0x0008` | This event is set when an error is detected. |
| [Read](#NetworkSchedulerPollEventRead) | `0x0001` | This event is set when the endpoint has some waiting data to read. |
| [Write](#NetworkSchedulerPollEventWrite) | `0x0002` | This event is set when the data can be sent to the endpoint. |


# Classes

## Network.Scheduler


This class manages synchronization between the network devices.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `class` | [PollDescriptor](#NetworkSchedulerPollDescriptor) | This class describe the polling state of a specific channel.  |
| `+` `enum` | [PollEvent](#NetworkSchedulerPollEvent) | This enum describe the events that can be watched on a specific channel.  |
| `-`  | [channels](#NetworkSchedulerchannels) | Internal channels context. |
| `-` `@`  | [g_instance](#NetworkSchedulerg_instance) | Global object instance. |
| `-` `@`  | [g_lib](#NetworkSchedulerg_lib) | Global library handle. |
| `+` `@` `const`  | [instance](#NetworkSchedulerinstance) | Returns the global instance of Network.Scheduler.  |
| `-`  | [loopRunning](#NetworkSchedulerloopRunning) | Internal synchronization loop state. |
| `-`  | [mutex](#NetworkSchedulermutex) | Internal channel access mutex. |
| `~` `const`  | [new](#NetworkSchedulernew) | Internal constructor. |
| `+` `@` `const`  | [poll](#NetworkSchedulerpoll) | Waits until the activation of a requested event of a channel from `fdset` or ... |
| `+` `const`  | [remove](#NetworkSchedulerremove) | Removes the `channel` from the scheduler. Returns `true` if `channel` is watc... |
| `+` `const`  | [run](#NetworkSchedulerrun) | Ruuns the synchronization loop synchronously. This loop calls synchronize for... |
| `+` `const`  | [startSynchronizationLoop](#NetworkSchedulerstartSynchronizationLoop) | Starts the synchronization loop in a separate thread. This loop calls synchro... |
| `+` `const`  | [stopSynchronizationLoop](#NetworkSchedulerstopSynchronizationLoop) | Stops the synchronization loop thread.  |
| `#` `const`  | [synchronizationLoop](#NetworkSchedulersynchronizationLoop) | Runs the synchronization loop. This loop calls synchronize forever until stop... |
| `+` `const`  | [synchronize](#NetworkSchedulersynchronize) | Waits until the activation of a requested event of a watched channel or until... |
| `-`  | [thread](#NetworkSchedulerthread) | Internal synchronization thead handle. |
| `+` `const`  | [watch](#NetworkSchedulerwatch) | Adds a `channel` to the scheduler. The `channel` object must provides the `g`... |

## Network.Scheduler.PollDescriptor


This class describe the polling state of a specific channel.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-` `@`  | [g_lib](#NetworkSchedulerPollDescriptorg_lib) | Global library handle. |
| `+` `const`  | [getEvents](#NetworkSchedulerPollDescriptorgetEvents) | Returns the events activated on the channel as a mask of value from the Netwo... |
| `+` `const`  | [getHandle](#NetworkSchedulerPollDescriptorgetHandle) | Returns the handle of the channel used by Network.Scheduler.  |
| `+` `const`  | [getRequestedEvents](#NetworkSchedulerPollDescriptorgetRequestedEvents) | Returns the events requested on the channel as a mask of value from the Netwo... |
| `-`  | [handle](#NetworkSchedulerPollDescriptorhandle) | Internal channel handle. |
| `+` `const`  | [new](#NetworkSchedulerPollDescriptornew) | Creates a new context for the channel given by `channel` . The `channel` obje... |
| `+` `const`  | [poll](#NetworkSchedulerPollDescriptorpoll) | Waits until the activation of a requested event of the channel or until `tim`... |
| `+` `const`  | [setRequestedEvents](#NetworkSchedulerPollDescriptorsetRequestedEvents) | Sets requested events to `events` on the channel. The `events` parameter must... |


# Descriptions

## Network.Scheduler.PollDescriptor.g_lib

`lib ('libmint-network')`

Global library handle.

## Network.Scheduler.PollDescriptor.getEvents

`def (const self)`


Returns the events activated on the channel as a mask of value from
the [Network.Scheduler.PollEvent](network.scheduler#NetworkSchedulerPollEvent) enum.

Only events passed to [setRequestedEvents](#NetworkSchedulerPollDescriptorsetRequestedEvents) can be activated.


## Network.Scheduler.PollDescriptor.getHandle

`def (const self)`


Returns the handle of the channel used by [Network.Scheduler](network.scheduler#NetworkScheduler).


## Network.Scheduler.PollDescriptor.getRequestedEvents

`def (const self)`


Returns the events requested on the channel as a mask of value from
the [Network.Scheduler.PollEvent](network.scheduler#NetworkSchedulerPollEvent) enum.


## Network.Scheduler.PollDescriptor.handle

`none`

Internal channel handle.

## Network.Scheduler.PollDescriptor.new

`def (self, channel)`


Creates a new context for the channel given by `channel` . The
`channel` object must provide a `getSocket` method returning the
socket as a number.


## Network.Scheduler.PollDescriptor.poll

`def (self, timeout = 500)`


Waits until the activation of a requested event of the channel or
until `timeout` milliseconds if no event become activated during
this period.

Returns `true` if an event was activated; otherwise returns `false` .

After a call to this method, the value returned by [getEvents](#NetworkSchedulerPollDescriptorgetEvents)
is updated.


## Network.Scheduler.PollDescriptor.setRequestedEvents

`def (self, events)`


Sets requested events to `events` on the channel. The `events`
parameter must be a mask of values from the [Network.Scheduler.PollEvent](network.scheduler#NetworkSchedulerPollEvent)
enum.


## Network.Scheduler.PollEvent.Accept

`0x0004`

This event is set when a new connection is detected.

## Network.Scheduler.PollEvent.Close

`0x0010`

This event is set when the connection is closed by the peer.

## Network.Scheduler.PollEvent.Error

`0x0008`

This event is set when an error is detected.

## Network.Scheduler.PollEvent.Read

`0x0001`

This event is set when the endpoint has some waiting data to read.

## Network.Scheduler.PollEvent.Write

`0x0002`

This event is set when the data can be sent to the endpoint.

## Network.Scheduler.channels

`{}`

Internal channels context.

## Network.Scheduler.g_instance

`none`

Global object instance.

## Network.Scheduler.g_lib

`lib ('libmint-network')`

Global library handle.

## Network.Scheduler.instance

`def ()`


Returns the global instance of [Network.Scheduler](network.scheduler#NetworkScheduler).


## Network.Scheduler.loopRunning

`false`

Internal synchronization loop state.

## Network.Scheduler.mutex

`null`

Internal channel access mutex.

## Network.Scheduler.new

`def (self)`

Internal constructor.

## Network.Scheduler.poll

`def (fdset, timeout)`


Waits until the activation of a requested event of a channel from
`fdset` or until `timeout` milliseconds if no event become activated
during this period. The `fdset` parameter must be an array of
[Network.Scheduler.PollDescriptor](network.scheduler#NetworkSchedulerPollDescriptor).

Returns `true` if an event was activated; otherwise returns `false` .

After a call to this method, the values returned by
[Network.Scheduler.PollDescriptor.getEvents](network.scheduler#NetworkSchedulerPollDescriptorgetEvents) are updated.


## Network.Scheduler.remove

`def (self, channel)`


Removes the `channel` from the scheduler. Returns `true` if `channel`
is watched by the scheduler; otherwise returns `false` .


## Network.Scheduler.run

`def (self)`


Ruuns the synchronization loop synchronously. This loop calls
[synchronize](#NetworkSchedulersynchronize) forever until no more channel is watched.


## Network.Scheduler.startSynchronizationLoop

`def (self)`


Starts the synchronization loop in a separate thread. This loop calls
[synchronize](#NetworkSchedulersynchronize) forever until [stopSynchronizationLoop](#NetworkSchedulerstopSynchronizationLoop) is
called.


## Network.Scheduler.stopSynchronizationLoop

`def (self)`


Stops the synchronization loop thread.


## Network.Scheduler.synchronizationLoop

`def (self)`


Runs the synchronization loop. This loop calls [synchronize](#NetworkSchedulersynchronize)
forever until [stopSynchronizationLoop](#NetworkSchedulerstopSynchronizationLoop) is called.


## Network.Scheduler.synchronize

`def (self, timeout = 500)`


Waits until the activation of a requested event of a watched channel
or until `timeout` milliseconds if no event become activated during
this period. The watched events on a channel are selected using the
[Network.Channel.getEvents](network.channel#NetworkChannelgetEvents) method. Any activated event on a channel
will then be notified to the channel using the corresponding method :

| Event | Channel method |
| ----- | -------------- |
| [Network.Scheduler.PollEvent.Read](network.scheduler#NetworkSchedulerPollEventRead) | [Network.Channel.notifyReadable](network.channel#NetworkChannelnotifyReadable) |
| [Network.Scheduler.PollEvent.Write](network.scheduler#NetworkSchedulerPollEventWrite) | [Network.Channel.notifyWritable](network.channel#NetworkChannelnotifyWritable) |
| [Network.Scheduler.PollEvent.Accept](network.scheduler#NetworkSchedulerPollEventAccept) | [Network.Channel.notifyConnexion](network.channel#NetworkChannelnotifyConnexion) |
| [Network.Scheduler.PollEvent.Error](network.scheduler#NetworkSchedulerPollEventError) | [Network.Channel.notifyError](network.channel#NetworkChannelnotifyError) |
| [Network.Scheduler.PollEvent.Close](network.scheduler#NetworkSchedulerPollEventClose) | [Network.Channel.notifyClosed](network.channel#NetworkChannelnotifyClosed) |

Returns `true` if an event was activated; otherwise returns `false` .

After a call to this method, the values returned by
[Network.Scheduler.PollDescriptor.getEvents](network.scheduler#NetworkSchedulerPollDescriptorgetEvents) are updated.


## Network.Scheduler.thread

`null`

Internal synchronization thead handle.

## Network.Scheduler.watch

`def (self, channel)`


Adds a `channel` to the scheduler. The `channel` object must provides the
`getHandle` method. The same interface than [Network.Channel](network.channel#NetworkChannel) is also
expected to automaticaly update the object on events.


