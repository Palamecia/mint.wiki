# Module `network.serializers.text`

## Description

`load network.serializers.text`

This module provides the [Network.TextSerializer](network.serializers.text#NetworkTextSerializer) implementation for plain
text messages on stream-oriented endpoints.

## Packages

* [[Network|Package Network]]

## Classes

### Network.AsyncTextSerializer

This class provides a serializer for plain text messages. The message end is detected by finding a byte with a
value of `0`. The data is exchanged asynchronously.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
|  | [accept](#NetworkAsyncTextSerializeraccept) | Attempts to accept a connection asynchronously on the end point. This method ... |
| `const`  | [appendMessage](#NetworkAsyncTextSerializerappendMessage) | Appends the message object provided by `message` to the serializer's buffer. The ``... |
| `const`  | [containsMessage](#NetworkAsyncTextSerializercontainsMessage) | Returns `true` if a message can be constructed from the data in the serializer'... |
| `const`  | [isEmpty](#NetworkAsyncTextSerializerisEmpty) | Returns `true` if the serializer's buffer is empty; otherwise returns `false`.  |
| `const`  | [new](#NetworkAsyncTextSerializernew) | Creates a new serializer.  |
| `const`  | [nextMessage](#NetworkAsyncTextSerializernextMessage) | Returns the next message object in the serializer's buffer as a string or `none`... |
|  | [read](#NetworkAsyncTextSerializerread) | Attempts to read data asynchronously from the end point. Returns `true` if data... |
|  | [write](#NetworkAsyncTextSerializerwrite) | Attempts to write data asynchronously to the end point. Returns `true` if the data... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [stream](#NetworkAsyncTextSerializerstream) | Internal buffer.  |


### Network.TextSerializer

This class provides a serializer for plain text messages. The message end is detected by finding a byte with a
value of `0`.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [accept](#NetworkTextSerializeraccept) | Attempts to accept a connection on the end point. This method raises an insta... |
| `const`  | [appendMessage](#NetworkTextSerializerappendMessage) | Appends the message object provided by `message` to the serializer's buffer. The ``... |
| `const`  | [containsMessage](#NetworkTextSerializercontainsMessage) | Returns `true` if a message can be constructed from the data in the serializer'... |
| `const`  | [isEmpty](#NetworkTextSerializerisEmpty) | Returns `true` if the serializer's buffer is empty; otherwise returns `false`.  |
| `const`  | [new](#NetworkTextSerializernew) | Creates a new serializer.  |
| `const`  | [nextMessage](#NetworkTextSerializernextMessage) | Returns the next message object in the serializer's buffer as a string or `none`... |
| `const`  | [read](#NetworkTextSerializerread) | Attempts to read data from the end point. Returns `true` if data was receive; o... |
| `const`  | [write](#NetworkTextSerializerwrite) | Attempts to write data to the end point. Returns `true` if the data was success... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [stream](#NetworkTextSerializerstream) | Internal buffer.  |



## Descriptions

### Network.AsyncTextSerializer.accept

`def (self, endpoint)`

Attempts to accept a connection asynchronously on the end point. This method raises
an instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

### Network.AsyncTextSerializer.appendMessage

`def (self, message)`

Appends the message object provided by `message` to the serializer's
buffer. The `message` parameter must be a string or castable to string.

### Network.AsyncTextSerializer.containsMessage

`def (const self)`

Returns `true` if a message can be constructed from the data in the
serializer's buffer (i.e. at least one byte with a value of `0` was
found); otherwise returns `false`.

### Network.AsyncTextSerializer.isEmpty

`def (const self)`

Returns `true` if the serializer's buffer is empty; otherwise
returns `false`.

### Network.AsyncTextSerializer.new

`def (self)`

Creates a new serializer.

### Network.AsyncTextSerializer.nextMessage

`def (self)`

Returns the next message object in the serializer's buffer as a string
or `none` if no message object can be constructed from the data in the
buffer. The data used to create the message is then removed from the
buffer.

### Network.AsyncTextSerializer.read

`def (self, endpoint)`

Attempts to read data asynchronously from the end point. Returns `true` if data was
receive; otherwise returns `false`.

### Network.AsyncTextSerializer.stream

`null`

Internal buffer.

### Network.AsyncTextSerializer.write

`def (self, endpoint)`

Attempts to write data asynchronously to the end point. Returns `true` if the data
was successfully sent; otherwise returns `false`. After this call,
the sent data is removed from the buffer.

### Network.TextSerializer.accept

`def (self, endpoint)`

Attempts to accept a connection on the end point. This method raises
an instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

### Network.TextSerializer.appendMessage

`def (self, message)`

Appends the message object provided by `message` to the serializer's
buffer. The `message` parameter must be a string or castable to string.

### Network.TextSerializer.containsMessage

`def (const self)`

Returns `true` if a message can be constructed from the data in the
serializer's buffer (i.e. at least one byte with a value of `0` was
found); otherwise returns `false`.

### Network.TextSerializer.isEmpty

`def (const self)`

Returns `true` if the serializer's buffer is empty; otherwise
returns `false`.

### Network.TextSerializer.new

`def (self)`

Creates a new serializer.

### Network.TextSerializer.nextMessage

`def (self)`

Returns the next message object in the serializer's buffer as a string
or `none` if no message object can be constructed from the data in the
buffer. The data used to create the message is then removed from the
buffer.

### Network.TextSerializer.read

`def (self, endpoint)`

Attempts to read data from the end point. Returns `true` if data was
receive; otherwise returns `false`.

### Network.TextSerializer.stream

`null`

Internal buffer.

### Network.TextSerializer.write

`def (self, endpoint)`

Attempts to write data to the end point. Returns `true` if the data
was successfully sent; otherwise returns `false`. After this call,
the sent data is removed from the buffer.

