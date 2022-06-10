# Module

`load network.channel`



# Packages

* [[Network|Package Network]]

# Classes

## Network.Channel



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-` `class` | [DataQueue](#NetworkChannelDataQueue) |  |
| `+`  | [close](#NetworkChannelclose) |  |
| `+`  | [connect](#NetworkChannelconnect) |  |
| `-`  | [endpoint](#NetworkChannelendpoint) |  |
| `+`  | [getEndpoint](#NetworkChannelgetEndpoint) |  |
| `+`  | [getEvents](#NetworkChannelgetEvents) |  |
| `+`  | [getSocket](#NetworkChannelgetSocket) |  |
| `+`  | [getStatus](#NetworkChannelgetStatus) |  |
| `+`  | [isNonBlocking](#NetworkChannelisNonBlocking) |  |
| `+`  | [listen](#NetworkChannellisten) |  |
| `+`  | [new](#NetworkChannelnew) |  |
| `+`  | [notifyClosed](#NetworkChannelnotifyClosed) |  |
| `+`  | [notifyConnexion](#NetworkChannelnotifyConnexion) |  |
| `+`  | [notifyError](#NetworkChannelnotifyError) |  |
| `+`  | [notifyReadable](#NetworkChannelnotifyReadable) |  |
| `+`  | [notifyStatusChanged](#NetworkChannelnotifyStatusChanged) |  |
| `+`  | [notifyWritable](#NetworkChannelnotifyWritable) |  |
| `+`  | [onClose](#NetworkChannelonClose) |  |
| `+`  | [onDataReceived](#NetworkChannelonDataReceived) |  |
| `+`  | [onError](#NetworkChannelonError) |  |
| `+`  | [onStatusChanged](#NetworkChannelonStatusChanged) |  |
| `+`  | [read](#NetworkChannelread) |  |
| `-`  | [reply](#NetworkChannelreply) |  |
| `-`  | [request](#NetworkChannelrequest) |  |
| `+`  | [setNonBlocking](#NetworkChannelsetNonBlocking) |  |
| `+`  | [unwatch](#NetworkChannelunwatch) |  |
| `+`  | [watch](#NetworkChannelwatch) |  |
| `+`  | [write](#NetworkChannelwrite) |  |

## Network.Channel.DataQueue



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [isEmpty](#NetworkChannelDataQueueisEmpty) |  |
| `-`  | [mutex](#NetworkChannelDataQueuemutex) |  |
| `+`  | [new](#NetworkChannelDataQueuenew) |  |
| `+`  | [pop](#NetworkChannelDataQueuepop) |  |
| `+`  | [push](#NetworkChannelDataQueuepush) |  |
| `+`  | [read](#NetworkChannelDataQueueread) |  |
| `+`  | [remove](#NetworkChannelDataQueueremove) |  |
| `-`  | [serializer](#NetworkChannelDataQueueserializer) |  |
| `+`  | [write](#NetworkChannelDataQueuewrite) |  |


# Descriptions

## Network.Channel.DataQueue.isEmpty

`def (const self)`



## Network.Channel.DataQueue.mutex

`null`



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



## Network.Channel.getEndpoint

`def (const self)`



## Network.Channel.getEvents

`def (const self)`



## Network.Channel.getSocket

`def (const self)`



## Network.Channel.getStatus

`def (const self)`



## Network.Channel.isNonBlocking

`def (const self)`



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



## Network.Channel.notifyStatusChanged

`def (self, % status)`



## Network.Channel.notifyWritable

`def (self)`



## Network.Channel.onClose

`none`



## Network.Channel.onDataReceived

`none`



## Network.Channel.onError

`none`



## Network.Channel.onStatusChanged

`none`



## Network.Channel.read

`def (self)`



## Network.Channel.reply

`null`



## Network.Channel.request

`null`



## Network.Channel.setNonBlocking

`def (self, enabled)`



## Network.Channel.unwatch

`def (self)`



## Network.Channel.watch

`def (self)`



## Network.Channel.write

`def (self, data)`



