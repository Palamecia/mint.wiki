# Module `network`

## Description

This module provides the core abstractions used to interact with a network.

It is organized around three main layers:

* The [Network.Endpoint](network.endpoint#NetworkEndpoint) abstraction describes a network peer address and the
protocol-specific information required to reach it.
* The [Network.Socket](network.socket#NetworkSocket) abstraction represents a transport endpoint for a
specific protocol family such as TCP or UDP.
* The [Network.Channel](network.channel#NetworkChannel) and [Network.EventChannel](network.channel#NetworkEventChannel) classes expose message-based
communication over a socket. The synchronous channel is suitable for direct
operation, while the event channel integrates with the runtime scheduler for
asynchronous I/O.

The module also provides protocol-specific client and server classes for layers
5 to 7 of the OSI model, such as HTTP and JSON-RPC, together with polling and
scheduler integration helpers.

```mn
load network.poller
load network.sockets.tcp
load network.endpoints.ip
load network.protocols.http.client

if let client = Network.Http.Client(Network.TcpSocket()) {
    client.onMessage = def (self, channel) {
        sendToBrowser(self.read())
    }

    client.connect(Network.IpEndpoint(serverHost, serverPort))

    let poller = Network.Poller()
    poller.watch(client)
    while running {
        poller.poll()
    }

    client.close()
}
```

## Packages

* [[Network|Package Network]]
* [[Network.Ftp|Package Network.Ftp]]
* [[Network.Http|Package Network.Http]]
* [[Network.JsonRpc|Package Network.JsonRpc]]

## Enums

* [Network.IpSocketOption](network.sockets.ip#NetworkIpSocketOption)
* [Network.IpV4SocketOption](network.sockets.ip#NetworkIpV4SocketOption)
* [Network.IpV6SocketOption](network.sockets.ip#NetworkIpV6SocketOption)
* [Network.LocalSocketOption](network.sockets.local#NetworkLocalSocketOption)
* [Network.PollEvent](network.poller#NetworkPollEvent)
* [Network.Socket.IOStatus](network.socket#NetworkSocketIOStatus)
* [Network.Socket.State](network.socket#NetworkSocketState)
* [Network.SocketOption](network.socket#NetworkSocketOption)
* [Network.TcpSocketOption](network.sockets.tcp#NetworkTcpSocketOption)

## Classes

* [Network.AsyncChannel](network.channel#NetworkAsyncChannel)
* [Network.AsyncDataSerializer](network.serializers.data#NetworkAsyncDataSerializer)
* [Network.AsyncDatagramSerializer](network.serializers.datagram#NetworkAsyncDatagramSerializer)
* [Network.AsyncIpSocket](network.sockets.ip#NetworkAsyncIpSocket)
* [Network.AsyncLocalSocket](network.sockets.local#NetworkAsyncLocalSocket)
* [Network.AsyncLocalSocket.AcceptOperation](network.sockets.local#NetworkAsyncLocalSocketAcceptOperation)
* [Network.AsyncLocalSocket.ConnectOperation](network.sockets.local#NetworkAsyncLocalSocketConnectOperation)
* [Network.AsyncLocalSocket.ReadOperation](network.sockets.local#NetworkAsyncLocalSocketReadOperation)
* [Network.AsyncLocalSocket.ReadSomeOperation](network.sockets.local#NetworkAsyncLocalSocketReadSomeOperation)
* [Network.AsyncLocalSocket.WriteOperation](network.sockets.local#NetworkAsyncLocalSocketWriteOperation)
* [Network.AsyncServerSerializer](network.serializers.server#NetworkAsyncServerSerializer)
* [Network.AsyncSocket](network.socket#NetworkAsyncSocket)
* [Network.AsyncTcpSocket](network.sockets.tcp#NetworkAsyncTcpSocket)
* [Network.AsyncTcpSocket.AcceptOperation](network.sockets.tcp#NetworkAsyncTcpSocketAcceptOperation)
* [Network.AsyncTcpSocket.ConnectOperation](network.sockets.tcp#NetworkAsyncTcpSocketConnectOperation)
* [Network.AsyncTcpSocket.ReadOperation](network.sockets.tcp#NetworkAsyncTcpSocketReadOperation)
* [Network.AsyncTcpSocket.ReadSomeOperation](network.sockets.tcp#NetworkAsyncTcpSocketReadSomeOperation)
* [Network.AsyncTcpSocket.WriteOperation](network.sockets.tcp#NetworkAsyncTcpSocketWriteOperation)
* [Network.AsyncTextSerializer](network.serializers.text#NetworkAsyncTextSerializer)
* [Network.AsyncUdpSocket](network.sockets.udp#NetworkAsyncUdpSocket)
* [Network.AsyncUdpSocket.ReadFromOperation](network.sockets.udp#NetworkAsyncUdpSocketReadFromOperation)
* [Network.AsyncUdpSocket.ReadOperation](network.sockets.udp#NetworkAsyncUdpSocketReadOperation)
* [Network.AsyncUdpSocket.WriteOperation](network.sockets.udp#NetworkAsyncUdpSocketWriteOperation)
* [Network.AsyncUdpSocket.WriteToOperation](network.sockets.udp#NetworkAsyncUdpSocketWriteToOperation)
* [Network.Channel](network.channel#NetworkChannel)
* [Network.DataSerializer](network.serializers.data#NetworkDataSerializer)
* [Network.Datagram](network.serializers.datagram#NetworkDatagram)
* [Network.DatagramSerializer](network.serializers.datagram#NetworkDatagramSerializer)
* [Network.Endpoint](network.endpoint#NetworkEndpoint)
* [Network.EventChannel](network.channel#NetworkEventChannel)
* [Network.EventChannel.DataQueue](network.channel#NetworkEventChannelDataQueue)
* [Network.Ftp.Client](network.protocols.ftp.client#NetworkFtpClient)
* [Network.Http.AbstractRequestHandler](network.protocols.http.server#NetworkHttpAbstractRequestHandler)
* [Network.Http.AsyncClient](network.protocols.http.client#NetworkHttpAsyncClient)
* [Network.Http.AsyncRequestHandler](network.protocols.http.server#NetworkHttpAsyncRequestHandler)
* [Network.Http.AsyncSerializer](network.protocols.http.serializer#NetworkHttpAsyncSerializer)
* [Network.Http.AsyncServer](network.protocols.http.server#NetworkHttpAsyncServer)
* [Network.Http.AsyncStaticResolver](network.protocols.http.server#NetworkHttpAsyncStaticResolver)
* [Network.Http.Client](network.protocols.http.client#NetworkHttpClient)
* [Network.Http.ClientConfiguration](network.protocols.http.client#NetworkHttpClientConfiguration)
* [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage)
* [Network.Http.RequestHandler](network.protocols.http.server#NetworkHttpRequestHandler)
* [Network.Http.Resolver](network.protocols.http.server#NetworkHttpResolver)
* [Network.Http.Router](network.protocols.http.server#NetworkHttpRouter)
* [Network.Http.Serializer](network.protocols.http.serializer#NetworkHttpSerializer)
* [Network.Http.Server](network.protocols.http.server#NetworkHttpServer)
* [Network.Http.ServerConfiguration](network.protocols.http.server#NetworkHttpServerConfiguration)
* [Network.Http.StaticResolver](network.protocols.http.server#NetworkHttpStaticResolver)
* [Network.IpEndpoint](network.endpoints.ip#NetworkIpEndpoint)
* [Network.IpSocket](network.sockets.ip#NetworkIpSocket)
* [Network.IpV4MulticastGroup](network.sockets.ip#NetworkIpV4MulticastGroup)
* [Network.IpV4MulticastSourceGroup](network.sockets.ip#NetworkIpV4MulticastSourceGroup)
* [Network.IpV6MulticastGroup](network.sockets.ip#NetworkIpV6MulticastGroup)
* [Network.JsonRpc.AbstractRequestHandler](network.protocols.json-rpc.server#NetworkJsonRpcAbstractRequestHandler)
* [Network.JsonRpc.AsyncClient](network.protocols.json-rpc.client#NetworkJsonRpcAsyncClient)
* [Network.JsonRpc.AsyncRequestHandler](network.protocols.json-rpc.server#NetworkJsonRpcAsyncRequestHandler)
* [Network.JsonRpc.AsyncSerializer](network.protocols.json-rpc.serializer#NetworkJsonRpcAsyncSerializer)
* [Network.JsonRpc.AsyncServer](network.protocols.json-rpc.server#NetworkJsonRpcAsyncServer)
* [Network.JsonRpc.Client](network.protocols.json-rpc.client#NetworkJsonRpcClient)
* [Network.JsonRpc.ClientConfiguration](network.protocols.json-rpc.client#NetworkJsonRpcClientConfiguration)
* [Network.JsonRpc.Exception](network.protocols.json-rpc.exception#NetworkJsonRpcException)
* [Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage)
* [Network.JsonRpc.RequestHandler](network.protocols.json-rpc.server#NetworkJsonRpcRequestHandler)
* [Network.JsonRpc.Serializer](network.protocols.json-rpc.serializer#NetworkJsonRpcSerializer)
* [Network.JsonRpc.Server](network.protocols.json-rpc.server#NetworkJsonRpcServer)
* [Network.JsonRpc.ServerConfiguration](network.protocols.json-rpc.server#NetworkJsonRpcServerConfiguration)
* [Network.LocalEndpoint](network.endpoints.local#NetworkLocalEndpoint)
* [Network.LocalSocket](network.sockets.local#NetworkLocalSocket)
* [Network.PollDescriptor](network.poller#NetworkPollDescriptor)
* [Network.Poller](network.poller#NetworkPoller)
* [Network.ServerSerializer](network.serializers.server#NetworkServerSerializer)
* [Network.Socket](network.socket#NetworkSocket)
* [Network.SocketLinger](network.socket#NetworkSocketLinger)
* [Network.SocketTime](network.socket#NetworkSocketTime)
* [Network.StdioEndpoint](network.endpoints.stdio#NetworkStdioEndpoint)
* [Network.StdioSocket](network.sockets.stdio#NetworkStdioSocket)
* [Network.TcpSocket](network.sockets.tcp#NetworkTcpSocket)
* [Network.TextSerializer](network.serializers.text#NetworkTextSerializer)
* [Network.UdpSocket](network.sockets.udp#NetworkUdpSocket)

## Constants

* [Network.Http.Status](network.protocols.http.message#NetworkHttpStatus)
* [Network.JsonRpc.ErrorCode](network.protocols.json-rpc.exception#NetworkJsonRpcErrorCode)

## Functions

* [Network.JsonRpc.InternalError](network.protocols.json-rpc.exception#NetworkJsonRpcInternalError)
* [Network.JsonRpc.InvalidParams](network.protocols.json-rpc.exception#NetworkJsonRpcInvalidParams)
* [Network.JsonRpc.InvalidRequest](network.protocols.json-rpc.exception#NetworkJsonRpcInvalidRequest)
* [Network.JsonRpc.MethodNotFound](network.protocols.json-rpc.exception#NetworkJsonRpcMethodNotFound)
* [Network.JsonRpc.ParseError](network.protocols.json-rpc.exception#NetworkJsonRpcParseError)
* [Network.JsonRpc.RequestCancelled](network.protocols.json-rpc.exception#NetworkJsonRpcRequestCancelled)
* [Network.JsonRpc.ServerError](network.protocols.json-rpc.exception#NetworkJsonRpcServerError)

