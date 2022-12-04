# Module `network.sockets`

## Description

This module describes how to implement a network socket in Mint.

A concrete socket implementation should inherit [Network.Socket](network.socket#NetworkSocket) and provide
standard lifecycle methods that the higher-level channel and protocol classes
expect. The implementation owns the low-level handle and updates the socket
state as operations progress.

> [!WARNING]
> The constructor of a socket implementation must call the base constructor
> before any other operation.
> 
> ```mn
> class MySocketClass : Network.Socket {
>     const def new(self, ...) {
>         Network.Socket.new(self)
>         // initialize the low-level handle and state
>     }
> }
> ```

A typical implementation provides the following methods:

- `connect` and `finalizeConnection` to establish or complete a client connection.
- `read` and `write` to exchange data as instances of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).
- `bind`, `listen`, and `accept` to prepare the socket as a server and accept incoming peers.
- `shutdown` and `close` to shut the socket down cleanly.
- `getHandle`, `isNonBlocking`, and `setNonBlocking` to expose the low-level handle and readiness behavior.

The implementation should also update the socket state with [Network.Socket.State](network.socket#NetworkSocketState)
and raise [Exception.SocketError](exception.network#ExceptionSocketError) on failures so higher-level wrappers such as
[Network.Channel](network.channel#NetworkChannel), [Network.AsyncChannel](network.channel#NetworkAsyncChannel), and [Network.EventChannel](network.channel#NetworkEventChannel) can react
appropriately to the result.

## Packages

* [[Network|Package Network]]

## Enums

* [Network.IpSocketOption](network.sockets.ip#NetworkIpSocketOption)
* [Network.IpV4SocketOption](network.sockets.ip#NetworkIpV4SocketOption)
* [Network.IpV6SocketOption](network.sockets.ip#NetworkIpV6SocketOption)
* [Network.LocalSocketOption](network.sockets.local#NetworkLocalSocketOption)
* [Network.TcpSocketOption](network.sockets.tcp#NetworkTcpSocketOption)

## Classes

* [Network.AsyncIpSocket](network.sockets.ip#NetworkAsyncIpSocket)
* [Network.AsyncLocalSocket](network.sockets.local#NetworkAsyncLocalSocket)
* [Network.AsyncLocalSocket.AcceptOperation](network.sockets.local#NetworkAsyncLocalSocketAcceptOperation)
* [Network.AsyncLocalSocket.ConnectOperation](network.sockets.local#NetworkAsyncLocalSocketConnectOperation)
* [Network.AsyncLocalSocket.ReadOperation](network.sockets.local#NetworkAsyncLocalSocketReadOperation)
* [Network.AsyncLocalSocket.ReadSomeOperation](network.sockets.local#NetworkAsyncLocalSocketReadSomeOperation)
* [Network.AsyncLocalSocket.WriteOperation](network.sockets.local#NetworkAsyncLocalSocketWriteOperation)
* [Network.AsyncTcpSocket](network.sockets.tcp#NetworkAsyncTcpSocket)
* [Network.AsyncTcpSocket.AcceptOperation](network.sockets.tcp#NetworkAsyncTcpSocketAcceptOperation)
* [Network.AsyncTcpSocket.ConnectOperation](network.sockets.tcp#NetworkAsyncTcpSocketConnectOperation)
* [Network.AsyncTcpSocket.ReadOperation](network.sockets.tcp#NetworkAsyncTcpSocketReadOperation)
* [Network.AsyncTcpSocket.ReadSomeOperation](network.sockets.tcp#NetworkAsyncTcpSocketReadSomeOperation)
* [Network.AsyncTcpSocket.WriteOperation](network.sockets.tcp#NetworkAsyncTcpSocketWriteOperation)
* [Network.AsyncUdpSocket](network.sockets.udp#NetworkAsyncUdpSocket)
* [Network.AsyncUdpSocket.ReadFromOperation](network.sockets.udp#NetworkAsyncUdpSocketReadFromOperation)
* [Network.AsyncUdpSocket.ReadOperation](network.sockets.udp#NetworkAsyncUdpSocketReadOperation)
* [Network.AsyncUdpSocket.WriteOperation](network.sockets.udp#NetworkAsyncUdpSocketWriteOperation)
* [Network.AsyncUdpSocket.WriteToOperation](network.sockets.udp#NetworkAsyncUdpSocketWriteToOperation)
* [Network.IpSocket](network.sockets.ip#NetworkIpSocket)
* [Network.IpV4MulticastGroup](network.sockets.ip#NetworkIpV4MulticastGroup)
* [Network.IpV4MulticastSourceGroup](network.sockets.ip#NetworkIpV4MulticastSourceGroup)
* [Network.IpV6MulticastGroup](network.sockets.ip#NetworkIpV6MulticastGroup)
* [Network.LocalSocket](network.sockets.local#NetworkLocalSocket)
* [Network.StdioSocket](network.sockets.stdio#NetworkStdioSocket)
* [Network.TcpSocket](network.sockets.tcp#NetworkTcpSocket)
* [Network.UdpSocket](network.sockets.udp#NetworkUdpSocket)

