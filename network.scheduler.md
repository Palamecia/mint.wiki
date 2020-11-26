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
| [read](#NetworkSchedulerPollEventread) | `0x0001` |  |


# Classes

## Network.Scheduler



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [PollDescriptor](#NetworkSchedulerPollDescriptor) |  |
| `+`  | [PollEvent](#NetworkSchedulerPollEvent) |  |
| `-`  | [channels](#NetworkSchedulerchannels) |  |
| `-` `@`  | [g_instance](#NetworkSchedulerg_instance) |  |
| `-` `@`  | [g_lib](#NetworkSchedulerg_lib) |  |
| `+` `@`  | [instance](#NetworkSchedulerinstance) |  |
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
| `+`  | [new](#NetworkSchedulerPollDescriptornew) |  |
| `+`  | [poll](#NetworkSchedulerPollDescriptorpoll) |  |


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



