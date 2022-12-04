# Module `network.protocols.http.serializer`

## Description

`load network.protocols.http.serializer`

This module provides the [Network.Http.Serializer](network.protocols.http.serializer#NetworkHttpSerializer) class which implement the
serializer interface for HTTP messages on a stream based socket such
as [Network.TcpIp](Network.TcpIp). Message objects uses the [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage) class.

## Packages

* [[Network|Package Network]]
* [[Network.Http|Package Network.Http]]

## Classes

### Network.Http.AsyncSerializer

This class provides a serializer for plain HTTP messages. The message objects uses the [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage)
class. The data is exchanged asynchronously.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
|  | [accept](#NetworkHttpAsyncSerializeraccept) | Attempts to accept a connection asynchronously on the socket. This method raises... |
| `const`  | [appendMessage](#NetworkHttpAsyncSerializerappendMessage) | Appends the message object provided by `message` to the serializer's buffer. The ``... |
| `const`  | [containsMessage](#NetworkHttpAsyncSerializercontainsMessage) | Returns `true` if a message can be constructed from the data in the serializer'... |
| `const`  | [isEmpty](#NetworkHttpAsyncSerializerisEmpty) | Returns `true` if the serializer's buffer is empty; otherwise returns `false`.  |
| `const`  | [new](#NetworkHttpAsyncSerializernew) | Creates a new serializer.  |
| `const`  | [nextMessage](#NetworkHttpAsyncSerializernextMessage) | Returns the next message object in the serializer's buffer as an instance of ``... |
|  | [read](#NetworkHttpAsyncSerializerread) | Attempts to read data asynchronously from the socket. Returns `true` if data wa... |
|  | [write](#NetworkHttpAsyncSerializerwrite) | Attempts to write data asynchronously to the socket. Returns `true` if the data ... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `const`  | [nextMessageLength](#NetworkHttpAsyncSerializernextMessageLength) | Returns the size of the next message in the buffer in bytes or `none` if the si... |
| `final`  | [stream](#NetworkHttpAsyncSerializerstream) | Internal buffer.  |


### Network.Http.Serializer

This class provides a serializer for plain HTTP messages. The message objects uses the [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage)
class.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [accept](#NetworkHttpSerializeraccept) | Attempts to accept a connection on the socket. This method raises an instance... |
| `const`  | [appendMessage](#NetworkHttpSerializerappendMessage) | Appends the message object provided by `message` to the serializer's buffer. The ``... |
| `const`  | [containsMessage](#NetworkHttpSerializercontainsMessage) | Returns `true` if a message can be constructed from the data in the serializer'... |
| `const`  | [isEmpty](#NetworkHttpSerializerisEmpty) | Returns `true` if the serializer's buffer is empty; otherwise returns `false`.  |
| `const`  | [new](#NetworkHttpSerializernew) | Creates a new serializer.  |
| `const`  | [nextMessage](#NetworkHttpSerializernextMessage) | Returns the next message object in the serializer's buffer as an instance of ``... |
| `const`  | [read](#NetworkHttpSerializerread) | Attempts to read data from the socket. Returns `true` if data was receive; othe... |
| `const`  | [write](#NetworkHttpSerializerwrite) | Attempts to write data to the socket. Returns `true` if the data was successful... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `const`  | [nextMessageLength](#NetworkHttpSerializernextMessageLength) | Returns the size of the next message in the buffer in bytes or `none` if the si... |
| `final`  | [stream](#NetworkHttpSerializerstream) | Internal buffer.  |



## Descriptions

### Network.Http.AsyncSerializer.accept

`def (self, socket)`

Attempts to accept a connection asynchronously on the socket. This method raises
an instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

### Network.Http.AsyncSerializer.appendMessage

`def (self, message)`

Appends the message object provided by `message` to the serializer's
buffer. The `message` parameter must be an instance of
[Network.Http.Message](network.protocols.http.message#NetworkHttpMessage).

### Network.Http.AsyncSerializer.containsMessage

`def (const self)`

Returns `true` if a message can be constructed from the data in the
serializer's buffer (i.e. a full HTTP message was added); otherwise
returns `false`.

### Network.Http.AsyncSerializer.isEmpty

`def (const self)`

Returns `true` if the serializer's buffer is empty; otherwise
returns `false`.

### Network.Http.AsyncSerializer.new

`def (self)`

Creates a new serializer.

### Network.Http.AsyncSerializer.nextMessage

`def (self)`

Returns the next message object in the serializer's buffer as an
instance of [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage) or `none` if no message object
can be constructed from the data in the buffer. The data used to
create the message is then removed from the buffer.

### Network.Http.AsyncSerializer.nextMessageLength

`def (self)`

Returns the size of the next message in the buffer in bytes or
`none` if the size un unknown. The size include the header and
the body.

### Network.Http.AsyncSerializer.read

`def (self, socket)`

Attempts to read data asynchronously from the socket. Returns `true` if data
was receive; otherwise returns `false`.

### Network.Http.AsyncSerializer.stream

`null`

Internal buffer.

### Network.Http.AsyncSerializer.write

`def (self, socket)`

Attempts to write data asynchronously to the socket. Returns `true` if the data
was successfully sent; otherwise returns `false`. After this call,
the sent data is removed from the buffer.

### Network.Http.Serializer.accept

`def (self, socket)`

Attempts to accept a connection on the socket. This method raises
an instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

### Network.Http.Serializer.appendMessage

`def (self, message)`

Appends the message object provided by `message` to the serializer's
buffer. The `message` parameter must be an instance of
[Network.Http.Message](network.protocols.http.message#NetworkHttpMessage).

### Network.Http.Serializer.containsMessage

`def (const self)`

Returns `true` if a message can be constructed from the data in the
serializer's buffer (i.e. a full HTTP message was added); otherwise
returns `false`.

### Network.Http.Serializer.isEmpty

`def (const self)`

Returns `true` if the serializer's buffer is empty; otherwise
returns `false`.

### Network.Http.Serializer.new

`def (self)`

Creates a new serializer.

### Network.Http.Serializer.nextMessage

`def (self)`

Returns the next message object in the serializer's buffer as an
instance of [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage) or `none` if no message object
can be constructed from the data in the buffer. The data used to
create the message is then removed from the buffer.

### Network.Http.Serializer.nextMessageLength

`def (self)`

Returns the size of the next message in the buffer in bytes or
`none` if the size un unknown. The size include the header and
the body.

### Network.Http.Serializer.read

`def (self, socket)`

Attempts to read data from the socket. Returns `true` if data
was receive; otherwise returns `false`.

### Network.Http.Serializer.stream

`null`

Internal buffer.

### Network.Http.Serializer.write

`def (self, socket)`

Attempts to write data to the socket. Returns `true` if the data
was successfully sent; otherwise returns `false`. After this call,
the sent data is removed from the buffer.

