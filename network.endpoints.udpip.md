# Module

`load network.endpoints.udpip`


This module provides the [Network.UdpIp](network.endpoints.udpip#NetworkUdpIp) class which implement the
[Network.EndPoint](network.endpoint#NetworkEndPoint) interface for the UDP/IP protocol.


# Packages

* [[Network|Package Network]]

# Classes

## Network.UdpIp


This class provides an end point implementation for communication with a
peer device using the UDP/IP protocol.


### Inherits

* [Network.IpEndPoint](network.endpoints.ip#NetworkIpEndPoint)

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [connect](#NetworkUdpIpconnect) | Attempts to make a connection to the remote device. Returns `true` if connect... |
| `-` `@`  | [g_lib](#NetworkUdpIpg_lib) | Global library handle. |
| `+` `const`  | [getPort](#NetworkUdpIpgetPort) | Returns the UDP port number used by the end point.  |
| `+` `const`  | [listen](#NetworkUdpIplisten) | Tells the end point to listen for incoming connections. Returns `true` on suc... |
| `+` `const`  | [new](#NetworkUdpIpnew) | Creates a new end point for the IP address descibed by `address` and the UDP ... |
| `+` `const`  | [open](#NetworkUdpIpopen) | Attempts to open the socket without connection to the remote device. Returns ... |
| `-`  | [port](#NetworkUdpIpport) | Internal UDP port. |
| `+` `const`  | [read](#NetworkUdpIpread) | Returns all available data received from the peer as an instance of DataStrea... |
| `+` `const`  | [write](#NetworkUdpIpwrite) | Sends the data described by the `data` parameter to the peer. The `data` para... |


# Descriptions

## Network.UdpIp.connect

`def (self)`


Attempts to make a connection to the remote device. Returns `true` if
connection succed or if the connection request was successfully sent
and is waiting for acknowledgment; otherwise returns `false` .

An instance of [SocketError](exception.network#SocketError) is raised on error.


## Network.UdpIp.g_lib

`lib ('libmint-network')`

Global library handle.

## Network.UdpIp.getPort

`def (const self)`


Returns the UDP port number used by the end point.


## Network.UdpIp.listen

`def (self)`


Tells the end point to listen for incoming connections. Returns `true`
on success; otherwise returns `false` .

An instance of [SocketError](exception.network#SocketError) is raised on error.


## Network.UdpIp.new

`def (self, address, port)`


Creates a new end point for the IP address descibed by `address` and
the UDP port descibed by `port` .


## Network.UdpIp.open

`def (self)`


Attempts to open the socket without connection to the remote device.
Returns `true` if the socket was correctly opened; otherwise returns
`false` .

An instance of [SocketError](exception.network#SocketError) is raised on error.


## Network.UdpIp.port

`0`

Internal UDP port.

## Network.UdpIp.read

`def (self)`


Returns all available data received from the peer as an instance of
[DataStream](serializer.datastream#DataStream) or `none` if no data is available.

An instance of [SocketError](exception.network#SocketError) is raised on error.


## Network.UdpIp.write

`def (self, data)`


Sends the data described by the `data` parameter to the peer. The
`data` parameter must be an instance of [DataStream](serializer.datastream#DataStream). Returns `true`
if the data was successfully sent to the peer; otherwise returns
`false` .

An instance of [SocketError](exception.network#SocketError) is raised on error.


