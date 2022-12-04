# Module `network.serializers.data`

## Description

`load network.serializers.data`

This module provides the [Network.DataSerializer](network.serializers.data#NetworkDataSerializer) implementation for fixed-size
messages on stream-oriented endpoints.

## Packages

* [[Network|Package Network]]

## Classes

### Network.AsyncDataSerializer

This class provides a serializer for fixed length messages. The message length is passed to the constructor. This
class can not be passed to an instance of [Network.EventChannel](network.channel#NetworkEventChannel) as is but must be used with a decorator.

```mn
channel = Network.EventChannel(endpoint, def { return Network.AsyncDataSerializer(1024) })
```

The data is exchanged asynchronously.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
|  | [accept](#NetworkAsyncDataSerializeraccept) | Attempts to accept a connection asynchronously on the end point. This method ... |
| `const`  | [appendMessage](#NetworkAsyncDataSerializerappendMessage) | Appends the message object provided by `message` to the serializer's buffer. The ``... |
| `const`  | [containsMessage](#NetworkAsyncDataSerializercontainsMessage) | Returns `true` if the serializer's buffer contains at least the configured amou... |
| `const`  | [isEmpty](#NetworkAsyncDataSerializerisEmpty) | Returns `true` if the serializer's buffer is empty; otherwise returns `false`.  |
| `const`  | [new](#NetworkAsyncDataSerializernew) | Creates a new serializer for messages of fixed length `length`.  |
| `const`  | [nextMessage](#NetworkAsyncDataSerializernextMessage) | Returns the next message in the serializer's buffer as an array of `Network.As`... |
|  | [read](#NetworkAsyncDataSerializerread) | Attempts to read data asynchronously from the end point. Returns `true` if data... |
|  | [write](#NetworkAsyncDataSerializerwrite) | Attempts to write data asynchronously to the end point. Returns `true` if the data... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [length](#NetworkAsyncDataSerializerlength) | Internal fixed length.  |
| `final`  | [stream](#NetworkAsyncDataSerializerstream) | Internal buffer.  |


### Network.DataSerializer

This class provides a serializer for fixed length messages. The message length is passed to the constructor. This
class can not be passed to an instance of [Network.EventChannel](network.channel#NetworkEventChannel) as is but must be used with a decorator.

```mn
channel = Network.EventChannel(endpoint, def { return Network.DataSerializer(1024) })
```

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [accept](#NetworkDataSerializeraccept) | Attempts to accept a connection on the end point. This method raises an insta... |
| `const`  | [appendMessage](#NetworkDataSerializerappendMessage) | Appends the message object provided by `message` to the serializer's buffer. The ``... |
| `const`  | [containsMessage](#NetworkDataSerializercontainsMessage) | Returns `true` if the serializer's buffer contains at least the configured amou... |
| `const`  | [isEmpty](#NetworkDataSerializerisEmpty) | Returns `true` if the serializer's buffer is empty; otherwise returns `false`.  |
| `const`  | [new](#NetworkDataSerializernew) | Creates a new serializer for messages of fixed length `length`.  |
| `const`  | [nextMessage](#NetworkDataSerializernextMessage) | Returns the next message in the serializer's buffer as an array of `Network.Da`... |
| `const`  | [read](#NetworkDataSerializerread) | Attempts to read data from the end point. Returns `true` if data was receive; o... |
| `const`  | [write](#NetworkDataSerializerwrite) | Attempts to write data to the end point. Returns `true` if the data was success... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [length](#NetworkDataSerializerlength) | Internal fixed length.  |
| `final`  | [stream](#NetworkDataSerializerstream) | Internal buffer.  |



## Descriptions

### Network.AsyncDataSerializer.accept

`def (self, endpoint)`

Attempts to accept a connection asynchronously on the end point. This method raises
an instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

### Network.AsyncDataSerializer.appendMessage

`def (self, message)`

Appends the message object provided by `message` to the serializer's
buffer. The `message` parameter must convert to a byte sequence with
a length equal to the fixed length configured for this serializer.

### Network.AsyncDataSerializer.containsMessage

`def (const self)`

Returns `true` if the serializer's buffer contains at least the
configured amount of bytes; otherwise returns `false`.

### Network.AsyncDataSerializer.isEmpty

`def (const self)`

Returns `true` if the serializer's buffer is empty; otherwise
returns `false`.

### Network.AsyncDataSerializer.length

`0`

Internal fixed length.

### Network.AsyncDataSerializer.new

`def (self, length)`

Creates a new serializer for messages of fixed length `length`.

### Network.AsyncDataSerializer.nextMessage

`def (self)`

Returns the next message in the serializer's buffer as an array of
[uint8](mint.int-types#uint8) with a length equal to the fixed length configured for this
serializer or `none` if the buffer contains less than this configured
amount of bytes. The data used to create the message is then removed
from the buffer.

### Network.AsyncDataSerializer.read

`def (self, endpoint)`

Attempts to read data asynchronously from the end point. Returns `true` if data was
receive; otherwise returns `false`.

### Network.AsyncDataSerializer.stream

`null`

Internal buffer.

### Network.AsyncDataSerializer.write

`def (self, endpoint)`

Attempts to write data asynchronously to the end point. Returns `true` if the data
was successfully sent; otherwise returns `false`. After this call,
the sent data is removed from the buffer.

### Network.DataSerializer.accept

`def (self, endpoint)`

Attempts to accept a connection on the end point. This method raises
an instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

### Network.DataSerializer.appendMessage

`def (self, message)`

Appends the message object provided by `message` to the serializer's
buffer. The `message` parameter must convert to a byte sequence with
a length equal to the fixed length configured for this serializer.

### Network.DataSerializer.containsMessage

`def (const self)`

Returns `true` if the serializer's buffer contains at least the
configured amount of bytes; otherwise returns `false`.

### Network.DataSerializer.isEmpty

`def (const self)`

Returns `true` if the serializer's buffer is empty; otherwise
returns `false`.

### Network.DataSerializer.length

`0`

Internal fixed length.

### Network.DataSerializer.new

`def (self, length)`

Creates a new serializer for messages of fixed length `length`.

### Network.DataSerializer.nextMessage

`def (self)`

Returns the next message in the serializer's buffer as an array of
[uint8](mint.int-types#uint8) with a length equal to the fixed length configured for this
serializer or `none` if the buffer contains less than this configured
amount of bytes. The data used to create the message is then removed
from the buffer.

### Network.DataSerializer.read

`def (self, endpoint)`

Attempts to read data from the end point. Returns `true` if data was
receive; otherwise returns `false`.

### Network.DataSerializer.stream

`null`

Internal buffer.

### Network.DataSerializer.write

`def (self, endpoint)`

Attempts to write data to the end point. Returns `true` if the data
was successfully sent; otherwise returns `false`. After this call,
the sent data is removed from the buffer.

