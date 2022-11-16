# Description

This module provides classes implementing the [Network.EndPoint](network.endpoint#NetworkEndPoint) interface. A
network end point class allows low level communication with a peer device over
a network (layers 1 to 4 of the OSI model).

An end point class must inherit the [Network.EndPoint](network.endpoint#NetworkEndPoint) interface and implement
the following methods :

> **Note**: The constructor of an end point class must call the base class
> constructor before any other operation.
>
> **Example**:
> ```mint
> class MyEndPointClass : Network.EndPoint {
>     const def new(self, ...) {
>         if self = Network.EndPoint.new(self) {
>             // specific initialization
>             return self
>         }
>     }
> }
> ```

## connect

`def connect(self)`

Attempts to make a connection to the remote device. Returns `true` if connection
succed or if the connection request was successfully sent and is waiting for
acknowledgment; otherwise returns `false` . On success, the end point should enter
the [Network.EndPoint.State.Connected](network.endpoint#NetworkEndPointStateConnected) or [Network.EndPoint.State.Connecting](network.endpoint#NetworkEndPointStateConnecting) state.
On error, it should enter the [Network.EndPoint.State.Disconnected](network.endpoint#NetworkEndPointStateDisconnected) state.

## finalizeConnexion

`def finalizeConnexion(self)`

Finalize the connection to the peer. Return `true` if the connection succed;
otherwise returns `false` . On success, the end point should enter the
[Network.EndPoint.State.Connected](network.endpoint#NetworkEndPointStateConnected) state. On error, it should enter the
[Network.EndPoint.State.Disconnected](network.endpoint#NetworkEndPointStateDisconnected) state.

## read

`def read(self)`

Returns all available data received from the peer as an instance of [DataStream](serializer.datastream#DataStream)
or `none` if no data is available. The end point must be in the
[Network.EndPoint.State.Connected](network.endpoint#NetworkEndPointStateConnected) state.

## write

`def write(self, data)`

Sends the data described by the `data` parameter to the peer. The `data` parameter
must be an instance of [DataStream](serializer.datastream#DataStream). Returns `true` if the data was successfully
sent to the peer; otherwise returns `false` . The end point must be in the
[Network.EndPoint.State.Connected](network.endpoint#NetworkEndPointStateConnected) state.

## listen

`def listen(self)`

Tells the end point to listen for incoming connections. Returns `true` on success;
otherwise returns `false` . On success, the end point should enter the
[Network.EndPoint.State.Listening](network.endpoint#NetworkEndPointStateListening) state. On error, it should enter the
[Network.EndPoint.State.Disconnected](network.endpoint#NetworkEndPointStateDisconnected) state.

## accept

`def accept(self)`

Returns a new end point initialized for the next waiting connection if any;
otherwise returns `none` . The waiting connection will then be accepted and
dequeued. The end point must be in the [Network.EndPoint.State.Listening](network.endpoint#NetworkEndPointStateListening) state.

## close

`def close(self)`

Closes the communication with the peer if the end point was in the
[Network.EndPoint.State.Connected](network.endpoint#NetworkEndPointStateConnected) state or stops listening if the end point was
in the [Network.EndPoint.State.Listening](network.endpoint#NetworkEndPointStateListening) state. On success, the end point should
enter the [Network.EndPoint.State.Closed](network.endpoint#NetworkEndPointStateClosed) state.

## getSocket

`def getSocket(const self)`

Returns the end point's socket as a number or `none` if the end point has no socket.

## isNonBlocking

`def isNonBlocking(const self)`

Returns `true` if the end point performs I/O operations without blocking (i.e.
[Network.EndPoint.read](network.endpoint#NetworkEndPointread) or [Network.EndPoint.write](network.endpoint#NetworkEndPointwrite) returns immediately without
waiting for I/O completion); otherwise returns `false` .

## setNonBlocking

`def setNonBlocking(self, enabled)`

Sets the non blocking mode of the end point to `enabled` . Returns `true` if the
mode was successfully changed; otherwise returns `false` .


# Packages

* [[Network|Package Network]]

# Classes

* [Network.IpEndPoint](network.endpoints.ip#NetworkIpEndPoint)
* [Network.TcpIp](network.endpoints.tcpip#NetworkTcpIp)
* [Network.UdpIp](network.endpoints.udpip#NetworkUdpIp)

