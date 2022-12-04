# Module `network.serializers.datagram`

## Description

`load network.serializers.datagram`

This module provides the datagram serializer helpers used with datagram-based
endpoints such as UDP sockets.

## Packages

* [[Network|Package Network]]

## Classes

### Network.AsyncDatagramSerializer

This class provides a serializer for datagram based end points. It should be used with instances of
[Network.EventChannel](network.channel#NetworkEventChannel) created with an instance of [Network.UdpIp](Network.UdpIp). The data is exchanged asynchronously.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
|  | [accept](#NetworkAsyncDatagramSerializeraccept) | Attempts to accept a connection asynchronously on the end point. This method ... |
| `const`  | [appendMessage](#NetworkAsyncDatagramSerializerappendMessage) | Pushes the datagram described by `datagram` to the serializer's queue.  |
| `const`  | [containsMessage](#NetworkAsyncDatagramSerializercontainsMessage) | Returns `true` if the serializer's queue contains at least one datagram; otherw... |
| `const`  | [isEmpty](#NetworkAsyncDatagramSerializerisEmpty) | Returns `true` if the serializer's buffer is empty; otherwise returns `false`.  |
| `const`  | [new](#NetworkAsyncDatagramSerializernew) | Creates a new serializer.  |
| `const`  | [nextMessage](#NetworkAsyncDatagramSerializernextMessage) | Returns the next datagram in the serializer's queue or `none` if the queue is e... |
|  | [read](#NetworkAsyncDatagramSerializerread) | Attempts to read data asynchronously from the socket. Returns `true` if data wa... |
|  | [write](#NetworkAsyncDatagramSerializerwrite) | Attempts to write data asynchronously to the socket. Returns `true` if the data... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [datagramQueue](#NetworkAsyncDatagramSerializerdatagramQueue) | Internal datagram queue.  |


### Network.Datagram

This class provides a representation for a datagram.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [data](#NetworkDatagramdata) | Returns the datagram's data.  |
| `@` `const`  | [from](#NetworkDatagramfrom) | Returns an instance of `Network.Datagram.Network.Datagram` from `data`. If `data` i... |
| `const`  | [getEndpoint](#NetworkDatagramgetEndpoint) | Returns the datagram's end point.  |
| `const`  | [new](#NetworkDatagramnew) | Creates a new datagram for the data given by the `data` parameter.  |
| `const`  | [size](#NetworkDatagramsize) | Returns the datagram's size.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [buffer](#NetworkDatagrambuffer) | Internal data buffer.  |
| `final`  | [endpoint](#NetworkDatagramendpoint) | Internal peer end point.  |


### Network.DatagramSerializer

This class provides a serializer for datagram based end points. It should be used with instances of
[Network.EventChannel](network.channel#NetworkEventChannel) created with an instance of [Network.UdpIp](Network.UdpIp).

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [accept](#NetworkDatagramSerializeraccept) | Attempts to accept a connection on the end point. This method raises an insta... |
| `const`  | [appendMessage](#NetworkDatagramSerializerappendMessage) | Pushes the datagram described by `datagram` to the serializer's queue.  |
| `const`  | [containsMessage](#NetworkDatagramSerializercontainsMessage) | Returns `true` if the serializer's queue contains at least one datagram; otherw... |
| `const`  | [isEmpty](#NetworkDatagramSerializerisEmpty) | Returns `true` if the serializer's buffer is empty; otherwise returns `false`.  |
| `const`  | [new](#NetworkDatagramSerializernew) | Creates a new serializer.  |
| `const`  | [nextMessage](#NetworkDatagramSerializernextMessage) | Returns the next datagram in the serializer's queue or `none` if the queue is e... |
| `const`  | [read](#NetworkDatagramSerializerread) | Attempts to read data from the socket. Returns `true` if data was receive; othe... |
| `const`  | [write](#NetworkDatagramSerializerwrite) | Attempts to write data to the socket. Returns `true` if the data was successful... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [datagramQueue](#NetworkDatagramSerializerdatagramQueue) | Internal datagram queue.  |



## Descriptions

### Network.AsyncDatagramSerializer.accept

`def (self, endpoint)`

Attempts to accept a connection asynchronously on the end point. This method raises
an instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

### Network.AsyncDatagramSerializer.appendMessage

`def (self, datagram)`

Pushes the datagram described by `datagram` to the serializer's queue.

### Network.AsyncDatagramSerializer.containsMessage

`def (const self)`

Returns `true` if the serializer's queue contains at least one
datagram; otherwise returns `false`.

### Network.AsyncDatagramSerializer.datagramQueue

`null`

Internal datagram queue.

### Network.AsyncDatagramSerializer.isEmpty

`def (const self)`

Returns `true` if the serializer's buffer is empty; otherwise
returns `false`.

### Network.AsyncDatagramSerializer.new

`def (self)`

Creates a new serializer.

### Network.AsyncDatagramSerializer.nextMessage

`def (self)`

Returns the next datagram in the serializer's queue or `none` if the
queue is empty. The datagram is then removed from the queue.

### Network.AsyncDatagramSerializer.read

`def (self, socket)`

Attempts to read data asynchronously from the socket. Returns `true` if data was receive; otherwise returns
`false`.

### Network.AsyncDatagramSerializer.write

`def (self, socket)`

Attempts to write data asynchronously to the socket. Returns `true` if the data was successfully sent;
otherwise returns `false`. After this call, the sent data is removed from the buffer.

### Network.Datagram.buffer

`null`

Internal data buffer.

### Network.Datagram.data

`def (self)`

Returns the datagram's data.

### Network.Datagram.endpoint

`null`

Internal peer end point.

### Network.Datagram.from

`def (data)`

Returns an instance of [Network.Datagram](network.serializers.datagram#NetworkDatagram) from `data`.

If `data` is an instance of [Network.Datagram](network.serializers.datagram#NetworkDatagram), this instance is returned; otherwise an new
instance is created from it.

### Network.Datagram.getEndpoint

`def (self)`

Returns the datagram's end point.

### Network.Datagram.new

`def (self, data)`

Creates a new datagram for the data given by the `data` parameter.

`def (self, data, endpoint)`

Creates a new datagram for the data given by the `data` parameter.
The datagram is associated to the `endpoint`.

### Network.Datagram.size

`def (self)`

Returns the datagram's size.

### Network.DatagramSerializer.accept

`def (self, endpoint)`

Attempts to accept a connection on the end point. This method raises
an instance of [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation).

### Network.DatagramSerializer.appendMessage

`def (self, datagram)`

Pushes the datagram described by `datagram` to the serializer's queue.

### Network.DatagramSerializer.containsMessage

`def (const self)`

Returns `true` if the serializer's queue contains at least one
datagram; otherwise returns `false`.

### Network.DatagramSerializer.datagramQueue

`null`

Internal datagram queue.

### Network.DatagramSerializer.isEmpty

`def (const self)`

Returns `true` if the serializer's buffer is empty; otherwise
returns `false`.

### Network.DatagramSerializer.new

`def (self)`

Creates a new serializer.

### Network.DatagramSerializer.nextMessage

`def (self)`

Returns the next datagram in the serializer's queue or `none` if the
queue is empty. The datagram is then removed from the queue.

### Network.DatagramSerializer.read

`def (self, socket)`

Attempts to read data from the socket. Returns `true` if data was receive; otherwise returns `false`.

### Network.DatagramSerializer.write

`def (self, socket)`

Attempts to write data to the socket. Returns `true` if the data was successfully sent; otherwise returns
`false`. After this call, the sent data is removed from the buffer.

