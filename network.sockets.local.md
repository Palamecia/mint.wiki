# Module `network.sockets.local`

## Description

`load network.sockets.local`

This module provides the [Network.LocalSocket](network.sockets.local#NetworkLocalSocket) class which provides inter-process communication.

## Packages

* [[Network|Package Network]]

## Enums

### Network.LocalSocketOption

This enum describes the options of a local socket. The effective value of the option code can depend on the current
system.

| Constant | Value | Description |
|----------|-------|-------------|

## Classes

### Network.AsyncLocalSocket

This class provides an asynchronous socket communication mechanism that can be used to performe inter-process
communication.

#### Inherits

* [Network.AsyncSocket](network.socket#NetworkAsyncSocket)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `class` | [AcceptOperation](#NetworkAsyncLocalSocketAcceptOperation) | Scheduler operation used to accept incoming connections asynchronously. Insta... |
| `class` | [ConnectOperation](#NetworkAsyncLocalSocketConnectOperation) | Scheduler operation used to establish a connection asynchronously. Instances ... |
| `class` | [ReadOperation](#NetworkAsyncLocalSocketReadOperation) | Scheduler operation used to receive data asynchronously. Instances of this op... |
| `class` | [ReadSomeOperation](#NetworkAsyncLocalSocketReadSomeOperation) | Scheduler operation used to receive data asynchronously. Instances of this op... |
| `class` | [WriteOperation](#NetworkAsyncLocalSocketWriteOperation) | Scheduler operation used to send data asynchronously. Instances of this opera... |
|  | [accept](#NetworkAsyncLocalSocketaccept) | Waits asynchronously for the next incoming connection. The current coroutine ... |
|  | [connect](#NetworkAsyncLocalSocketconnect) | Attempts to establish a connection to the remote device identified by `endpoint`... |
| `const`  | [listen](#NetworkAsyncLocalSocketlisten) | Tells the socket to listen for incoming connections from `endpoint`. Returns `true`... |
|  | [read](#NetworkAsyncLocalSocketread) |  |
|  | [readSome](#NetworkAsyncLocalSocketreadSome) | Asynchronously receives at most `count` bytes of data from the peer. The operat... |
|  | [write](#NetworkAsyncLocalSocketwrite) | Asynchronously sends the data described by `data` to the peer. The `data` paramet... |

#### Package members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `const`  | [getObjectData](#NetworkAsyncLocalSocketgetObjectData) | Returns the internal object data.  |
| `final` `const`  | [setObjectData](#NetworkAsyncLocalSocketsetObjectData) | Sets the internal object data to `d_ptr`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [g_lib](#NetworkAsyncLocalSocketg_lib) | Global library handle.  |


### Network.AsyncLocalSocket.AcceptOperation

Scheduler operation used to accept incoming connections asynchronously.

Instances of this operation are created by [Network.AsyncLocalSocket.accept](network.sockets.local#NetworkAsyncLocalSocketaccept).

The operation asynchronously accepts a pending connection on the listening
socket. The coroutine is suspended until the operating system completes the
accept operation, at which point the coroutine resumes with the result.

When a connection is successfully accepted, the operation returns a new socket instance representing the
client connection. The returned socket is already initialized and ready for communication.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#NetworkAsyncLocalSocketAcceptOperationcheck) | Checks for the operation completion. The operation succeed if a connection is... |
| `override` `const`  | [get](#NetworkAsyncLocalSocketAcceptOperationget) | Returns the accepted socket or `none` if no connection was established.  |
| `const`  | [new](#NetworkAsyncLocalSocketAcceptOperationnew) | Creates a new asynchronous operation to accept a pending connection on `socket`.  |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#NetworkAsyncLocalSocketAcceptOperationsetup) | Setup the operation by calling the underlying asynchronous accept function. R... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [client](#NetworkAsyncLocalSocketAcceptOperationclient) | Internal accepted client connection socket.  |
| `@` `const`  | [g_lib](#NetworkAsyncLocalSocketAcceptOperationg_lib) | Global library handle.  |
| `final`  | [scheduler](#NetworkAsyncLocalSocketAcceptOperationscheduler) | Internal scheduler.  |
| `final`  | [socket](#NetworkAsyncLocalSocketAcceptOperationsocket) | Internal socket.  |


### Network.AsyncLocalSocket.ConnectOperation

Scheduler operation used to establish a connection asynchronously.

Instances of this operation are created by [Network.AsyncLocalSocket.connect](network.sockets.local#NetworkAsyncLocalSocketconnect).

The operation asynchronously connects the socket. Once the connection
operation completes, the coroutine resumes and the result of the operation
is checked.

If the connection succeeds the socket enters the [Network.Socket.State.Connected](network.socket#NetworkSocketStateConnected) state.

If the connection fails the socket enters the [Network.Socket.State.Error](network.socket#NetworkSocketStateError) state and an instance of
[Exception.SocketError](exception.network#ExceptionSocketError) is raised.

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#NetworkAsyncLocalSocketConnectOperationcheck) | Checks for the operation completion. The operation succeed if the underlying ... |
| `override` `const`  | [get](#NetworkAsyncLocalSocketConnectOperationget) | Returns `true` if the connection was correctly established; otherwise returns `f`... |
| `const`  | [new](#NetworkAsyncLocalSocketConnectOperationnew) | Creates a new asynchronous operation to wait for `socket` connection.  |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#NetworkAsyncLocalSocketConnectOperationsetup) | Setup the operation by calling the underlying asynchronous connect function. ... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [endpoint](#NetworkAsyncLocalSocketConnectOperationendpoint) | Internal endpoint.  |
| `@` `const`  | [g_lib](#NetworkAsyncLocalSocketConnectOperationg_lib) | Global library handle.  |
| `final`  | [socket](#NetworkAsyncLocalSocketConnectOperationsocket) | Internal socket.  |
| `final`  | [status](#NetworkAsyncLocalSocketConnectOperationstatus) | Internal connection status.  |


### Network.AsyncLocalSocket.ReadOperation

Scheduler operation used to receive data asynchronously.

Instances of this operation are created by [Network.AsyncLocalSocket.read](network.sockets.local#NetworkAsyncLocalSocketread).

The operation asynchronously reads data from the socket and appends it to
the internal receive buffer until the completion predicate returns `true`.

The completion predicate receives the current buffer and determines when
the operation should finish. This allows callers to implement custom read
conditions such as:

* reading a fixed number of bytes
* reading until a delimiter is encountered
* reading until the buffer is non-empty

If the peer closes the connection before the completion condition is
satisfied, the operation completes with the data accumulated so far.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#NetworkAsyncLocalSocketReadOperationcheck) | Checks for the operation completion. The operation succeed if data is availab... |
| `override` `const`  | [get](#NetworkAsyncLocalSocketReadOperationget) | Returns the received data as an instance of `Network.AsyncLocalSocket.ReadOper`... |
| `const`  | [new](#NetworkAsyncLocalSocketReadOperationnew) | Creates a new asynchronous operation to read data from `socket` until the `compl`... |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#NetworkAsyncLocalSocketReadOperationsetup) | Setup the operation by calling the underlying asynchronous read function. Ret... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [buffer](#NetworkAsyncLocalSocketReadOperationbuffer) | Internal read buffer.  |
| `final`  | [completion](#NetworkAsyncLocalSocketReadOperationcompletion) | Internal combination condition.  |
| `@` `const`  | [g_lib](#NetworkAsyncLocalSocketReadOperationg_lib) | Global library handle.  |
| `final`  | [socket](#NetworkAsyncLocalSocketReadOperationsocket) | Internal socket.  |


### Network.AsyncLocalSocket.ReadSomeOperation

Scheduler operation used to receive data asynchronously.

Instances of this operation are created by [Network.AsyncLocalSocket.readSome](network.sockets.local#NetworkAsyncLocalSocketreadSome).

The operation asynchronously reads data from the socket and appends it to
the internal receive buffer until enough data has been received.

If the peer closes the connection before enough data is received, the
operation completes with the data accumulated so far.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#NetworkAsyncLocalSocketReadSomeOperationcheck) | Checks for the operation completion. The operation succeed if data is availab... |
| `override` `const`  | [get](#NetworkAsyncLocalSocketReadSomeOperationget) | Returns the received data as an instance of `Network.AsyncLocalSocket.ReadSome`... |
| `const`  | [new](#NetworkAsyncLocalSocketReadSomeOperationnew) | Creates a new asynchronous operation to read at most `count` bytes of data from ``... |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#NetworkAsyncLocalSocketReadSomeOperationsetup) | Setup the operation by calling the underlying asynchronous read function. Ret... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [buffer](#NetworkAsyncLocalSocketReadSomeOperationbuffer) | Internal read buffer.  |
| `final`  | [count](#NetworkAsyncLocalSocketReadSomeOperationcount) | Internal expected byte count.  |
| `@` `const`  | [g_lib](#NetworkAsyncLocalSocketReadSomeOperationg_lib) | Global library handle.  |
| `final`  | [socket](#NetworkAsyncLocalSocketReadSomeOperationsocket) | Internal socket.  |


### Network.AsyncLocalSocket.WriteOperation

Scheduler operation used to send data asynchronously.

Instances of this operation are created by [Network.AsyncLocalSocket.write](network.sockets.local#NetworkAsyncLocalSocketwrite).

The operation asynchronously sends the provided [Serializer.DataStream](serializer.data-stream#SerializerDataStream)
using the socket.

Because network writes may be partial, the operation may perform multiple
asynchronous writes until the entire buffer has been transmitted. The
coroutine is suspended while the operation is in progress and resumes once
the entire buffer has been sent.

Returns an iterator containing `true` and the amount of sent data in
bytes if the data was successfully sent to the peer; otherwise returns
`false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#NetworkAsyncLocalSocketWriteOperationcheck) | Checks for the operation completion. The operation succeed if all the data in... |
| `override` `const`  | [get](#NetworkAsyncLocalSocketWriteOperationget) | Returns an iterator containing `true` and the amount of sent data in bytes if t... |
| `const`  | [new](#NetworkAsyncLocalSocketWriteOperationnew) | Creates a new asynchronous operation to send the data provided by `buffer` to `s`... |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#NetworkAsyncLocalSocketWriteOperationsetup) | Setup the operation by calling the underlying asynchronous write function. Re... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [buffer](#NetworkAsyncLocalSocketWriteOperationbuffer) | Internal write buffer.  |
| `final`  | [count](#NetworkAsyncLocalSocketWriteOperationcount) | Internal sent byte counter.  |
| `@` `const`  | [g_lib](#NetworkAsyncLocalSocketWriteOperationg_lib) | Global library handle.  |
| `final`  | [socket](#NetworkAsyncLocalSocketWriteOperationsocket) | Internal socket.  |
| `final`  | [status](#NetworkAsyncLocalSocketWriteOperationstatus) | Internal write status.  |


### Network.LocalSocket

This class provides an awaitable socket communication mechanism that trigger an event when data become available on
the read part and can be used to performe inter-process communication.

#### Inherits

* [Network.Socket](network.socket#NetworkSocket)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [accept](#NetworkLocalSocketaccept) | Returns a new end point initialized for the next waiting connection if any; o... |
| `const`  | [asyncOn](#NetworkLocalSocketasyncOn) | Returns a new instance of `Network.LocalSocket.Network.AsyncLocalSocket` initia... |
| `override` `const`  | [close](#NetworkLocalSocketclose) | Closes the communication with the peer if the socket was in the `Network.Local`... |
| `const`  | [connect](#NetworkLocalSocketconnect) | Attempts to make a connection to the device identified by the `endpoint` parame... |
| `override` `const`  | [getSocketOption](#NetworkLocalSocketgetSocketOption) | Returns the value of the socket option described by `option`. The `option` parame... |
| `const`  | [listen](#NetworkLocalSocketlisten) | Tells the socket to listen for incoming connections from `endpoint`. Returns `true`... |
| `const`  | [read](#NetworkLocalSocketread) | Returns all available data received from the peer as an instance of `Network.L`... |
| `const`  | [readSome](#NetworkLocalSocketreadSome) | Returns at most `count` bytes of data received from the peer as an instance of ``... |
| `override` `const`  | [setNonBlocking](#NetworkLocalSocketsetNonBlocking) | Sets the non blocking mode of the socket to `enabled`. Returns `true` if the mode... |
| `override` `const`  | [setSocketOption](#NetworkLocalSocketsetSocketOption) | Sets the value of the socket option described by `option` to `value`. The `option` ... |
| `const`  | [write](#NetworkLocalSocketwrite) | Sends the data described by the `data` parameter to the peer. The `data` paramete... |

#### Package members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `const`  | [getObjectData](#NetworkLocalSocketgetObjectData) | Returns the internal object data.  |
| `final` `const`  | [setObjectData](#NetworkLocalSocketsetObjectData) | Sets the internal object data to `d_ptr`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#NetworkLocalSocketd_ptr) | Object data.  |
| `@` `const`  | [g_lib](#NetworkLocalSocketg_lib) | Global library handle.  |



## Descriptions

### Network.AsyncLocalSocket.AcceptOperation.check

`def (self, result)`

Checks for the operation completion. The operation succeed if a connection is accepted.
It fails on error.

### Network.AsyncLocalSocket.AcceptOperation.client

`none`

Internal accepted client connection socket.

### Network.AsyncLocalSocket.AcceptOperation.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.AsyncLocalSocket.AcceptOperation.get

`def (self)`

Returns the accepted socket or `none` if no connection was established.

### Network.AsyncLocalSocket.AcceptOperation.new

`def (self, socket)`

Creates a new asynchronous operation to accept a pending connection on `socket`.

### Network.AsyncLocalSocket.AcceptOperation.scheduler

`null`

Internal scheduler.

### Network.AsyncLocalSocket.AcceptOperation.setup

`def (self, scheduler)`

Setup the operation by calling the underlying asynchronous accept function. Returns the internal object data
of the operation. The operation will be completed using `scheduler`.

### Network.AsyncLocalSocket.AcceptOperation.socket

`null`

Internal socket.

### Network.AsyncLocalSocket.ConnectOperation.check

`def (self, result)`

Checks for the operation completion. The operation succeed if the underlying socket enter the
[Network.Socket.State.Connected](network.socket#NetworkSocketStateConnected) state. It fails on error.

### Network.AsyncLocalSocket.ConnectOperation.endpoint

`null`

Internal endpoint.

### Network.AsyncLocalSocket.ConnectOperation.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.AsyncLocalSocket.ConnectOperation.get

`def (self)`

Returns `true` if the connection was correctly established; otherwise returns `false`.

### Network.AsyncLocalSocket.ConnectOperation.new

`def (self, socket, endpoint)`

Creates a new asynchronous operation to wait for `socket` connection.

### Network.AsyncLocalSocket.ConnectOperation.setup

`def (self, scheduler)`

Setup the operation by calling the underlying asynchronous connect function. Returns the internal object data
of the operation. The operation will be completed using `scheduler`.

### Network.AsyncLocalSocket.ConnectOperation.socket

`null`

Internal socket.

### Network.AsyncLocalSocket.ConnectOperation.status

`none`

Internal connection status.

### Network.AsyncLocalSocket.ReadOperation.buffer

`null`

Internal read buffer.

### Network.AsyncLocalSocket.ReadOperation.check

`def (self, result)`

Checks for the operation completion. The operation succeed if data is available and the completion
predicate returns `true` for the current read buffer. It fails on error.

### Network.AsyncLocalSocket.ReadOperation.completion

`null`

Internal combination condition.

### Network.AsyncLocalSocket.ReadOperation.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.AsyncLocalSocket.ReadOperation.get

`def (self)`

Returns the received data as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

### Network.AsyncLocalSocket.ReadOperation.new

`def (self, socket, completion)`

Creates a new asynchronous operation to read data from `socket` until the `completion` predicate
returns `true`.

The `completion` parameter is a function that receives the current
receive buffer and returns `true` when the operation should complete.

### Network.AsyncLocalSocket.ReadOperation.setup

`def (self, scheduler)`

Setup the operation by calling the underlying asynchronous read function. Returns the internal object data
of the operation. The operation will be completed using `scheduler`.

### Network.AsyncLocalSocket.ReadOperation.socket

`null`

Internal socket.

### Network.AsyncLocalSocket.ReadSomeOperation.buffer

`null`

Internal read buffer.

### Network.AsyncLocalSocket.ReadSomeOperation.check

`def (self, result)`

Checks for the operation completion. The operation succeed if data is available and the completion
predicate returns `true` for the current read buffer. It fails on error.

### Network.AsyncLocalSocket.ReadSomeOperation.count

`null`

Internal expected byte count.

### Network.AsyncLocalSocket.ReadSomeOperation.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.AsyncLocalSocket.ReadSomeOperation.get

`def (self)`

Returns the received data as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

### Network.AsyncLocalSocket.ReadSomeOperation.new

`def (self, socket, count)`

Creates a new asynchronous operation to read at most `count` bytes of data from `socket`.

### Network.AsyncLocalSocket.ReadSomeOperation.setup

`def (self, scheduler)`

Setup the operation by calling the underlying asynchronous read function. Returns the internal object data
of the operation. The operation will be completed using `scheduler`.

### Network.AsyncLocalSocket.ReadSomeOperation.socket

`null`

Internal socket.

### Network.AsyncLocalSocket.WriteOperation.buffer

`null`

Internal write buffer.

### Network.AsyncLocalSocket.WriteOperation.check

`def (self, result)`

Checks for the operation completion. The operation succeed if all the data in the buffer is sent.
It fails on error.

### Network.AsyncLocalSocket.WriteOperation.count

`0`

Internal sent byte counter.

### Network.AsyncLocalSocket.WriteOperation.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.AsyncLocalSocket.WriteOperation.get

`def (self)`

Returns an iterator containing `true` and the amount of sent data in bytes if the data was successfully
sent to the peer; otherwise returns `false`.

### Network.AsyncLocalSocket.WriteOperation.new

`def (self, socket, buffer)`

Creates a new asynchronous operation to send the data provided by `buffer` to `socket`.

### Network.AsyncLocalSocket.WriteOperation.setup

`def (self, scheduler)`

Setup the operation by calling the underlying asynchronous write function. Returns the internal object data
of the operation. The operation will be completed using `scheduler`.

### Network.AsyncLocalSocket.WriteOperation.socket

`null`

Internal socket.

### Network.AsyncLocalSocket.WriteOperation.status

`false`

Internal write status.

### Network.AsyncLocalSocket.accept

`def (self)`

Waits asynchronously for the next incoming connection.

The current coroutine is suspended until a client connection becomes
available or an error occurs.

Returns a new socket instance representing the accepted client
connection.

The socket must be in the [Network.Socket.State.Listening](network.socket#NetworkSocketStateListening) state.

The returned socket is already initialized and ready for I/O
operations.

An instance of [Exception.SocketError](exception.network#ExceptionSocketError) is raised if the accept
operation fails.

### Network.AsyncLocalSocket.connect

`def (self, endpoint)`

Attempts to establish a connection to the remote device identified by `endpoint` asynchronously.

This method suspends the current coroutine until the connection attempt either succeeds or fails.

Returns `true` if the connection was successfully established; otherwise returns `false`.

On success, the socket should enter the [Network.Socket.State.Connected](network.socket#NetworkSocketStateConnected) state.

On failure, the socket should enter the [Network.Socket.State.Error](network.socket#NetworkSocketStateError) state.

### Network.AsyncLocalSocket.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.AsyncLocalSocket.getObjectData

`def (self)`

Returns the internal object data.

### Network.AsyncLocalSocket.listen

`def (self, endpoint)`

Tells the socket to listen for incoming connections from `endpoint`. Returns `true` on success; otherwise
returns `false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.AsyncLocalSocket.read

`def (buffer)`

### Network.AsyncLocalSocket.readSome

`def (self, count)`

Asynchronously receives at most `count` bytes of data from the peer.

The operation suspends the current coroutine until new data becomes
available.

Returns the received data as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

If the peer closes the connection before the completion condition
is met, the returned buffer may contain fewer bytes than expected.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.AsyncLocalSocket.setObjectData

`def (self, d_ptr)`

Sets the internal object data to `d_ptr`.

### Network.AsyncLocalSocket.write

`def (self, data)`

Asynchronously sends the data described by `data` to the peer.

The `data` parameter must be an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

The operation suspends the current coroutine until all bytes have been
written or an error occurs. Partial writes may occur internally and
the operation will continue sending the remaining data until the buffer
is empty.

Returns an iterator containing `true` and the amount of sent data in
bytes if the data was successfully sent to the peer; otherwise returns
`false`.

The socket must be in the [Network.Socket.State.Connected](network.socket#NetworkSocketStateConnected) state.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.LocalSocket.accept

`def (self)`

Returns a new end point initialized for the next waiting connection
if any; otherwise returns `none`. The waiting connection will then
be accepted and dequeued.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.LocalSocket.asyncOn

`def (self, scheduler)`

Returns a new instance of [Network.AsyncLocalSocket](network.sockets.local#NetworkAsyncLocalSocket) initialized with the current socket and the `scheduler`
parameter.

### Network.LocalSocket.close

`def (self)`

Closes the communication with the peer if the socket was in the [Network.Socket.State.Connected](network.socket#NetworkSocketStateConnected) state or
stops listening if the socket was in the [Network.Socket.State.Listening](network.socket#NetworkSocketStateListening) state.

On success, the socket enter the [Network.Socket.State.Closed](network.socket#NetworkSocketStateClosed) state.

> [!NOTE]
> On Windows, closing the socket can discard the data that was not yet sent to the peer if the system does
> not support UNIX sockets. The application should ensure that all data is sent before closing the socket.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.LocalSocket.connect

`def (self, endpoint)`

Attempts to make a connection to the device identified by the `endpoint` parameter. Returns `true` if
connection succeed or if the connection request was successfully sent and is waiting for acknowledgment;
otherwise returns `false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.LocalSocket.d_ptr

`null`

Object data.

### Network.LocalSocket.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.LocalSocket.getObjectData

`def (self)`

Returns the internal object data.

### Network.LocalSocket.getSocketOption

`def (self, % option)`

Returns the value of the socket option described by `option`. The `option` parameter must be a value of the
[Network.LocalSocketOption](network.sockets.local#NetworkLocalSocketOption) enum.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.LocalSocket.listen

`def (self, endpoint)`

Tells the socket to listen for incoming connections from `endpoint`. Returns `true` on success; otherwise
returns `false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.LocalSocket.read

`def (self)`

Returns all available data received from the peer as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream) or `none` if no
data is available.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.LocalSocket.readSome

`def (self, count)`

Returns at most `count` bytes of data received from the peer as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream) or
`none` if no data is available.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.LocalSocket.setNonBlocking

`def (self, enabled)`

Sets the non blocking mode of the socket to `enabled`. Returns `true` if the mode was successfully changed;
otherwise returns `false`.

### Network.LocalSocket.setObjectData

`def (self, d_ptr)`

Sets the internal object data to `d_ptr`.

### Network.LocalSocket.setSocketOption

`def (self, % option, value)`

Sets the value of the socket option described by `option` to `value`. The `option` parameter must be a value
of the [Network.LocalSocketOption](network.sockets.local#NetworkLocalSocketOption) enum.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.LocalSocket.write

`def (self, data)`

Sends the data described by the `data` parameter to the peer. The `data` parameter must be an instance of
[Serializer.DataStream](serializer.data-stream#SerializerDataStream). Returns an iterator containing `true` and the amount of sent data in bytes if the
data was successfully sent to the peer; otherwise returns `false`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

