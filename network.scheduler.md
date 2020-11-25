# Module

`load network.scheduler`



# Packages

* [[Network|Package Network]]

# Enums

## Network.Scheduler.PollEvent



| Constant | Value | Description |
|----------|-------|-------------|
| [accept](#Network.Scheduler.PollEvent.accept) | `0x0004` |  |
| [close](#Network.Scheduler.PollEvent.close) | `0x0010` |  |
| [read](#Network.Scheduler.PollEvent.read) | `0x0001` |  |


# Classes

## Network.Scheduler



| Modifiers | Member |
|-----------|--------|
|  | [PollDescriptor](#Network.Scheduler.PollDescriptor) |
|  | [PollEvent](#Network.Scheduler.PollEvent) |
| `-`  | [channels](#Network.Scheduler.channels) |
| `-` `@`  | [g_instance](#Network.Scheduler.g_instance) |
| `-` `@`  | [g_lib](#Network.Scheduler.g_lib) |
|  | [instance](#Network.Scheduler.instance) |
|  | [new](#Network.Scheduler.new) |
|  | [poll](#Network.Scheduler.poll) |
|  | [remove](#Network.Scheduler.remove) |
|  | [startSynchronizationLoop](#Network.Scheduler.startSynchronizationLoop) |
|  | [stopSynchronizationLoop](#Network.Scheduler.stopSynchronizationLoop) |
|  | [synchronizationLoop](#Network.Scheduler.synchronizationLoop) |
|  | [synchronize](#Network.Scheduler.synchronize) |
| `-`  | [thread](#Network.Scheduler.thread) |
|  | [watch](#Network.Scheduler.watch) |

## Network.Scheduler.PollDescriptor



| Modifiers | Member |
|-----------|--------|
| `-` `@`  | [g_lib](#Network.Scheduler.PollDescriptor.g_lib) |
|  | [getEvents](#Network.Scheduler.PollDescriptor.getEvents) |
|  | [getHandle](#Network.Scheduler.PollDescriptor.getHandle) |
|  | [new](#Network.Scheduler.PollDescriptor.new) |
|  | [poll](#Network.Scheduler.PollDescriptor.poll) |


# Descriptions

## Network.Scheduler.PollDescriptor.g_lib

`lib ('libmint-network')`



## Network.Scheduler.PollDescriptor.getEvents

`def (self)`



## Network.Scheduler.PollDescriptor.getHandle

`def (self)`



## Network.Scheduler.PollDescriptor.new

`def (self, endpoint, events)`



## Network.Scheduler.PollDescriptor.poll

`def (self, timeout = 500)`



## Network.Scheduler.PollEvent.accept

`0x0004`



## Network.Scheduler.PollEvent.close

`0x0010`



## Network.Scheduler.PollEvent.read

`0x0001`



## Network.Scheduler.channels

`{ }`



## Network.Scheduler.g_instance

`none`



## Network.Scheduler.g_lib

`lib ('libmint-network')`



## Network.Scheduler.instance

`def ()`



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



