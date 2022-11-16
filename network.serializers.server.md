# Module

`load network.serializers.server`


This module provides the [Network.DataSerializer](network.serializers.data#NetworkDataSerializer) class which implement the
serializer interface to accept incomming connections.


# Packages

* [[Network|Package Network]]

# Classes

## Network.ServerSerializer


This class provides a serializer for incomming connections. It should be
used with instances of [Network.Channel](network.channel#NetworkChannel) opened with [Network.Channel.listen](network.channel#NetworkChannellisten).

On new connection, an end point is created and pushed to a queue. This end
point can be retrieved later by calling [Network.Channel.read](network.channel#NetworkChannelread).


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [appendMessage](#NetworkServerSerializerappendMessage) | Pushes the communication end point described by `endpoint` to the serializer'... |
| `-`  | [connectionQueue](#NetworkServerSerializerconnectionQueue) | Internal pending end point queue. |
| `+` `const`  | [containsMessage](#NetworkServerSerializercontainsMessage) | Returns `true` if the serializer's queue contains at least one pending end po... |
| `+` `const`  | [new](#NetworkServerSerializernew) | Creates a new serializer.  |
| `+` `const`  | [nextMessage](#NetworkServerSerializernextMessage) | Returns the next pending end point in the serializer's queue or `none` if the... |
| `+` `const`  | [read](#NetworkServerSerializerread) | Attempts to get data to send on the end point. Returns `none` .  |
| `+` `const`  | [remove](#NetworkServerSerializerremove) | Attempts to remove data sent on the end point. This method raises an instance... |
| `+` `const`  | [write](#NetworkServerSerializerwrite) | Attempts to append data received from the end point. This method raises an in... |


# Descriptions

## Network.ServerSerializer.appendMessage

`def (self, endpoint)`


Pushes the communication end point described by `endpoint` to the
serializer's queue.


## Network.ServerSerializer.connectionQueue

`null`

Internal pending end point queue.

## Network.ServerSerializer.containsMessage

`def (const self)`


Returns `true` if the serializer's queue contains at least one
pending end point; otherwise returns `false` .


## Network.ServerSerializer.new

`def (self)`


Creates a new serializer.


## Network.ServerSerializer.nextMessage

`def (self)`


Returns the next pending end point in the serializer's queue or `none`
if the queue is empty. The end point is then removed from the queue.


## Network.ServerSerializer.read

`def (self)`


Attempts to get data to send on the end point. Returns `none` .


## Network.ServerSerializer.remove

`def (self, count)`


Attempts to remove data sent on the end point. This method raises an
instance of [InvalidNetworkOperation](exception.network#InvalidNetworkOperation).


## Network.ServerSerializer.write

`def (self, data)`


Attempts to append data received from the end point. This method raises
an instance of [InvalidNetworkOperation](exception.network#InvalidNetworkOperation).


