# Module

`load network.scheduler`



# Packages

* [[Network|Package Network]]

# Enums

## Network.Scheduler.PollEvent



| Constant | Value | Description |
|----------|-------|-------------|
| [accept](#NetworkSchedulerPollEventaccept) | `0x0004` |  |
| [close](#NetworkSchedulerPollEventclose) | `0x0010` |  |
| [error](#NetworkSchedulerPollEventerror) | `0x0008` |  |
| [read](#NetworkSchedulerPollEventread) | `0x0001` |  |
| [write](#NetworkSchedulerPollEventwrite) | `0x0002` |  |


# Classes

## Network.Scheduler



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `class` | [PollDescriptor](#NetworkSchedulerPollDescriptor) |  |
| `+` `enum` | [PollEvent](#NetworkSchedulerPollEvent) |  |
| `-`  | [channels](#NetworkSchedulerchannels) |  |
| `-` `@`  | [g_instance](#NetworkSchedulerg_instance) |  |
| `-` `@`  | [g_lib](#NetworkSchedulerg_lib) |  |
| `+` `@`  | [instance](#NetworkSchedulerinstance) |  |
| `-`  | [loop_running](#NetworkSchedulerloop_running) |  |
| `-`  | [mutex](#NetworkSchedulermutex) |  |
| `~`  | [new](#NetworkSchedulernew) |  |
| `+` `@`  | [poll](#NetworkSchedulerpoll) |  |
| `+`  | [remove](#NetworkSchedulerremove) |  |
| `+`  | [startSynchronizationLoop](#NetworkSchedulerstartSynchronizationLoop) |  |
| `+`  | [stopSynchronizationLoop](#NetworkSchedulerstopSynchronizationLoop) |  |
| `#`  | [synchronizationLoop](#NetworkSchedulersynchronizationLoop) |  |
| `+`  | [synchronize](#NetworkSchedulersynchronize) |  |
| `-`  | [thread](#NetworkSchedulerthread) |  |
| `+`  | [watch](#NetworkSchedulerwatch) |  |

## Network.Scheduler.PollDescriptor



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-` `@`  | [g_lib](#NetworkSchedulerPollDescriptorg_lib) |  |
| `+`  | [getEvents](#NetworkSchedulerPollDescriptorgetEvents) |  |
| `+`  | [getHandle](#NetworkSchedulerPollDescriptorgetHandle) |  |
| `-`  | [handle](#NetworkSchedulerPollDescriptorhandle) |  |
| `+`  | [new](#NetworkSchedulerPollDescriptornew) |  |
| `+`  | [poll](#NetworkSchedulerPollDescriptorpoll) |  |
| `+`  | [setEvents](#NetworkSchedulerPollDescriptorsetEvents) |  |


# Descriptions

## Network.Scheduler.PollDescriptor.g_lib

`lib ('libmint-network')`



## Network.Scheduler.PollDescriptor.getEvents

`def (const self)`



## Network.Scheduler.PollDescriptor.getHandle

`def (const self)`



## Network.Scheduler.PollDescriptor.handle

`none`



## Network.Scheduler.PollDescriptor.new

`def (self, channel)`



## Network.Scheduler.PollDescriptor.poll

`def (self, timeout = 500)`



## Network.Scheduler.PollDescriptor.setEvents

`def (self, events)`



## Network.Scheduler.PollEvent.accept

`0x0004`



## Network.Scheduler.PollEvent.close

`0x0010`



## Network.Scheduler.PollEvent.error

`0x0008`



## Network.Scheduler.PollEvent.read

`0x0001`



## Network.Scheduler.PollEvent.write

`0x0002`



## Network.Scheduler.channels

`{}`



## Network.Scheduler.g_instance

`none`



## Network.Scheduler.g_lib

`lib ('libmint-network')`



## Network.Scheduler.instance

`def ()`



## Network.Scheduler.loop_running

`false`



## Network.Scheduler.mutex

`null`



## Network.Scheduler.new

`def (self)`



## Network.Scheduler.poll

`def (fdset, timeout)`



## Network.Scheduler.remove

`def (self, channel)`



## Network.Scheduler.startSynchronizationLoop

`def (self)`



## Network.Scheduler.stopSynchronizationLoop

`def (self)`



## Network.Scheduler.synchronizationLoop

`def (self)`



## Network.Scheduler.synchronize

`def (self, timeout = 500)`



## Network.Scheduler.thread

`null`



## Network.Scheduler.watch

`def (self, channel)`



