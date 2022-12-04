# Module `network.serializers.server`

## Description

`load network.serializers.server`

This module provides the [Network.ServerSerializer](network.serializers.server#NetworkServerSerializer) helper used to queue
incoming connections for server-side channel implementations.

## Packages

* [[Network|Package Network]]

## Classes

### Network.AsyncServerSerializer

This class provides a serializer for incoming connections. It should be used with instances of
[Network.EventChannel](network.channel#NetworkEventChannel) opened with [Network.EventChannel.listen](network.channel#NetworkEventChannellisten).

On new connection, an end point is created and pushed to a queue. This end point can be retrieved later by
calling [Network.EventChannel.read](network.channel#NetworkEventChannelread).

Connections are accepted asynchronously.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
|  | [accept](#NetworkAsyncServerSerializeraccept) | Attempts to accept a connection asynchronously on the end point. Returns `true` if... |
| `const`  | [appendMessage](#NetworkAsyncServerSerializerappendMessage) | Pushes the communication end point described by `endpoint` to the serializer's ... |
| `const`  | [containsMessage](#NetworkAsyncServerSerializercontainsMessage) | Returns `true` if the serializer's queue contains at least one pending end poin... |
| `const`  | [isEmpty](#NetworkAsyncServerSerializerisEmpty) | Returns `true` if the serializer's buffer is empty; otherwise returns `false`.  |
| `const`  | [new](#NetworkAsyncServerSerializernew) | Creates a new serializer.  |
| `const`  | [nextMessage](#NetworkAsyncServerSerializernextMessage) | Returns the next pending end point in the serializer's queue or `none` if the q... |
|  | [read](#NetworkAsyncServerSerializerread) | Attempts to read data asynchronously from the end point. This method raises an ... |
|  | [write](#NetworkAsyncServerSerializerwrite) | Attempts to write data asynchronously to the end point. This method raises an ... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [connectionQueue](#NetworkAsyncServerSerializerconnectionQueue) | Internal pending end point queue.  |


### Network.ServerSerializer

This class provides a serializer for incoming connections. It should be used with instances of
[Network.EventChannel](network.channel#NetworkEventChannel) opened with [Network.EventChannel.listen](network.channel#NetworkEventChannellisten).

On new connection, an end point is created and pushed to a queue. This end point can be retrieved later by
calling [Network.EventChannel.read](network.channel#NetworkEventChannelread).

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [accept](#NetworkServerSerializeraccept) | Attempts to accept a connection on the end point. Returns `true` if a new conne... |
| `const`  | [appendMessage](#NetworkServerSerializerappendMessage) | Pushes the communication end point described by `endpoint` to the serializer's ... |
| `const`  | [containsMessage](#NetworkServerSerializercontainsMessage) | Returns `true` if the serializer's queue contains at least one pending end poin... |
| `const`  | [isEmpty](#NetworkServerSerializerisEmpty) | Returns `true` if the serializer's buffer is empty; otherwise returns `false`.  |
| `const`  | [new](#NetworkServerSerializernew) | Creates a new serializer.  |
| `const`  | [nextMessage](#NetworkServerSerializernextMessage) | Returns the next pending end point in the serializer's queue or `none` if the q... |
| `const`  | [read](#NetworkServerSerializerread) | Attempts to read data from the end point. This method raises an instance of `N`... |
| `const`  | [write](#NetworkServerSerializerwrite) | Attempts to write data to the end point. This method raises an instance of `Ne`... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [connectionQueue](#NetworkServerSerializerconnectionQueue) | Internal pending end point queue.  |



## Descriptions

### Network.AsyncServerSerializer.accept

`def (self, endpoint)`

Attempts to accept a connection asynchronously on the end point. Returns `true` if
a new connection was successfully accepted; otherwise returns `false`.

### Network.AsyncServerSerializer.appendMessage

`def (self, endpoint)`

Pushes the communication end point described by `endpoint` to the
serializer's queue.

### Network.AsyncServerSerializer.connectionQueue

`null`

Internal pending end point queue.

### Network.AsyncServerSerializer.containsMessage

`def (const self)`

Returns `true` if the serializer's queue contains at least one
pending end point; otherwise returns `false`.

### Network.AsyncServerSerializer.isEmpty

`def (const self)`

Returns `true` if the serializer's buffer is empty; otherwise
returns `false`.

### Network.AsyncServerSerializer.new

`def (self)`

Creates a new serializer.

### Network.AsyncServerSerializer.nextMessage

`def (self)`

Returns the next pending end point in the serializer's queue or `none`
if the queue is empty. The end point is then removed from the queue.

### Network.AsyncServerSerializer.read

`def (self, endpoint)`

Attempts to read data asynchronously from the end point. This method raises an
instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

### Network.AsyncServerSerializer.write

`def (self, endpoint)`

Attempts to write data asynchronously to the end point. This method raises an
instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

### Network.ServerSerializer.accept

`def (self, endpoint)`

Attempts to accept a connection on the end point. Returns `true` if
a new connection was successfully accepted; otherwise returns `false`.

### Network.ServerSerializer.appendMessage

`def (self, endpoint)`

Pushes the communication end point described by `endpoint` to the
serializer's queue.

### Network.ServerSerializer.connectionQueue

`null`

Internal pending end point queue.

### Network.ServerSerializer.containsMessage

`def (const self)`

Returns `true` if the serializer's queue contains at least one
pending end point; otherwise returns `false`.

### Network.ServerSerializer.isEmpty

`def (const self)`

Returns `true` if the serializer's buffer is empty; otherwise
returns `false`.

### Network.ServerSerializer.new

`def (self)`

Creates a new serializer.

### Network.ServerSerializer.nextMessage

`def (self)`

Returns the next pending end point in the serializer's queue or `none`
if the queue is empty. The end point is then removed from the queue.

### Network.ServerSerializer.read

`def (self, endpoint)`

Attempts to read data from the end point. This method raises an
instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

### Network.ServerSerializer.write

`def (self, endpoint)`

Attempts to write data to the end point. This method raises an
instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

