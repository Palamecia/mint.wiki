# Module `network.endpoints.ip`

## Description

`load network.endpoints.ip`

This module provides the [Network.IpEndpoint](network.endpoints.ip#NetworkIpEndpoint) abstraction for representing
IPv4 and IPv6 network addresses and ports.

## Packages

* [[Network|Package Network]]

## Classes

### Network.IpEndpoint

This class provides an address to access a peer device using the IP protocol.

#### Inherits

* [Network.Endpoint](network.endpoint#NetworkEndpoint)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [addressVersion](#NetworkIpEndpointaddressVersion) | Returns version of the IP protocol corresponding to the address format as a n... |
| `const`  | [getAddress](#NetworkIpEndpointgetAddress) | Returns the end point's IP address as a string.  |
| `const`  | [getIpVersion](#NetworkIpEndpointgetIpVersion) | Returns the internet protocol (IP) version used by the end point as a number (`4`... |
| `const`  | [getPort](#NetworkIpEndpointgetPort) | Returns the end point's IP port as a number.  |
| `@` `const`  | [isV4Address](#NetworkIpEndpointisV4Address) | Returns `true` if the IP address described by the `address` parameter follow the ... |
| `@` `const`  | [isV6Address](#NetworkIpEndpointisV6Address) | Returns `true` if the IP address described by the `address` parameter follow the ... |
| `const`  | [new](#NetworkIpEndpointnew) | Creates a new end point for the IP address described by `address` and the port ... |
| `const`  | [toString](#NetworkIpEndpointtoString) | Returns the endpoint's target as a string.  |

#### Package members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [to_sockaddr](#NetworkIpEndpointto_sockaddr) | Returns the pointer to the internal `struct sockaddr` instance.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#NetworkIpEndpointd_ptr) | Object data.  |
| `@` `const`  | [g_lib](#NetworkIpEndpointg_lib) | Global library handle.  |



## Descriptions

### Network.IpEndpoint.addressVersion

`def (address)`

Returns version of the IP protocol corresponding to the address format
as a number. If the address format does not match an IP address format,
`none` is returned.

### Network.IpEndpoint.d_ptr

`null`

Object data.

### Network.IpEndpoint.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.IpEndpoint.getAddress

`def (const self)`

Returns the end point's IP address as a string.

### Network.IpEndpoint.getIpVersion

`def (const self)`

Returns the internet protocol (IP) version used by the end point as
a number (`4` for IP v4 and `6` for IP v6) or `none` if the version
is unknown.

### Network.IpEndpoint.getPort

`def (const self)`

Returns the end point's IP port as a number.

### Network.IpEndpoint.isV4Address

`def (address)`

Returns `true` if the IP address described by the `address` parameter
follow the IP v4 format; otherwise returns `false`.

### Network.IpEndpoint.isV6Address

`def (address)`

Returns `true` if the IP address described by the `address` parameter
follow the IP v6 format; otherwise returns `false`.

### Network.IpEndpoint.new

`def (self, address, port)`

Creates a new end point for the IP address described by `address` and the port described by `port`.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) if the endpoint cannot be created.

### Network.IpEndpoint.toString

`def (const self)`

Returns the endpoint's target as a string.

### Network.IpEndpoint.to_sockaddr

`def (self)`

Returns the pointer to the internal `struct sockaddr` instance.

