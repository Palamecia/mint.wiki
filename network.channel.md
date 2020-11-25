# Module

`load network.channel`



# Packages

* [[Network|Package Network]]

# Classes

## Network.Channel



| Modifiers | Member |
|-----------|--------|
|  | [DataQueue](#Network.Channel.DataQueue) |
|  | [close](#Network.Channel.close) |
|  | [connect](#Network.Channel.connect) |
| `-`  | [endpoint](#Network.Channel.endpoint) |
|  | [getDescriptor](#Network.Channel.getDescriptor) |
|  | [getEvents](#Network.Channel.getEvents) |
|  | [getHandle](#Network.Channel.getHandle) |
|  | [getStatus](#Network.Channel.getStatus) |
|  | [isNonBlocking](#Network.Channel.isNonBlocking) |
|  | [listen](#Network.Channel.listen) |
|  | [new](#Network.Channel.new) |
|  | [notifyClosed](#Network.Channel.notifyClosed) |
|  | [notifyConnexion](#Network.Channel.notifyConnexion) |
|  | [notifyError](#Network.Channel.notifyError) |
|  | [notifyReadable](#Network.Channel.notifyReadable) |
|  | [notifyWritable](#Network.Channel.notifyWritable) |
|  | [read](#Network.Channel.read) |
| `-`  | [reply](#Network.Channel.reply) |
|  | [setNonBlocking](#Network.Channel.setNonBlocking) |
|  | [watch](#Network.Channel.watch) |
|  | [write](#Network.Channel.write) |

## Network.Channel.DataQueue



| Modifiers | Member |
|-----------|--------|
|  | [new](#Network.Channel.DataQueue.new) |
|  | [pop](#Network.Channel.DataQueue.pop) |
|  | [push](#Network.Channel.DataQueue.push) |
|  | [read](#Network.Channel.DataQueue.read) |
|  | [remove](#Network.Channel.DataQueue.remove) |
| `-`  | [serializer](#Network.Channel.DataQueue.serializer) |
|  | [write](#Network.Channel.DataQueue.write) |


# Descriptions

## Network.Channel.DataQueue.new

`def (self, _Serializer)`



## Network.Channel.DataQueue.pop

`def (self)`



## Network.Channel.DataQueue.push

`def (self, data)`



## Network.Channel.DataQueue.read

`def (self)`



## Network.Channel.DataQueue.remove

`def (self, count)`



## Network.Channel.DataQueue.serializer

`null`



## Network.Channel.DataQueue.write

`def (self, data)`



## Network.Channel.close

`def (self)`



## Network.Channel.connect

`def (self)`



## Network.Channel.endpoint

`null`



## Network.Channel.getDescriptor

`def (self)`



## Network.Channel.getEvents

`def (self)`



## Network.Channel.getHandle

`def (self)`



## Network.Channel.getStatus

`def (self)`



## Network.Channel.isNonBlocking

`def (self)`



## Network.Channel.listen

`def (self)`



## Network.Channel.new

`def (self, endpoint, _Serializer = TextSerializer)`



## Network.Channel.notifyClosed

`def (self)`



## Network.Channel.notifyConnexion

`def (self)`



## Network.Channel.notifyError

`def (self)`



## Network.Channel.notifyReadable

`def (self)`



## Network.Channel.notifyWritable

`def (self)`



## Network.Channel.read

`def (self)`



## Network.Channel.reply

`null`



## Network.Channel.setNonBlocking

`def (self, enabled)`



## Network.Channel.watch

`def (self)`



## Network.Channel.write

`def (self, data)`



