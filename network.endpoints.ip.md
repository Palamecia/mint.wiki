# Module

`load network.endpoints.ip`


This module provides the [Network.IpEndPoint](network.endpoints.ip#NetworkIpEndPoint) class which provides an abstract
interface to implement end point classes that manage communication with a
peer using one specific protocol from layer 4 of the OSI model over the IP
protocol.


# Packages

* [[Network|Package Network]]

# Classes

## Network.IpEndPoint


This class provides an abstract interface to implement end point classes
that manage communication with a peer using one specific protocol from
layer 4 of the OSI model over the IP protocol. It also implement the
internal mechanisms of the interface.


### Inherits

* [Network.EndPoint](network.endpoint#NetworkEndPoint)

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [address](#NetworkIpEndPointaddress) | Internal IP address. |
| `+` `const`  | [close](#NetworkIpEndPointclose) | Closes the communication with the peer if the end point was in the Network.En... |
| `+` `const`  | [finalizeConnexion](#NetworkIpEndPointfinalizeConnexion) | Finalize the connection to the peer. Return `true` if the connection succed; ... |
| `-` `@`  | [g_lib](#NetworkIpEndPointg_lib) | Global library handle. |
| `+` `const`  | [getAddress](#NetworkIpEndPointgetAddress) | Returns the end point's IP address as a string.  |
| `+` `const`  | [getIpVersion](#NetworkIpEndPointgetIpVersion) | Returns the internet protocol (IP) version used by the end point as a number ... |
| `+` `const`  | [getSocket](#NetworkIpEndPointgetSocket) | Returns the end point's socket as a number or `none` if the end point has no ... |
| `-`  | [ipVersion](#NetworkIpEndPointipVersion) | Internal IP version. |
| `+` `const`  | [isNonBlocking](#NetworkIpEndPointisNonBlocking) | Returns `true` if the end point performs I/O operations without blocking (i.e... |
| `+` `@` `const`  | [isV4Address](#NetworkIpEndPointisV4Address) | Returns `true` if the IP address described by the `address` parameter follow ... |
| `+` `@` `const`  | [isV6Address](#NetworkIpEndPointisV6Address) | Returns `true` if the IP address described by the `address` parameter follow ... |
| `+` `const`  | [new](#NetworkIpEndPointnew) | Creates a new end point for the IP address descibed by `address` . The protoc... |
| `+` `const`  | [setNonBlocking](#NetworkIpEndPointsetNonBlocking) | Sets the non blocking mode of the end point to `enabled` . Returns `true` if ... |
| `#` `const`  | [setSocket](#NetworkIpEndPointsetSocket) | Sets the end point's socket to `socket` . If the end point already had a sock... |
| `-`  | [socket](#NetworkIpEndPointsocket) | Internal socket. |


# Descriptions

## Network.IpEndPoint.address

`''`

Internal IP address.

## Network.IpEndPoint.close

`def (self)`


Closes the communication with the peer if the end point was in the
[Network.EndPoint.State.Connected](network.endpoint#NetworkEndPointStateConnected) state or stops listening if the
end point was in the [Network.EndPoint.State.Listening](network.endpoint#NetworkEndPointStateListening) state.


## Network.IpEndPoint.finalizeConnexion

`def (self)`


Finalize the connection to the peer. Return `true` if the connection
succed; otherwise returns `false` . On success, the end point enter
the [Network.EndPoint.State.Connected](network.endpoint#NetworkEndPointStateConnected) state.

An instance of [SocketError](exception.network#SocketError) is raised on error.


## Network.IpEndPoint.g_lib

`lib ('libmint-network')`

Global library handle.

## Network.IpEndPoint.getAddress

`def (const self)`


Returns the end point's IP address as a string.


## Network.IpEndPoint.getIpVersion

`def (const self)`


Returns the internet protocol (IP) version used by the end point as
a number (`4` for IP v4 and `6` for IP v6) or `none` if the version
is unknown.


## Network.IpEndPoint.getSocket

`def (const self)`


Returns the end point's socket as a number or `none` if the end point
has no socket.


## Network.IpEndPoint.ipVersion

`none`

Internal IP version.

## Network.IpEndPoint.isNonBlocking

`def (const self)`


Returns `true` if the end point performs I/O operations without blocking
(i.e. [Network.EndPoint.read](network.endpoint#NetworkEndPointread) or [Network.EndPoint.write](network.endpoint#NetworkEndPointwrite) returns
immediately without waiting for I/O completion); otherwise returns
`false` .


## Network.IpEndPoint.isV4Address

`def (address)`


Returns `true` if the IP address described by the `address` parameter
follow the IP v4 format; otherwise returns `false` .


## Network.IpEndPoint.isV6Address

`def (address)`


Returns `true` if the IP address described by the `address` parameter
follow the IP v6 format; otherwise returns `false` .


## Network.IpEndPoint.new

`def (self, address)`


Creates a new end point for the IP address descibed by `address` . The
protocol version is automaticaly detected using the address format.


## Network.IpEndPoint.setNonBlocking

`def (self, enabled)`


Sets the non blocking mode of the end point to `enabled` . Returns
`true` if the mode was successfully changed; otherwise returns
`false` .

An instance of [SocketError](exception.network#SocketError) is raised on error.


## Network.IpEndPoint.setSocket

`def (self, socket)`


Sets the end point's socket to `socket` . If the end point already had
a socket, the previous socket is closed and replaced.


## Network.IpEndPoint.socket

`none`

Internal socket.

