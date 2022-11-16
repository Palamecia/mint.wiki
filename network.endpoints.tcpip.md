# Module

`load network.endpoints.tcpip`


This module provides the [Network.TcpIp](network.endpoints.tcpip#NetworkTcpIp) class which implement the
[Network.EndPoint](network.endpoint#NetworkEndPoint) interface for the TCP/IP protocol.


# Packages

* [[Network|Package Network]]

# Classes

## Network.TcpIp


This class provides an end point implementation for communication with a
peer device using the TCP/IP protocol.


### Inherits

* [Network.IpEndPoint](network.endpoints.ip#NetworkIpEndPoint)

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [accept](#NetworkTcpIpaccept) | Returns a new end point initialized for the next waiting connection if any; o... |
| `+` `const`  | [connect](#NetworkTcpIpconnect) | Attempts to make a connection to the remote device. Returns `true` if connect... |
| `-` `@`  | [g_lib](#NetworkTcpIpg_lib) | Global library handle. |
| `+` `const`  | [getPort](#NetworkTcpIpgetPort) | Returns the TCP port number used by the end point.  |
| `+` `const`  | [listen](#NetworkTcpIplisten) | Tells the end point to listen for incoming connections. Returns `true` on suc... |
| `+` `const`  | [new](#NetworkTcpIpnew) | Creates a new end point for the IP address descibed by `address` and the TCP ... |
| `-`  | [port](#NetworkTcpIpport) | Internal TCP port. |
| `+` `const`  | [read](#NetworkTcpIpread) | Returns all available data received from the peer as an instance of DataStrea... |
| `+` `const`  | [write](#NetworkTcpIpwrite) | Sends the data described by the `data` parameter to the peer. The `data` para... |


# Descriptions

## Network.TcpIp.accept

`def (self)`


Returns a new end point initialized for the next waiting connection
if any; otherwise returns `none` . The waiting connection will then
be accepted and dequeued.

An instance of [SocketError](exception.network#SocketError) is raised on error.


## Network.TcpIp.connect

`def (self)`


Attempts to make a connection to the remote device. Returns `true` if
connection succed or if the connection request was successfully sent
and is waiting for acknowledgment; otherwise returns `false` .

An instance of [SocketError](exception.network#SocketError) is raised on error.


## Network.TcpIp.g_lib

`lib ('libmint-network')`

Global library handle.

## Network.TcpIp.getPort

`def (const self)`


Returns the TCP port number used by the end point.


## Network.TcpIp.listen

`def (self, backlog = 1024)`


Tells the end point to listen for incoming connections. Returns `true`
on success; otherwise returns `false` . The `backlog` parameter provides
the maximum number of waiting connection allowed before new connections
get rejected.

An instance of [SocketError](exception.network#SocketError) is raised on error.


## Network.TcpIp.new

`def (self, address, port)`


Creates a new end point for the IP address descibed by `address` and
the TCP port descibed by `port` .


## Network.TcpIp.port

`0`

Internal TCP port.

## Network.TcpIp.read

`def (self)`


Returns all available data received from the peer as an instance of
[DataStream](serializer.datastream#DataStream) or `none` if no data is available.

An instance of [SocketError](exception.network#SocketError) is raised on error.


## Network.TcpIp.write

`def (self, data)`


Sends the data described by the `data` parameter to the peer. The
`data` parameter must be an instance of [DataStream](serializer.datastream#DataStream). Returns `true`
if the data was successfully sent to the peer; otherwise returns
`false` .

An instance of [SocketError](exception.network#SocketError) is raised on error.


