# Module `network.endpoints.stdio`

## Description

`load network.endpoints.stdio`

This module provides the [Network.StdioEndpoint](network.endpoints.stdio#NetworkStdioEndpoint) abstraction for representing an endpoint reachable using stdin and
stdout.

## Packages

* [[Network|Package Network]]

## Classes

### Network.StdioEndpoint

This class provides an address to access a peer process using stdin and stdout.

#### Inherits

* [Network.Endpoint](network.endpoint#NetworkEndpoint)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [getReadHandle](#NetworkStdioEndpointgetReadHandle) | Returns a handle useable by `Network.StdioEndpoint.Network.Poller` to wait for ... |
| `const`  | [getWriteHandle](#NetworkStdioEndpointgetWriteHandle) | Returns a handle useable by `Network.StdioEndpoint.Network.Poller` to wait for ... |
| `const`  | [new](#NetworkStdioEndpointnew) | Creates a new end point for the `fdRead` and `fdWrite` handles. Those parameter m... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [g_lib](#NetworkStdioEndpointg_lib) | Global library handle.  |
| `final`  | [readHandle](#NetworkStdioEndpointreadHandle) | Internal read handle.  |
| `final`  | [writeHandle](#NetworkStdioEndpointwriteHandle) | Internal write handle.  |



## Descriptions

### Network.StdioEndpoint.g_lib

`lib ('libmint-network')`

Global library handle.

### Network.StdioEndpoint.getReadHandle

`def (const self)`

Returns a handle useable by [Network.Poller](network.poller#NetworkPoller) to wait for data on the read end of the socket.

### Network.StdioEndpoint.getWriteHandle

`def (const self)`

Returns a handle useable by [Network.Poller](network.poller#NetworkPoller) to wait for data on the write end of the socket.

### Network.StdioEndpoint.new

`def (self, fdRead, fdWrite)`

Creates a new end point for the `fdRead` and `fdWrite` handles. Those parameter may either be an handle using
an instance of `mint::handle_t` (C++) or a file descriptor described as a number (like [System.stdin](system.terminal#Systemstdin) and
[System.stdout](system.terminal#Systemstdout)). The `fdRead` provides the handle to read data from the peer (its stdout) and `fdWrite`
provides the handle to write data to the peer (its stdin).

Raises [Exception.ValueError](exception.exception#ExceptionValueError) if either handle is not valid.

### Network.StdioEndpoint.readHandle

`none`

Internal read handle.

### Network.StdioEndpoint.writeHandle

`none`

Internal write handle.

