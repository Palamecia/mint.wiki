# Description

This module provides classes and functions to interacte with a network.

It provides 3 main classes :
* The [Network.EndPoint](network.endpoint#NetworkEndPoint) interface allow to describe a network endpoint by
providing informations used to access a device using a set of specific protocols
of the layers 1 to 4 of the OSI model.
* The [Network.Channel](network.channel#NetworkChannel) class handle asynchronous exchanges with a device. This
device is described by an instance of [Network.EndPoint](network.endpoint#NetworkEndPoint) or a derived class.
* The [Network.Scheduler](network.scheduler#NetworkScheduler) class synchronize exchanges. It manages a set of channels
described by an instance of [Network.Channel](network.channel#NetworkChannel) or a derived class and can work
synchronously or asynchronously using a thread.

It also provides a set of protocol specific client and server classes that
implement the layers 5 to 7 of the OSI model. That allow basic communication
with a device using a specific protocol.

Example:
```mint
load network.scheduler
load network.endpoints.tcpip
load network.protocol.http.client

Network.Scheduler.instance().startSynchronizationLoop()

if client = Network.Http.Client(Network.TcpIp(server_host, server_port)) {
    client.onMessage = def (self, channel) {
        send_to_browser(self.read())
    }

    client.watch();
    client.connect()

    // ...

    client.unwatch()
    client.close()
}

Network.Scheduler.instance().stopSynchronizationLoop()

```


# Packages

* [[Network|Package Network]]
* [[Network.Ftp|Package Network.Ftp]]
* [[Network.Http|Package Network.Http]]

# Enums

* [Network.EndPoint.IOState](network.endpoint#NetworkEndPointIOState)
* [Network.EndPoint.State](network.endpoint#NetworkEndPointState)
* [Network.Scheduler.PollEvent](network.scheduler#NetworkSchedulerPollEvent)

# Classes

* [Network.Channel](network.channel#NetworkChannel)
* [Network.Channel.DataQueue](network.channel#NetworkChannelDataQueue)
* [Network.DataSerializer](network.serializers.data#NetworkDataSerializer)
* [Network.EndPoint](network.endpoint#NetworkEndPoint)
* [Network.Ftp.Client](network.protocols.ftp.client#NetworkFtpClient)
* [Network.Http.Client](network.protocols.http.client#NetworkHttpClient)
* [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage)
* [Network.Http.Serializer](network.protocols.http.serializer#NetworkHttpSerializer)
* [Network.Http.Server](network.protocols.http.server#NetworkHttpServer)
* [Network.IpEndPoint](network.endpoints.ip#NetworkIpEndPoint)
* [Network.Scheduler](network.scheduler#NetworkScheduler)
* [Network.Scheduler.PollDescriptor](network.scheduler#NetworkSchedulerPollDescriptor)
* [Network.ServerSerializer](network.serializers.server#NetworkServerSerializer)
* [Network.TcpIp](network.endpoints.tcpip#NetworkTcpIp)
* [Network.TextSerializer](network.serializers.text#NetworkTextSerializer)
* [Network.UdpIp](network.endpoints.udpip#NetworkUdpIp)

# Constants

* [Network.Http.Status](network.protocols.http.message#NetworkHttpStatus)

