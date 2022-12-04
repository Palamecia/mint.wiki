# Module `network.protocols.http.client`

## Description

`load network.protocols.http.client`

This module provides the HTTP client transports exposed by
[Network.Http.Client](network.protocols.http.client#NetworkHttpClient) and [Network.Http.AsyncClient](network.protocols.http.client#NetworkHttpAsyncClient). The classes wrap the
underlying channel abstraction and can be used either directly or through
the runtime scheduler.

## Packages

* [[Network|Package Network]]
* [[Network.Http|Package Network.Http]]

## Classes

### Network.Http.AsyncClient

This class provides an asynchronous implementation of the client side of the HTTP protocol. It can be used
with the [Runtime.Scheduler](runtime.scheduler#RuntimeScheduler) class.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [close](#NetworkHttpAsyncClientclose) | Closes the communication with the peer. Returns `true` if the client was succes... |
|  | [connect](#NetworkHttpAsyncClientconnect) | Attempts to establish a connection to the remote device asynchronously. This ... |
| `const`  | [getScheduler](#NetworkHttpAsyncClientgetScheduler) | Returns the scheduler associated with the object. This method calls the `Netwo`... |
| `const`  | [new](#NetworkHttpAsyncClientnew) | Creates a new asynchronous client context for the given `socket`. The `socket` pa... |
|  | [read](#NetworkHttpAsyncClientread) | Asynchronously receives data from the peer. The operation suspends the curren... |
|  | [write](#NetworkHttpAsyncClientwrite) | Pushes the message object described by `data` to the request queue and asynchro... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [channel](#NetworkHttpAsyncClientchannel) | Internal channel.  |
| `final`  | [configuration](#NetworkHttpAsyncClientconfiguration) | Internal configuration.  |


### Network.Http.Client

This class provides the synchronous client-side HTTP transport. It can be
used with a [Network.Poller](network.poller#NetworkPoller) or directly through the runtime scheduler
exposed by the underlying channel.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [close](#NetworkHttpClientclose) | Closes the communication with the peer if the context was connected using the ``... |
| `const`  | [connect](#NetworkHttpClientconnect) | Attempts to make a connection to the remote device identified by `endpoint`. Th... |
| `const`  | [getConfiguration](#NetworkHttpClientgetConfiguration) | Returns the client's configuration as an instance of `Network.Http.Client.Netw`... |
| `const`  | [getEndpoint](#NetworkHttpClientgetEndpoint) | Returns the underlying end point object. This method calls the `Network.Http.C`... |
| `const`  | [getEvents](#NetworkHttpClientgetEvents) | Returns the events expected by the context as mask of values from the `Network`... |
| `const`  | [getHandle](#NetworkHttpClientgetHandle) | Returns the context's socket's handle as an instance of `mint::handle_t`. This ... |
| `const`  | [getState](#NetworkHttpClientgetState) | Returns the current state of the context as a value of `Network.Http.Client.Ne`... |
| `const`  | [isNonBlocking](#NetworkHttpClientisNonBlocking) | Returns `true` if the channel performs I/O operations asynchronously (i.e. read... |
| `const`  | [new](#NetworkHttpClientnew) | Creates a new client context for the given `socket`. The `socket` parameter must ... |
| `const`  | [notifyClosed](#NetworkHttpClientnotifyClosed) | Notifies the channel that the connection was closed by the peer. This method ... |
| `const`  | [notifyError](#NetworkHttpClientnotifyError) | Notifies the channel that the underlying end point has received an error. Thi... |
| `const`  | [notifyReadable](#NetworkHttpClientnotifyReadable) | Notifies the context that the underlying channel is readable. This method cal... |
| `const`  | [notifyWritable](#NetworkHttpClientnotifyWritable) | Notifies the channel that the underlying end point is writable. This method c... |
|  | [onClose](#NetworkHttpClientonClose) | This method can be rebound to handle close events. The `client` parameter is th... |
|  | [onMessage](#NetworkHttpClientonMessage) | This method can be rebound to handle message events. The `client` parameter is ... |
|  | [onOpen](#NetworkHttpClientonOpen) | This method can be rebound to handle connection success events. The `client` pa... |
|  | [onState](#NetworkHttpClientonState) | This method can be rebound to handle state change events. The `client` paramete... |
| `const`  | [read](#NetworkHttpClientread) | Returns the next message object in the reply queue or `none` if no more message... |
| `const`  | [setConfiguration](#NetworkHttpClientsetConfiguration) | Sets the client's configuration to `configuration`. The `configuration` parameter... |
| `const`  | [setNonBlocking](#NetworkHttpClientsetNonBlocking) | Sets the non blocking mode of the channel to `enabled`. This method calls the `N`... |
| `const`  | [watchedBy](#NetworkHttpClientwatchedBy) | Makes the client watched by `poller`. The `poller` parameter should be an instanc... |
| `const`  | [write](#NetworkHttpClientwrite) | Pushes the message object described by `data` to the request queue. This method... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [channel](#NetworkHttpClientchannel) | Internal channel.  |
| `final`  | [configuration](#NetworkHttpClientconfiguration) | Internal configuration.  |


### Network.Http.ClientConfiguration

Stores the default configuration values used by HTTP client instances.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
|  | [attributes](#NetworkHttpClientConfigurationattributes) | Default attributes.  |
|  | [method](#NetworkHttpClientConfigurationmethod) | Default method.  |
|  | [target](#NetworkHttpClientConfigurationtarget) | Default target.  |



## Descriptions

### Network.Http.AsyncClient.channel

`null`

Internal channel.

### Network.Http.AsyncClient.close

`def (self)`

Closes the communication with the peer.

Returns `true` if the client was successfully closed.

This method calls the [Network.AsyncChannel.close](network.channel#NetworkAsyncChannelclose) method of the underlying channel.

The client will enter the [Network.Socket.State.Closed](network.socket#NetworkSocketStateClosed) state on success or
[Network.Socket.State.Error](network.socket#NetworkSocketStateError) on error.

### Network.Http.AsyncClient.configuration

`null`

Internal configuration.

### Network.Http.AsyncClient.connect

`def (self, endpoint)`

Attempts to establish a connection to the remote device asynchronously.

This method suspends the current coroutine until the connection attempt
either succeeds or fails.

Returns `true` if the connection was successfully established; otherwise
returns `false`.

This method calls the [Network.AsyncChannel.connect](network.channel#NetworkAsyncChannelconnect) method of
the underlying channel. If the connection cannot complete immediately, the
operation is registered in the scheduler and resumed once the socket
becomes writable or an error occurs.

On success, the client enters the [Network.Socket.State.Connected](network.socket#NetworkSocketStateConnected) state.

On failure, the client enters the [Network.Socket.State.Error](network.socket#NetworkSocketStateError) state.

### Network.Http.AsyncClient.getScheduler

`def (const self)`

Returns the scheduler associated with the object. This method calls
the [Network.EventChannel.getScheduler](Network.EventChannel.getScheduler) method of the 
underlying channel.

### Network.Http.AsyncClient.new

`def (self, socket)`

Creates a new asynchronous client context for the given `socket`. The `socket` parameter must
implement the [Network.Socket](network.socket#NetworkSocket) interface.

### Network.Http.AsyncClient.read

`def (self)`

Asynchronously receives data from the peer.

The operation suspends the current coroutine until new data becomes
available and a message can be created from it.

Returns the received message or `none` if no message can be created from received data.

This method calls the [Network.AsyncChannel.read](network.channel#NetworkAsyncChannelread) method of the underlying channel.
If the peer closes the connection before the message can be completed, no partial message is returned.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.AsyncClient.write

`def (self, data)`

Pushes the message object described by `data` to the request queue and asynchronously sends the data to
the peer.

The `data` parameter can be an instance of [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage); otherwise an instance will be created
using the default configuration ([setConfiguration](setConfiguration)) of the context.

The operation suspends the current coroutine until all bytes have been
written or an error occurs. Partial writes may occur internally and
the operation will continue sending the remaining data until the buffer
is empty.

Returns `true` if the data was successfully sent to the peer; otherwise returns `false`.

This method calls the [Network.AsyncChannel.write](network.channel#NetworkAsyncChannelwrite) method of the underlying channel.
The channel must be in the [Network.Socket.State.Connected](network.socket#NetworkSocketStateConnected) state.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.Client.channel

`null`

Internal channel.

### Network.Http.Client.close

`def (self)`

Closes the communication with the peer if the context was connected
using the [connect](#NetworkHttpClientconnect). This method calls the
[Network.EventChannel.close](network.channel#NetworkEventChannelclose) method of the underlying channel.
If the socket was successfully closed, [onClose](#NetworkHttpClientonClose) is called;
otherwise the socket will be closed later.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.Client.configuration

`null`

Internal configuration.

### Network.Http.Client.connect

`def (self, endpoint)`

Attempts to make a connection to the remote device identified by `endpoint`. This method calls the
[Network.EventChannel.connect](network.channel#NetworkEventChannelconnect) method of the underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.Client.getConfiguration

`def (const self)`

Returns the client's configuration as an instance of [Network.Http.ClientConfiguration](network.protocols.http.client#NetworkHttpClientConfiguration).

### Network.Http.Client.getEndpoint

`def (const self)`

Returns the underlying end point object. This method calls the
[Network.EventChannel.getEndpoint](Network.EventChannel.getEndpoint) method of the underlying
channel.

### Network.Http.Client.getEvents

`def (const self)`

Returns the events expected by the context as mask of values from the
[Network.PollEvent](network.poller#NetworkPollEvent) enum. This method calls the
[Network.EventChannel.getEvents](network.channel#NetworkEventChannelgetEvents) method of the underlying
channel.

### Network.Http.Client.getHandle

`def (const self)`

Returns the context's socket's handle as an instance of `mint::handle_t`. This method calls the
[Network.EventChannel.getHandle](network.channel#NetworkEventChannelgetHandle) method of the underlying
channel.

### Network.Http.Client.getState

`def (const self)`

Returns the current state of the context as a value of
[Network.Socket.State](network.socket#NetworkSocketState). This method calls the
[Network.EventChannel.getState](network.channel#NetworkEventChannelgetState) method of the underlying
channel.

### Network.Http.Client.isNonBlocking

`def (const self)`

Returns `true` if the channel performs I/O operations asynchronously
(i.e. read or write data without blocking other channels); otherwise
returns `false`. This method calls the
[Network.EventChannel.isNonBlocking](network.channel#NetworkEventChannelisNonBlocking) method of the underlying
channel.

### Network.Http.Client.new

`def (self, socket)`

Creates a new client context for the given `socket`. The `socket` parameter must implement the
[Network.Socket](network.socket#NetworkSocket) interface.

### Network.Http.Client.notifyClosed

`def (self)`

Notifies the channel that the connection was closed by the peer. This
method calls the [Network.EventChannel.notifyClosed](network.channel#NetworkEventChannelnotifyClosed) method
of the underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.Client.notifyError

`def (self)`

Notifies the channel that the underlying end point has received an error.
This method calls the [Network.EventChannel.notifyClosed](network.channel#NetworkEventChannelnotifyClosed) method
of the underlying channel and an instance of [Exception.SocketError](exception.network#ExceptionSocketError)
is raised.

### Network.Http.Client.notifyReadable

`def (self)`

Notifies the context that the underlying channel is readable. This
method calls the [Network.EventChannel.notifyReadable](network.channel#NetworkEventChannelnotifyReadable)
method of the underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.Client.notifyWritable

`def (self)`

Notifies the channel that the underlying end point is writable. This
method calls the [Network.EventChannel.notifyWritable](network.channel#NetworkEventChannelnotifyWritable)
method of the underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.Client.onClose

`def (self, client)`

This method can be rebound to handle close events. The `client`
parameter is the context that received the event. This can be used
to cleanup a context or try to reconnect when the connection was
closed by the peer.

### Network.Http.Client.onMessage

`def (self, client)`

This method can be rebound to handle message events. The `client`
parameter is the context that received the event. The messages can
be accessed using the [read](#NetworkHttpClientread) method.

> [!NOTE]
> This method can be called for one or more messages and will not be
> called until the underlying end point receive more data.
> The [read](#NetworkHttpClientread) method should then be called by this method until
> `none` is returned.

### Network.Http.Client.onOpen

`def (self, client)`

This method can be rebound to handle connection success events. The
`client` parameter is the context that received the event. This
method can be used to begin exchanges with the peer.

### Network.Http.Client.onState

`def (self, client, % state)`

This method can be rebound to handle state change events. The `client`
parameter is the context that received the event and the `state` parameter
is the state that will be applied to the underlying channel. The previous
state can still be accessed with [getState](#NetworkHttpClientgetState) until the end of the method.

> [!WARNING]
> Calling [Network.Socket.setState](network.socket#NetworkSocketsetState) in this method can result in an
> infinite loop.

### Network.Http.Client.read

`def (self)`

Returns the next message object in the reply queue or `none` if no
more message is available. This method calls the
[Network.EventChannel.read](network.channel#NetworkEventChannelread) method of the underlying channel.

### Network.Http.Client.setConfiguration

`def (self, configuration)`

Sets the client's configuration to `configuration`. The `configuration` parameter should be an instance
of [Network.Http.ClientConfiguration](network.protocols.http.client#NetworkHttpClientConfiguration).

### Network.Http.Client.setNonBlocking

`def (self, enabled)`

Sets the non blocking mode of the channel to `enabled`. This method
calls the [Network.EventChannel.setNonBlocking](network.channel#NetworkEventChannelsetNonBlocking) method of
the underlying channel. Returns `true` if the mode was successfully
changed; otherwise returns `false`.

> [!WARNING]
> Disable the non blocking mode on a context can slow down any network
> I/O operations of the application. Other channels will not be able
> to perform I/O operations until the current operation's
> acknowledgment by the peer.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.Client.watchedBy

`def (self, poller)`

Makes the client watched by `poller`. The `poller` parameter should be an instance of [Network.Poller](network.poller#NetworkPoller)
that will be used to watch for network events on the client. [Network.Poller.watch](network.poller#NetworkPollerwatch) will be
automatically called for the client.

### Network.Http.Client.write

`def (self, data)`

Pushes the message object described by `data` to the request queue. This method calls the
[Network.EventChannel.write](network.channel#NetworkEventChannelwrite) method of the underlying channel.

The `data` parameter can be an instance of [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage); otherwise an instance will be created
using the default configuration ([setConfiguration](#NetworkHttpClientsetConfiguration)) of the context.

### Network.Http.ClientConfiguration.attributes

`{}`

Default attributes.

### Network.Http.ClientConfiguration.method

`'POST'`

Default method.

### Network.Http.ClientConfiguration.target

`'/'`

Default target.

