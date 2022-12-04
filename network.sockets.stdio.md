# Module `network.sockets.stdio`

## Description

`load network.sockets.stdio`

This module provides the [Network.StdioSocket](network.sockets.stdio#NetworkStdioSocket) class which provides inter-process communication over stdio.

## Packages

* [[Network|Package Network]]

## Classes

### Network.StdioSocket

This class provides an awaitable socket communication mechanism that trigger an event when data become available on
the read part and can be used to performe inter-process communication.

> This type is not copyable

#### Inherits

* [Network.Socket](network.socket#NetworkSocket)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [bind](#NetworkStdioSocketbind) | Binds the socket to the peer described by `endpoint`. The `endpoint` parameter sh... |
| `override` `const`  | [close](#NetworkStdioSocketclose) | Closes the communication with the peer if the socket was in the `Network.Stdio`... |
| `const`  | [read](#NetworkStdioSocketread) | Returns the data contained in the read end of the socket. The socket's data i... |
| `const`  | [readSome](#NetworkStdioSocketreadSome) | Returns at most `count` bytes of data contained in the read end of the socket. ... |
| `const`  | [write](#NetworkStdioSocketwrite) | Writes the `data` on the write end of the socket.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [g_lib](#NetworkStdioSocketg_lib) | Global library handle.  |
| `final`  | [readHandle](#NetworkStdioSocketreadHandle) | Internal read handle.  |
| `final`  | [writeHandle](#NetworkStdioSocketwriteHandle) | Internal write handle.  |



## Descriptions

### Network.StdioSocket.bind

`def (self, endpoint)`

Binds the socket to the peer described by `endpoint`. The `endpoint` parameter should be an instance of
[Network.StdioEndpoint](network.endpoints.stdio#NetworkStdioEndpoint).

### Network.StdioSocket.close

`def (self)`

Closes the communication with the peer if the socket was in the [Network.Socket.State.Connected](network.socket#NetworkSocketStateConnected) state or
stops listening if the socket was in the [Network.Socket.State.Listening](network.socket#NetworkSocketStateListening) state.

On success, the socket enter the [Network.Socket.State.Closed](network.socket#NetworkSocketStateClosed) state.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.StdioSocket.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.StdioSocket.read

`def (self)`

Returns the data contained in the read end of the socket.

The socket's data is contained in an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

### Network.StdioSocket.readHandle

`none`

Internal read handle.

### Network.StdioSocket.readSome

`def (self, count)`

Returns at most `count` bytes of data contained in the read end of the socket.

The socket's data is contained in an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

### Network.StdioSocket.write

`def (self, data)`

Writes the `data` on the write end of the socket.

### Network.StdioSocket.writeHandle

`none`

Internal write handle.

