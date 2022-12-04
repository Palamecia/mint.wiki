# Package `Network`

## Description

The `Network` package provides the abstractions and transports used to build
networked applications in Mint.

It is organized around three main layers:

* The [Network.Endpoint](network.endpoint#NetworkEndpoint) abstraction describes peer addresses and the
protocol-specific information needed to reach them.
* The [Network.Socket](network.socket#NetworkSocket) abstraction represents a transport endpoint for a
specific protocol family such as TCP or UDP.
* The [Network.Channel](network.channel#NetworkChannel) and [Network.EventChannel](network.channel#NetworkEventChannel) classes expose message-based
communication over a socket. The synchronous channel is appropriate for
direct use, while the event channel integrates with the runtime scheduler for
asynchronous I/O.

The package also provides protocol-specific client and server classes for layers
5 to 7 of the OSI model, together with polling and runtime integration helpers.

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

* [[Network.Ftp|Package Network.Ftp]]
* [[Network.Http|Package Network.Http]]
* [[Network.JsonRpc|Package Network.JsonRpc]]

## Enums

* [Network.IpSocketOption](network.sockets.ip#NetworkIpSocketOption)
* [Network.IpV4SocketOption](network.sockets.ip#NetworkIpV4SocketOption)
* [Network.IpV6SocketOption](network.sockets.ip#NetworkIpV6SocketOption)
* [Network.LocalSocketOption](network.sockets.local#NetworkLocalSocketOption)
* [Network.PollEvent](network.poller#NetworkPollEvent)
* [Network.SocketOption](network.socket#NetworkSocketOption)
* [Network.TcpSocketOption](network.sockets.tcp#NetworkTcpSocketOption)

## Classes

* [Network.AsyncChannel](network.channel#NetworkAsyncChannel)
* [Network.AsyncDataSerializer](network.serializers.data#NetworkAsyncDataSerializer)
* [Network.AsyncDatagramSerializer](network.serializers.datagram#NetworkAsyncDatagramSerializer)
* [Network.AsyncIpSocket](network.sockets.ip#NetworkAsyncIpSocket)
* [Network.AsyncLocalSocket](network.sockets.local#NetworkAsyncLocalSocket)
* [Network.AsyncServerSerializer](network.serializers.server#NetworkAsyncServerSerializer)
* [Network.AsyncSocket](network.socket#NetworkAsyncSocket)
* [Network.AsyncTcpSocket](network.sockets.tcp#NetworkAsyncTcpSocket)
* [Network.AsyncTextSerializer](network.serializers.text#NetworkAsyncTextSerializer)
* [Network.AsyncUdpSocket](network.sockets.udp#NetworkAsyncUdpSocket)
* [Network.Channel](network.channel#NetworkChannel)
* [Network.DataSerializer](network.serializers.data#NetworkDataSerializer)
* [Network.Datagram](network.serializers.datagram#NetworkDatagram)
* [Network.DatagramSerializer](network.serializers.datagram#NetworkDatagramSerializer)
* [Network.Endpoint](network.endpoint#NetworkEndpoint)
* [Network.EventChannel](network.channel#NetworkEventChannel)
* [Network.IpEndpoint](network.endpoints.ip#NetworkIpEndpoint)
* [Network.IpSocket](network.sockets.ip#NetworkIpSocket)
* [Network.IpV4MulticastGroup](network.sockets.ip#NetworkIpV4MulticastGroup)
* [Network.IpV4MulticastSourceGroup](network.sockets.ip#NetworkIpV4MulticastSourceGroup)
* [Network.IpV6MulticastGroup](network.sockets.ip#NetworkIpV6MulticastGroup)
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

