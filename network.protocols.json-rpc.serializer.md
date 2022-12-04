# Module `network.protocols.json-rpc.serializer`

## Description

`load network.protocols.json-rpc.serializer`

This module provides the [Network.JsonRpc.Serializer](network.protocols.json-rpc.serializer#NetworkJsonRpcSerializer) class which implement
the serializer interface for JSON-RPC messages on a stream based socket
such as [Network.TcpIp](Network.TcpIp). Message objects uses the [Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage)
class.

## Packages

* [[Network|Package Network]]
* [[Network.JsonRpc|Package Network.JsonRpc]]

## Classes

### Network.JsonRpc.AsyncSerializer

This class provides a serializer for JSON-RPC messages. The message objects uses the
[Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage) class. The data is exchanged asynchronously.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
|  | [accept](#NetworkJsonRpcAsyncSerializeraccept) | Attempts to accept a connection asynchronously on the socket. This method raises... |
| `const`  | [appendMessage](#NetworkJsonRpcAsyncSerializerappendMessage) | Appends the message object provided by `message` to the serializer's buffer. The ``... |
| `const`  | [containsMessage](#NetworkJsonRpcAsyncSerializercontainsMessage) | Returns `true` if a message can be constructed from the data in the serializer'... |
| `const`  | [isEmpty](#NetworkJsonRpcAsyncSerializerisEmpty) | Returns `true` if the serializer's buffer is empty; otherwise returns `false`.  |
| `const`  | [new](#NetworkJsonRpcAsyncSerializernew) | Creates a new serializer.  |
| `const`  | [nextMessage](#NetworkJsonRpcAsyncSerializernextMessage) | Returns the next message object in the serializer's buffer as an instance of ``... |
|  | [read](#NetworkJsonRpcAsyncSerializerread) | Attempts to read data asynchronously from the socket. Returns `true` if data wa... |
|  | [write](#NetworkJsonRpcAsyncSerializerwrite) | Attempts to write data asynchronously to the socket. Returns `true` if the data ... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `const`  | [nextMessageLength](#NetworkJsonRpcAsyncSerializernextMessageLength) | Returns the size of the next message in the buffer in bytes or `none` if the si... |
| `final`  | [stream](#NetworkJsonRpcAsyncSerializerstream) | Internal buffer.  |


### Network.JsonRpc.Serializer

This class provides a serializer for JSON-RPC messages. The message objects uses the
[Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage) class.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [accept](#NetworkJsonRpcSerializeraccept) | Attempts to accept a connection on the socket. This method raises an instance... |
| `const`  | [appendMessage](#NetworkJsonRpcSerializerappendMessage) | Appends the message object provided by `message` to the serializer's buffer. The ``... |
| `const`  | [containsMessage](#NetworkJsonRpcSerializercontainsMessage) | Returns `true` if a message can be constructed from the data in the serializer'... |
| `const`  | [isEmpty](#NetworkJsonRpcSerializerisEmpty) | Returns `true` if the serializer's buffer is empty; otherwise returns `false`.  |
| `const`  | [new](#NetworkJsonRpcSerializernew) | Creates a new serializer.  |
| `const`  | [nextMessage](#NetworkJsonRpcSerializernextMessage) | Returns the next message object in the serializer's buffer as an instance of ``... |
| `const`  | [read](#NetworkJsonRpcSerializerread) | Attempts to read data from the socket. Returns `true` if data was receive; othe... |
| `const`  | [write](#NetworkJsonRpcSerializerwrite) | Attempts to write data to the socket. Returns `true` if the data was successful... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `const`  | [nextMessageLength](#NetworkJsonRpcSerializernextMessageLength) | Returns the size of the next message in the buffer in bytes or `none` if the si... |
| `final`  | [stream](#NetworkJsonRpcSerializerstream) | Internal buffer.  |



## Descriptions

### Network.JsonRpc.AsyncSerializer.accept

`def (self, socket)`

Attempts to accept a connection asynchronously on the socket. This method raises
an instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

### Network.JsonRpc.AsyncSerializer.appendMessage

`def (self, message)`

Appends the message object provided by `message` to the serializer's
buffer. The `message` parameter must be an instance of
[Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage).

### Network.JsonRpc.AsyncSerializer.containsMessage

`def (const self)`

Returns `true` if a message can be constructed from the data in
the serializer's buffer (i.e. a full JSON-RPC message was added);
otherwise returns `false`.

### Network.JsonRpc.AsyncSerializer.isEmpty

`def (const self)`

Returns `true` if the serializer's buffer is empty; otherwise
returns `false`.

### Network.JsonRpc.AsyncSerializer.new

`def (self)`

Creates a new serializer.

### Network.JsonRpc.AsyncSerializer.nextMessage

`def (self)`

Returns the next message object in the serializer's buffer as an
instance of [Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage) or `none` if no message object
can be constructed from the data in the buffer. The data used to
create the message is then removed from the buffer.

### Network.JsonRpc.AsyncSerializer.nextMessageLength

`def (self)`

Returns the size of the next message in the buffer in bytes or
`none` if the size un unknown. The size include the header and
the body.

### Network.JsonRpc.AsyncSerializer.read

`def (self, socket)`

Attempts to read data asynchronously from the socket. Returns `true` if data
was receive; otherwise returns `false`.

### Network.JsonRpc.AsyncSerializer.stream

`null`

Internal buffer.

### Network.JsonRpc.AsyncSerializer.write

`def (self, socket)`

Attempts to write data asynchronously to the socket. Returns `true` if the data
was successfully sent; otherwise returns `false`. After this call,
the sent data is removed from the buffer.

### Network.JsonRpc.Serializer.accept

`def (self, socket)`

Attempts to accept a connection on the socket. This method raises
an instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

### Network.JsonRpc.Serializer.appendMessage

`def (self, message)`

Appends the message object provided by `message` to the serializer's
buffer. The `message` parameter must be an instance of
[Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage).

### Network.JsonRpc.Serializer.containsMessage

`def (const self)`

Returns `true` if a message can be constructed from the data in
the serializer's buffer (i.e. a full JSON-RPC message was added);
otherwise returns `false`.

### Network.JsonRpc.Serializer.isEmpty

`def (const self)`

Returns `true` if the serializer's buffer is empty; otherwise
returns `false`.

### Network.JsonRpc.Serializer.new

`def (self)`

Creates a new serializer.

### Network.JsonRpc.Serializer.nextMessage

`def (self)`

Returns the next message object in the serializer's buffer as an
instance of [Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage) or `none` if no message object
can be constructed from the data in the buffer. The data used to
create the message is then removed from the buffer.

### Network.JsonRpc.Serializer.nextMessageLength

`def (self)`

Returns the size of the next message in the buffer in bytes or
`none` if the size un unknown. The size include the header and
the body.

### Network.JsonRpc.Serializer.read

`def (self, socket)`

Attempts to read data from the socket. Returns `true` if data
was receive; otherwise returns `false`.

### Network.JsonRpc.Serializer.stream

`null`

Internal buffer.

### Network.JsonRpc.Serializer.write

`def (self, socket)`

Attempts to write data to the socket. Returns `true` if the data
was successfully sent; otherwise returns `false`. After this call,
the sent data is removed from the buffer.

