# Module `network.endpoint`

## Description

`load network.endpoint`

This module provides the [Network.Endpoint](network.endpoint#NetworkEndpoint) abstraction used to describe a
network peer address and protocol-specific endpoint details.

## Packages

* [[Network|Package Network]]

## Classes

### Network.Endpoint

Base class representing a network communication end point (layers 1 to 3 of the OSI model).

#### Package members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [to_sockaddr](#NetworkEndpointto_sockaddr) | Returns the pointer to the internal `struct sockaddr` instance.  |



## Descriptions

### Network.Endpoint.to_sockaddr

`def (self)`

Returns the pointer to the internal `struct sockaddr` instance.

