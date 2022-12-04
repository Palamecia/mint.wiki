# Module `network.sockets.udp`

## Description

`load network.sockets.udp`

This module provides the [Network.UdpSocket](network.sockets.udp#NetworkUdpSocket) implementation for UDP/IP
communication and its scheduler-based asynchronous companion.

## Packages

* [[Network|Package Network]]

## Classes

### Network.AsyncUdpSocket

#### Inherits

* [Network.AsyncIpSocket](network.sockets.ip#NetworkAsyncIpSocket)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `class` | [ReadFromOperation](#NetworkAsyncUdpSocketReadFromOperation) | Scheduler operation used to receive data asynchronously. Instances of this op... |
| `class` | [ReadOperation](#NetworkAsyncUdpSocketReadOperation) | Scheduler operation used to receive data asynchronously. Instances of this op... |
| `class` | [WriteOperation](#NetworkAsyncUdpSocketWriteOperation) | Scheduler operation used to send data asynchronously. Instances of this opera... |
| `class` | [WriteToOperation](#NetworkAsyncUdpSocketWriteToOperation) | Scheduler operation used to send data asynchronously. Instances of this opera... |
| `const`  | [bind](#NetworkAsyncUdpSocketbind) | Tells the socket to listen for incoming messages from `endpoint`. Returns `true` ... |
| `const`  | [connect](#NetworkAsyncUdpSocketconnect) | Attempts to make a connection to the device identified by the `endpoint` parame... |
| `const`  | [open](#NetworkAsyncUdpSocketopen) | Attempts to open the socket without connection to the remote device. The sock... |
|  | [read](#NetworkAsyncUdpSocketread) | Returns all available data received from the peer as an instance of `Network.A`... |
|  | [readFrom](#NetworkAsyncUdpSocketreadFrom) | Asynchronously receives a data from any peer. The operation suspends the curr... |
|  | [write](#NetworkAsyncUdpSocketwrite) | Sends the data described by the `data` parameter to the peer. The `data` paramete... |
|  | [writeTo](#NetworkAsyncUdpSocketwriteTo) | Asynchronously sends the data described by the `data` parameter to the peer des... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [g_lib](#NetworkAsyncUdpSocketg_lib) | Global library handle.  |


### Network.AsyncUdpSocket.ReadFromOperation

Scheduler operation used to receive data asynchronously.

Instances of this operation are created by [Network.UdpSocket.readFrom](network.sockets.udp#NetworkUdpSocketreadFrom).

The operation asynchronously receives a datagram from the socket. The
coroutine is suspended until a datagram is received, at which point the
operation completes with the received data and the sender's address.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#NetworkAsyncUdpSocketReadFromOperationcheck) | Checks for the operation completion. The operation succeed if data is availab... |
| `override` `const`  | [get](#NetworkAsyncUdpSocketReadFromOperationget) | Returns the received data as an instance of `Network.AsyncUdpSocket.ReadFromOp`... |
| `const`  | [new](#NetworkAsyncUdpSocketReadFromOperationnew) | Creates a new asynchronous operation to read data from `socket`.  |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#NetworkAsyncUdpSocketReadFromOperationsetup) |  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [buffer](#NetworkAsyncUdpSocketReadFromOperationbuffer) | Internal read buffer.  |
| `final`  | [endpoint](#NetworkAsyncUdpSocketReadFromOperationendpoint) | Internal peer endpoint.  |
| `@` `const`  | [g_lib](#NetworkAsyncUdpSocketReadFromOperationg_lib) | Global library handle.  |
| `final`  | [socket](#NetworkAsyncUdpSocketReadFromOperationsocket) | Internal socket.  |


### Network.AsyncUdpSocket.ReadOperation

Scheduler operation used to receive data asynchronously.

Instances of this operation are created by [Network.AsyncUdpSocket.read](network.sockets.udp#NetworkAsyncUdpSocketread).

The operation asynchronously receives a datagram from the socket. The
coroutine is suspended until a datagram is received, at which point the
operation completes with the received data.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#NetworkAsyncUdpSocketReadOperationcheck) | Checks for the operation completion. The operation succeed if data is availab... |
| `override` `const`  | [get](#NetworkAsyncUdpSocketReadOperationget) | Returns the received data as an instance of `Network.AsyncUdpSocket.ReadOperat`... |
| `const`  | [new](#NetworkAsyncUdpSocketReadOperationnew) | Creates a new asynchronous operation to read data from `socket` until the `compl`... |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#NetworkAsyncUdpSocketReadOperationsetup) |  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [buffer](#NetworkAsyncUdpSocketReadOperationbuffer) | Internal read buffer.  |
| `final`  | [completion](#NetworkAsyncUdpSocketReadOperationcompletion) | Internal combination condition.  |
| `@` `const`  | [g_lib](#NetworkAsyncUdpSocketReadOperationg_lib) | Global library handle.  |
| `final`  | [socket](#NetworkAsyncUdpSocketReadOperationsocket) | Internal socket.  |


### Network.AsyncUdpSocket.WriteOperation

Scheduler operation used to send data asynchronously.

Instances of this operation are created by [Network.AsyncUdpSocket.write](network.sockets.udp#NetworkAsyncUdpSocketwrite).

The operation asynchronously sends the provided [Serializer.DataStream](serializer.data-stream#SerializerDataStream)
as a datagram using the socket.

The coroutine is suspended until the datagram send operation completes.

Returns an iterator containing `true` and the amount of sent data in
bytes if the data was successfully sent to the peer; otherwise returns
`false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#NetworkAsyncUdpSocketWriteOperationcheck) | Checks for the operation completion. The operation succeed if all the data in... |
| `override` `const`  | [get](#NetworkAsyncUdpSocketWriteOperationget) | Returns an iterator containing `true` and the amount of sent data in bytes if t... |
| `const`  | [new](#NetworkAsyncUdpSocketWriteOperationnew) | Creates a new asynchronous operation to send the data provided by `buffer` to `s`... |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#NetworkAsyncUdpSocketWriteOperationsetup) |  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [buffer](#NetworkAsyncUdpSocketWriteOperationbuffer) | Internal write buffer.  |
| `final`  | [count](#NetworkAsyncUdpSocketWriteOperationcount) | Internal sent byte counter.  |
| `@` `const`  | [g_lib](#NetworkAsyncUdpSocketWriteOperationg_lib) | Global library handle.  |
| `final`  | [socket](#NetworkAsyncUdpSocketWriteOperationsocket) | Internal socket.  |
| `final`  | [status](#NetworkAsyncUdpSocketWriteOperationstatus) | Internal write status.  |


### Network.AsyncUdpSocket.WriteToOperation

Scheduler operation used to send data asynchronously.

Instances of this operation are created by [Network.AsyncUdpSocket.writeTo](network.sockets.udp#NetworkAsyncUdpSocketwriteTo).

The operation asynchronously sends the provided [Serializer.DataStream](serializer.data-stream#SerializerDataStream)
as a datagram to the specified destination address.

The coroutine is suspended until the datagram send operation completes.

Returns an iterator containing `true` and the amount of sent data in
bytes if the data was successfully sent to the peer; otherwise returns
`false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#NetworkAsyncUdpSocketWriteToOperationcheck) | Checks for the operation completion. The operation succeed if all the data in... |
| `override` `const`  | [get](#NetworkAsyncUdpSocketWriteToOperationget) | Returns an iterator containing `true` and the amount of sent data in bytes if t... |
| `const`  | [new](#NetworkAsyncUdpSocketWriteToOperationnew) | Creates a new asynchronous operation to send the data provided by `buffer` to t... |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#NetworkAsyncUdpSocketWriteToOperationsetup) |  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [buffer](#NetworkAsyncUdpSocketWriteToOperationbuffer) | Internal write buffer.  |
| `final`  | [count](#NetworkAsyncUdpSocketWriteToOperationcount) | Internal sent byte counter.  |
| `final`  | [endpoint](#NetworkAsyncUdpSocketWriteToOperationendpoint) | Internal peer endpoint.  |
| `@` `const`  | [g_lib](#NetworkAsyncUdpSocketWriteToOperationg_lib) | Global library handle.  |
| `final`  | [socket](#NetworkAsyncUdpSocketWriteToOperationsocket) | Internal socket.  |
| `final`  | [status](#NetworkAsyncUdpSocketWriteToOperationstatus) | Internal write status.  |


### Network.UdpSocket

This class provides an end point implementation for communication with a
peer device using the UDP/IP protocol.

#### Inherits

* [Network.IpSocket](network.sockets.ip#NetworkIpSocket)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [asyncOn](#NetworkUdpSocketasyncOn) | Returns a new instance of `Network.UdpSocket.Network.AsyncUdpSocket` initialize... |
| `const`  | [bind](#NetworkUdpSocketbind) | Tells the socket to listen for incoming messages from `endpoint`. Returns `true` ... |
| `const`  | [connect](#NetworkUdpSocketconnect) | Attempts to make a connection to the device identified by the `endpoint` parame... |
| `const`  | [open](#NetworkUdpSocketopen) | Attempts to open the socket without connection to the remote device. The sock... |
| `const`  | [read](#NetworkUdpSocketread) | Returns all available data received from the peer as an instance of `Network.U`... |
| `const`  | [readFrom](#NetworkUdpSocketreadFrom) | Returns an iterator containing the available data received from any peer as a... |
| `const`  | [write](#NetworkUdpSocketwrite) | Sends the data described by the `data` parameter to the peer. The `data` paramete... |
| `const`  | [writeTo](#NetworkUdpSocketwriteTo) | Sends the data described by the `data` parameter to the peer described by `endpoint`... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [g_lib](#NetworkUdpSocketg_lib) | Global library handle.  |



## Descriptions

### Network.AsyncUdpSocket.ReadFromOperation.buffer

`null`

Internal read buffer.

### Network.AsyncUdpSocket.ReadFromOperation.check

`def (self, result)`

Checks for the operation completion. The operation succeed if data is available. It fails on error.

### Network.AsyncUdpSocket.ReadFromOperation.endpoint

`null`

Internal peer endpoint.

### Network.AsyncUdpSocket.ReadFromOperation.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.AsyncUdpSocket.ReadFromOperation.get

`def (self)`

Returns the received data as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

### Network.AsyncUdpSocket.ReadFromOperation.new

`def (self, socket)`

Creates a new asynchronous operation to read data from `socket`.

### Network.AsyncUdpSocket.ReadFromOperation.setup

`def (self, scheduler)`

### Network.AsyncUdpSocket.ReadFromOperation.socket

`null`

Internal socket.

### Network.AsyncUdpSocket.ReadOperation.buffer

`null`

Internal read buffer.

### Network.AsyncUdpSocket.ReadOperation.check

`def (self, result)`

Checks for the operation completion. The operation succeed if data is available and the completion
predicate returns `true` for the current read buffer. It fails on error.

### Network.AsyncUdpSocket.ReadOperation.completion

`null`

Internal combination condition.

### Network.AsyncUdpSocket.ReadOperation.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.AsyncUdpSocket.ReadOperation.get

`def (self)`

Returns the received data as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

### Network.AsyncUdpSocket.ReadOperation.new

`def (self, socket)`

Creates a new asynchronous operation to read data from `socket` until the `completion` predicate
returns `true`.

The `completion` parameter is a function that receives the current
receive buffer and returns `true` when the operation should complete.

### Network.AsyncUdpSocket.ReadOperation.setup

`def (self, scheduler)`

### Network.AsyncUdpSocket.ReadOperation.socket

`null`

Internal socket.

### Network.AsyncUdpSocket.WriteOperation.buffer

`null`

Internal write buffer.

### Network.AsyncUdpSocket.WriteOperation.check

`def (self, result)`

Checks for the operation completion. The operation succeed if all the data in the buffer is sent.
It fails on error.

### Network.AsyncUdpSocket.WriteOperation.count

`0`

Internal sent byte counter.

### Network.AsyncUdpSocket.WriteOperation.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.AsyncUdpSocket.WriteOperation.get

`def (self)`

Returns an iterator containing `true` and the amount of sent data in bytes if the data was successfully
sent to the peer; otherwise returns `false`.

### Network.AsyncUdpSocket.WriteOperation.new

`def (self, socket, buffer)`

Creates a new asynchronous operation to send the data provided by `buffer` to `socket`.

### Network.AsyncUdpSocket.WriteOperation.setup

`def (self, scheduler)`

### Network.AsyncUdpSocket.WriteOperation.socket

`null`

Internal socket.

### Network.AsyncUdpSocket.WriteOperation.status

`false`

Internal write status.

### Network.AsyncUdpSocket.WriteToOperation.buffer

`null`

Internal write buffer.

### Network.AsyncUdpSocket.WriteToOperation.check

`def (self, result)`

Checks for the operation completion. The operation succeed if all the data in the buffer is sent.
It fails on error.

### Network.AsyncUdpSocket.WriteToOperation.count

`0`

Internal sent byte counter.

### Network.AsyncUdpSocket.WriteToOperation.endpoint

`null`

Internal peer endpoint.

### Network.AsyncUdpSocket.WriteToOperation.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.AsyncUdpSocket.WriteToOperation.get

`def (self)`

Returns an iterator containing `true` and the amount of sent data in
bytes if the data was successfully sent to the peer; otherwise returns
`false`.

### Network.AsyncUdpSocket.WriteToOperation.new

`def (self, socket, endpoint, buffer)`

Creates a new asynchronous operation to send the data provided by `buffer` to the peer accessible
with the IP address described by `address` and the UDP port described by `port` using `socket`.

### Network.AsyncUdpSocket.WriteToOperation.setup

`def (self, scheduler)`

### Network.AsyncUdpSocket.WriteToOperation.socket

`null`

Internal socket.

### Network.AsyncUdpSocket.WriteToOperation.status

`false`

Internal write status.

### Network.AsyncUdpSocket.bind

`def (self, endpoint)`

Tells the socket to listen for incoming messages from `endpoint`. Returns `true` on success; otherwise
returns `false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.AsyncUdpSocket.connect

`def (self, endpoint)`

Attempts to make a connection to the device identified by the `endpoint` parameter. Returns `true` if
connection succeed or if the connection request was successfully sent and is waiting for acknowledgment;
otherwise returns `false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.AsyncUdpSocket.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.AsyncUdpSocket.open

`def (self, ipVersion)`

Attempts to open the socket without connection to the remote device. The socket is open using the `ipVersion`
version of the IP protocol. Returns `true` if the socket was correctly opened; otherwise returns `false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.AsyncUdpSocket.read

`def (self)`

Returns all available data received from the peer as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream) or `none` if no
data is available.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.AsyncUdpSocket.readFrom

`def (self)`

Asynchronously receives a data from any peer.

The operation suspends the current coroutine until new data becomes
available.

Returns the received data as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream) and
an instance of [Network.UdpSocket](network.sockets.udp#NetworkUdpSocket) initialized (but not connected) with the
informations of that peer. This endpoint can be used to open a dedicated
channel with that peer.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.AsyncUdpSocket.write

`def (self, data)`

Sends the data described by the `data` parameter to the peer. The `data` parameter must be an instance of
[Serializer.DataStream](serializer.data-stream#SerializerDataStream). Returns an iterator containing `true` and the amount of sent data in bytes if the
data was successfully sent to the peer; otherwise returns `false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.AsyncUdpSocket.writeTo

`def (self, endpoint, data)`

Asynchronously sends the data described by the `data` parameter to the peer described by `endpoint`.

The `data` parameter must be an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

The operation suspends the current coroutine until all bytes have been
written or an error occurs. Partial writes may occur internally and
the operation will continue sending the remaining data until the buffer
is empty.

Returns an iterator containing `true` and the amount of sent data in
bytes if the data was successfully sent to the peer; otherwise returns
`false`.

The endpoint must be in the [Network.Socket.State.Bound](network.socket#NetworkSocketStateBound) state.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.UdpSocket.asyncOn

`def (self, scheduler)`

Returns a new instance of [Network.AsyncUdpSocket](network.sockets.udp#NetworkAsyncUdpSocket) initialized with the current socket and the `scheduler`
parameter.

### Network.UdpSocket.bind

`def (self, endpoint)`

Tells the socket to listen for incoming messages from `endpoint`. Returns `true` on success; otherwise
returns `false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.UdpSocket.connect

`def (self, endpoint)`

Attempts to make a connection to the device identified by the `endpoint` parameter. Returns `true` if
connection succeed or if the connection request was successfully sent and is waiting for acknowledgment;
otherwise returns `false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.UdpSocket.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.UdpSocket.open

`def (self, ipVersion)`

Attempts to open the socket without connection to the remote device. The socket is open using the `ipVersion`
version of the IP protocol. Returns `true` if the socket was correctly opened; otherwise returns `false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.UdpSocket.read

`def (self)`

Returns all available data received from the peer as an instance of
[Serializer.DataStream](serializer.data-stream#SerializerDataStream) or `none` if no data is available.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.UdpSocket.readFrom

`def (self)`

Returns an iterator containing the available data received from any
peer as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream) and an instance of
[Network.UdpSocket](network.sockets.udp#NetworkUdpSocket) initialized (but not connected) with the informations
of that peer. This endpoint can be used to open a dedicated channel
with that peer. Returns `none` if no data is available.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.UdpSocket.write

`def (self, data)`

Sends the data described by the `data` parameter to the peer. The
`data` parameter must be an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).
Returns an iterator containing `true` and the amount of sent data in
bytes if the data was successfully sent to the peer; otherwise returns
`false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.UdpSocket.writeTo

`def (self, endpoint, data)`

Sends the data described by the `data` parameter to the peer described by `endpoint`. The `data` parameter
must be an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream). Returns an iterator containing `true` and the amount of sent
data in bytes if the data was successfully sent to the peer; otherwise returns `false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

