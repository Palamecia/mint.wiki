# Module `network.protocols.http.server`

## Description

`load network.protocols.http.server`

This module provides the HTTP server transports and request handlers exposed
by [Network.Http.Server](network.protocols.http.server#NetworkHttpServer), [Network.Http.AsyncServer](network.protocols.http.server#NetworkHttpAsyncServer) and their associated
helper classes. The implementation is built around the channel abstraction and
the runtime scheduler.

## Packages

* [[Network|Package Network]]
* [[Network.Http|Package Network.Http]]

## Classes

### Network.Http.AbstractRequestHandler

Base class for HTTP request handlers that process incoming client messages.


### Network.Http.AsyncRequestHandler

This class provides a base implementation to handle [Network.Http.AsyncServer](network.protocols.http.server#NetworkHttpAsyncServer)'s clients' requests.

#### Inherits

* [Network.Http.AbstractRequestHandler](network.protocols.http.server#NetworkHttpAbstractRequestHandler)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [close](#NetworkHttpAsyncRequestHandlerclose) | Closes the communication with the peer. Returns `true` if the context was succe... |
| `const`  | [getScheduler](#NetworkHttpAsyncRequestHandlergetScheduler) | Returns the scheduler associated with the object. This method calls the `Netwo`... |
| `const`  | [new](#NetworkHttpAsyncRequestHandlernew) | Creates a new handler for the given `socket` client. The `socket` parameter must ... |
|  | [onBadRequest](#NetworkHttpAsyncRequestHandleronBadRequest) | This method can be rebound to handle unresolved requests. The `client` paramete... |
|  | [onMessage](#NetworkHttpAsyncRequestHandleronMessage) | This method can be rebound to handle a message. The `client` parameter is the c... |
|  | [read](#NetworkHttpAsyncRequestHandlerread) | Asynchronously receives the next message from the peer.  |
|  | [run](#NetworkHttpAsyncRequestHandlerrun) | Runs the asynchronous server loop. The loop will read messages from the under... |
|  | [write](#NetworkHttpAsyncRequestHandlerwrite) | Pushes the message object described by `data` to the request queue and asynchro... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [channel](#NetworkHttpAsyncRequestHandlerchannel) | Internal channel.  |
| `final`  | [configuration](#NetworkHttpAsyncRequestHandlerconfiguration) | Internal configuration.  |


### Network.Http.AsyncServer

This class provides an asynchronous implementation of the server side of the HTTP protocol. It can be used
with the [Runtime.Scheduler](runtime.scheduler#RuntimeScheduler) class.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
|  | [accept](#NetworkHttpAsyncServeraccept) | Returns the next message object in the reply queue or `none` if no more message... |
| `const`  | [close](#NetworkHttpAsyncServerclose) | Stops listening for incoming connections. Returns `true` if the server was succ... |
| `const`  | [getConfiguration](#NetworkHttpAsyncServergetConfiguration) | Returns the server's configuration as an instance of `Network.Http.AsyncServer`... |
| `const`  | [getScheduler](#NetworkHttpAsyncServergetScheduler) | Returns the scheduler associated with the object. This method calls the `Netwo`... |
| `const`  | [listen](#NetworkHttpAsyncServerlisten) | Tells the channel to listen for incoming connections on address configured by ``... |
| `const`  | [new](#NetworkHttpAsyncServernew) | Creates a new server context for the given `socket`. The `socket` parameter must ... |
|  | [onAccept](#NetworkHttpAsyncServeronAccept) | This method can be rebound to handle client connection events. The `client` par... |
|  | [run](#NetworkHttpAsyncServerrun) | Runs the asynchronous server loop. The loop will accept incoming connections ... |
| `const`  | [setConfiguration](#NetworkHttpAsyncServersetConfiguration) | Sets the server's configuration to `configuration`. The `configuration` parameter... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `const`  | [RequestHandler](#NetworkHttpAsyncServerRequestHandler) | Internal request handler class.  |
| `final`  | [channel](#NetworkHttpAsyncServerchannel) | Internal listening channel.  |
| `final`  | [configuration](#NetworkHttpAsyncServerconfiguration) | Internal configuration.  |


### Network.Http.AsyncStaticResolver

Static file resolver for asynchronous request handling.

#### Inherits

* [Network.Http.Resolver](network.protocols.http.server#NetworkHttpResolver)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [getRootDirectory](#NetworkHttpAsyncStaticResolvergetRootDirectory) | Returns the root directory used by the resolver as an instance of `Network.Htt`... |
| `const`  | [new](#NetworkHttpAsyncStaticResolvernew) |  |
|  | [onDeleteRequest](#NetworkHttpAsyncStaticResolveronDeleteRequest) | Handles a `DELETE` request by removing the target file.  |
|  | [onGetRequest](#NetworkHttpAsyncStaticResolveronGetRequest) | Handles a `GET` request by serving the file described by the request target.  |
|  | [onHeadRequest](#NetworkHttpAsyncStaticResolveronHeadRequest) | Handles a `HEAD` request by serving the target file headers without a response ... |
|  | [onOptionsRequest](#NetworkHttpAsyncStaticResolveronOptionsRequest) | Handles an `OPTIONS` request by advertising the supported methods.  |
|  | [onPostRequest](#NetworkHttpAsyncStaticResolveronPostRequest) | Handles a `POST` request by rejecting unsupported mutations.  |
|  | [onPutRequest](#NetworkHttpAsyncStaticResolveronPutRequest) | Handles a `PUT` request by creating or updating the target file.  |
| `const`  | [resolve](#NetworkHttpAsyncStaticResolverresolve) | Resolves the given `message` into a callback that can be invoked to serve the r... |
| `const`  | [resolveFile](#NetworkHttpAsyncStaticResolverresolveFile) | Returns the file targeted by the given `target` path inside the configured root... |
| `const`  | [setRootDirectory](#NetworkHttpAsyncStaticResolversetRootDirectory) | Sets the root directory used by the resolver to the given `rootDirectory`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [rootDirectory](#NetworkHttpAsyncStaticResolverrootDirectory) | Internal root directory.  |


### Network.Http.RequestHandler

This class provides a base implementation to handle [Network.Http.Server](network.protocols.http.server#NetworkHttpServer)'s clients' requests.

#### Inherits

* [Network.Http.AbstractRequestHandler](network.protocols.http.server#NetworkHttpAbstractRequestHandler)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [close](#NetworkHttpRequestHandlerclose) | Closes the communication with the peer. This method calls the `Network.Http.Re`... |
| `const`  | [getConfiguration](#NetworkHttpRequestHandlergetConfiguration) | Returns the handler's configuration as an instance of `Network.Http.RequestHan`... |
| `const`  | [getEndpoint](#NetworkHttpRequestHandlergetEndpoint) | Returns the underlying end point object. This method calls the `Network.Http.R`... |
| `const`  | [getEvents](#NetworkHttpRequestHandlergetEvents) | Returns the events expected by the handler as mask of values from the `Network`... |
| `const`  | [getHandle](#NetworkHttpRequestHandlergetHandle) | Returns the handler's socket's handle as an instance of `mint::handle_t`. This ... |
| `const`  | [getState](#NetworkHttpRequestHandlergetState) | Returns the current state of the handler as a value of `Network.Http.RequestHa`... |
| `const`  | [isNonBlocking](#NetworkHttpRequestHandlerisNonBlocking) | Returns `true` if the channel performs I/O operations asynchronously (i.e. read... |
| `const`  | [new](#NetworkHttpRequestHandlernew) | Creates a new handler for the given `socket` client. The `socket` parameter must ... |
| `const`  | [notifyClosed](#NetworkHttpRequestHandlernotifyClosed) | Notifies the channel that the connection was closed by the peer. This method ... |
| `const`  | [notifyError](#NetworkHttpRequestHandlernotifyError) | Notifies the channel that the underlying end point has received an error. Thi... |
| `const`  | [notifyReadable](#NetworkHttpRequestHandlernotifyReadable) | Notifies the context that the underlying channel is readable. This method cal... |
| `const`  | [notifyWritable](#NetworkHttpRequestHandlernotifyWritable) | Notifies the channel that the underlying end point is writable. This method c... |
|  | [onBadRequest](#NetworkHttpRequestHandleronBadRequest) | This method can be rebound to handle unresolved requests. The `client` paramete... |
|  | [onClose](#NetworkHttpRequestHandleronClose) | This method can be rebound to handle close events. The `client` parameter is th... |
|  | [onMessage](#NetworkHttpRequestHandleronMessage) | This method can be rebound to handle message events. The `client` parameter is ... |
|  | [onOpen](#NetworkHttpRequestHandleronOpen) | This method can be rebound to handle connection success events. The `client` pa... |
|  | [onState](#NetworkHttpRequestHandleronState) | This method can be rebound to handle state change events. The `client` paramete... |
| `const`  | [read](#NetworkHttpRequestHandlerread) | Returns the next message object in the reply queue or `none` if no more message... |
| `const`  | [setConfiguration](#NetworkHttpRequestHandlersetConfiguration) | Sets the handler's configuration to `configuration`. The `configuration` paramete... |
| `const`  | [setNonBlocking](#NetworkHttpRequestHandlersetNonBlocking) | Sets the non blocking mode of the channel to `enabled`. This method calls the `N`... |
| `const`  | [write](#NetworkHttpRequestHandlerwrite) | Pushes the message object described by `data` to the request queue. This method... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [channel](#NetworkHttpRequestHandlerchannel) | Internal channel.  |
| `final`  | [configuration](#NetworkHttpRequestHandlerconfiguration) | Internal configuration.  |


### Network.Http.Resolver

Base class for request resolvers. A resolver is responsible for translating an incoming message into a
callback that can be invoked to serve the request.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [resolve](#NetworkHttpResolverresolve) | Resolves the given `message` into a callback that can be invoked to serve the r... |


### Network.Http.Router

A route-based resolver inspired by Express. It stores handlers by method
and path and returns the matching callback for a request message.

#### Inherits

* [Network.Http.Resolver](network.protocols.http.server#NetworkHttpResolver)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [all](#NetworkHttpRouterall) | Registers a new route for all HTTP methods and the given `path`. The `callback` p... |
| `const`  | [connect](#NetworkHttpRouterconnect) | Registers a new route for the 'CONNECT' method and the given `path`. The `callback`... |
| `const`  | [del](#NetworkHttpRouterdel) | Registers a new route for the 'DELETE' method and the given `path`. The `callback`... |
| `const`  | [get](#NetworkHttpRouterget) | Registers a new route for the 'GET' method and the given `path`. The `callback` p... |
| `const`  | [head](#NetworkHttpRouterhead) | Registers a new route for the 'HEAD' method and the given `path`. The `callback` ... |
| `const`  | [new](#NetworkHttpRouternew) | Creates a new router instance with the given `routes`. The `routes` parameter sho... |
| `const`  | [options](#NetworkHttpRouteroptions) | Registers a new route for the 'OPTIONS' method and the given `path`. The `callback`... |
| `const`  | [patch](#NetworkHttpRouterpatch) | Registers a new route for the 'PATCH' method and the given `path`. The `callback`... |
| `const`  | [post](#NetworkHttpRouterpost) | Registers a new route for the 'POST' method and the given `path`. The `callback` ... |
| `const`  | [put](#NetworkHttpRouterput) | Registers a new route for the 'PUT' method and the given `path`. The `callback` p... |
| `const`  | [resolve](#NetworkHttpRouterresolve) | Resolves the given `message` into a callback that can be invoked to serve the r... |
| `const`  | [route](#NetworkHttpRouterroute) | Registers a new route for the given `method` and `path`. The `callback` parameter i... |
| `const`  | [trace](#NetworkHttpRoutertrace) | Registers a new route for the 'TRACE' method and the given `path`. The `callback`... |
| `const`  | [use](#NetworkHttpRouteruse) | Registers a new route for all HTTP methods and the given `path`. The `callback` p... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [routes](#NetworkHttpRouterroutes) | Internal routes table.  |


### Network.Http.Server

This class provides the synchronous server-side HTTP transport. It can be
watched by a [Network.Poller](network.poller#NetworkPoller) or driven through the runtime scheduler by
the underlying channel.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [close](#NetworkHttpServerclose) | Stops listening if the context was opened with `Network.Http.Server.listen`. Th... |
| `const`  | [getConfiguration](#NetworkHttpServergetConfiguration) | Returns the server's configuration as an instance of `Network.Http.Server.Netw`... |
| `const`  | [getEndpoint](#NetworkHttpServergetEndpoint) | Returns the underlying end point object. This method calls the `Network.Http.S`... |
| `const`  | [getEvents](#NetworkHttpServergetEvents) | Returns the events expected by the context as mask of values from the `Network`... |
| `const`  | [getHandle](#NetworkHttpServergetHandle) | Returns the context's socket's handle as an instance of `mint::handle_t`. This ... |
| `const`  | [getState](#NetworkHttpServergetState) | Returns the current state of the context as a value of `Network.Http.Server.Ne`... |
| `const`  | [isNonBlocking](#NetworkHttpServerisNonBlocking) | Returns `true` if the channel performs I/O operations asynchronously (i.e. read... |
| `const`  | [listen](#NetworkHttpServerlisten) | Tells the channel to listen for incoming connections on address configured by ``... |
| `const`  | [new](#NetworkHttpServernew) | Creates a new server context for the given `socket`. The `socket` parameter must ... |
| `const`  | [notifyClosed](#NetworkHttpServernotifyClosed) | Notifies the channel that the connection was closed by the peer. This method ... |
| `const`  | [notifyConnection](#NetworkHttpServernotifyConnection) | Notifies the channel that the underlying end point has received a new connect... |
| `const`  | [notifyError](#NetworkHttpServernotifyError) | Notifies the channel that the underlying end point has received an error. Thi... |
| `const`  | [notifyReadable](#NetworkHttpServernotifyReadable) | Notifies the context that the underlying channel is readable. This method cal... |
| `const`  | [notifyWritable](#NetworkHttpServernotifyWritable) | Notifies the channel that the underlying end point is writable. This method c... |
|  | [onAccept](#NetworkHttpServeronAccept) | This method can be rebound to handle client connection events. The `client` par... |
|  | [onClose](#NetworkHttpServeronClose) | This method can be rebound to handle close events. The `server` parameter is th... |
|  | [onOpen](#NetworkHttpServeronOpen) | This method can be rebound to handle connection success events. The `server` pa... |
|  | [onState](#NetworkHttpServeronState) | This method can be rebound to handle state change events. The `server` paramete... |
| `const`  | [setConfiguration](#NetworkHttpServersetConfiguration) | Sets the server's configuration to `configuration`. The `configuration` parameter... |
| `const`  | [setNonBlocking](#NetworkHttpServersetNonBlocking) | Sets the non blocking mode of the channel to `enabled`. This method calls the `N`... |
| `const`  | [watchedBy](#NetworkHttpServerwatchedBy) | Makes the server watched by `poller`. The `poller` parameter should be an instanc... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [channel](#NetworkHttpServerchannel) | Internal listening channel.  |
| `final`  | [configuration](#NetworkHttpServerconfiguration) | Internal configuration.  |


### Network.Http.ServerConfiguration

Stores the default configuration values used by HTTP server instances.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
|  | [attributes](#NetworkHttpServerConfigurationattributes) | Server's default HTTP attributes.  |
|  | [resolver](#NetworkHttpServerConfigurationresolver) | Server's request resolver.  |


### Network.Http.StaticResolver

Static file resolver providing a simple implementation of a request resolver that serves static files from a
given root directory.

#### Inherits

* [Network.Http.Resolver](network.protocols.http.server#NetworkHttpResolver)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [getRootDirectory](#NetworkHttpStaticResolvergetRootDirectory) | Returns the root directory used by the resolver as an instance of `Network.Htt`... |
| `const`  | [new](#NetworkHttpStaticResolvernew) | Creates a new static resolver that serves files from the given `rootDirectory`.... |
| `const`  | [onDeleteRequest](#NetworkHttpStaticResolveronDeleteRequest) | Handles a `DELETE` request by removing the target file.  |
| `const`  | [onGetRequest](#NetworkHttpStaticResolveronGetRequest) | Handles a `GET` request by serving the file described by the request target.  |
| `const`  | [onHeadRequest](#NetworkHttpStaticResolveronHeadRequest) | Handles a `HEAD` request by serving the target file headers without a response ... |
| `const`  | [onOptionsRequest](#NetworkHttpStaticResolveronOptionsRequest) | Handles an `OPTIONS` request by advertising the supported methods.  |
| `const`  | [onPostRequest](#NetworkHttpStaticResolveronPostRequest) | Handles a `POST` request by rejecting unsupported mutations.  |
| `const`  | [onPutRequest](#NetworkHttpStaticResolveronPutRequest) | Handles a `PUT` request by creating or updating the target file.  |
| `const`  | [resolve](#NetworkHttpStaticResolverresolve) | Resolves the given `message` into a callback that can be invoked to serve the r... |
| `const`  | [resolveFile](#NetworkHttpStaticResolverresolveFile) | Returns the file targeted by the given `target` path inside the configured root... |
| `const`  | [setRootDirectory](#NetworkHttpStaticResolversetRootDirectory) | Sets the root directory used by the resolver to the given `rootDirectory`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [rootDirectory](#NetworkHttpStaticResolverrootDirectory) | Internal root directory.  |



## Descriptions

### Network.Http.AsyncRequestHandler.channel

`null`

Internal channel.

### Network.Http.AsyncRequestHandler.close

`def (self)`

Closes the communication with the peer.

Returns `true` if the context was successfully closed.

This method calls the [Network.AsyncChannel.close](network.channel#NetworkAsyncChannelclose) method of the underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.AsyncRequestHandler.configuration

`null`

Internal configuration.

### Network.Http.AsyncRequestHandler.getScheduler

`def (const self)`

Returns the scheduler associated with the object. This method calls the
[Network.AsyncChannel.getScheduler](network.channel#NetworkAsyncChannelgetScheduler) method of the underlying object.

### Network.Http.AsyncRequestHandler.new

`def (self, socket, configuration)`

Creates a new handler for the given `socket` client. The `socket` parameter must implement the
[Network.Socket](network.socket#NetworkSocket) interface. The `configuration` parameter is the default configuration provided by the
[Network.Http.AsyncServer](network.protocols.http.server#NetworkHttpAsyncServer).

### Network.Http.AsyncRequestHandler.onBadRequest

`def (self, client, message)`

This method can be rebound to handle unresolved requests. The `client` parameter is the context that
received the event. The `message` parameter is the message containing the request.

### Network.Http.AsyncRequestHandler.onMessage

`def (self, client, message)`

This method can be rebound to handle a message. The `client` parameter is the context that received the
message and the `message` parameter is the message that was received.

### Network.Http.AsyncRequestHandler.read

`def (self)`

Asynchronously receives the next message from the peer.

### Network.Http.AsyncRequestHandler.run

`def (self)`

Runs the asynchronous server loop. The loop will read messages from the underlying channel and call
[onMessage](#NetworkHttpAsyncRequestHandleronMessage) for each message received. The loop will continue until the channel is closed or an
error occurs.

### Network.Http.AsyncRequestHandler.write

`def (self, data)`

Pushes the message object described by `data` to the request queue and asynchronously sends it to the
peer.

### Network.Http.AsyncServer.RequestHandler

`none`

Internal request handler class.

### Network.Http.AsyncServer.accept

`def (self)`

Returns the next message object in the reply queue or `none` if no more message is available.

This method suspends the current coroutine until the connection attempt either succeeds or fails.

The message objects are created from a [Serializer.DataStream](serializer.data-stream#SerializerDataStream) using the serializer class. The serializer
must receive enough data from the peer to construct a message using the [Network.Socket.read](Network.Socket.read) method of the
underlying socket.

### Network.Http.AsyncServer.channel

`null`

Internal listening channel.

### Network.Http.AsyncServer.close

`def (self)`

Stops listening for incoming connections.

Returns `true` if the server was successfully closed.

This method calls the [Network.AsyncChannel.close](network.channel#NetworkAsyncChannelclose) method of the underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.AsyncServer.configuration

`null`

Internal configuration.

### Network.Http.AsyncServer.getConfiguration

`def (const self)`

Returns the server's configuration as an instance of [Network.Http.ServerConfiguration](network.protocols.http.server#NetworkHttpServerConfiguration).

### Network.Http.AsyncServer.getScheduler

`def (const self)`

Returns the scheduler associated with the object. This method calls the
[Network.AsyncChannel.getScheduler](network.channel#NetworkAsyncChannelgetScheduler) method of the underlying object.

### Network.Http.AsyncServer.listen

`def (self, endpoint)`

Tells the channel to listen for incoming connections on address configured by `endpoint`. Returns `true`
on success; otherwise returns `false`. This method calls the [Network.AsyncChannel.listen](network.channel#NetworkAsyncChannellisten) method of the
underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.AsyncServer.new

`def (self, socket, RequestHandler = Network.Http.AsyncRequestHandler)`

Creates a new server context for the given `socket`. The `socket` parameter must implement the
[Network.Socket](network.socket#NetworkSocket) interface.

The `RequestHandler` can provide a class that will be used to create clients context on client
connection.

### Network.Http.AsyncServer.onAccept

`def (self, client)`

This method can be rebound to handle client connection events. The
`client` parameter is the handler that received the event. This
method can be used to begin exchanges with the peer.

### Network.Http.AsyncServer.run

`def (self)`

Runs the asynchronous server loop. The loop will accept incoming connections and call [onAccept](#NetworkHttpAsyncServeronAccept) for
each connection. The loop will continue until the channel is closed or an error occurs.

### Network.Http.AsyncServer.setConfiguration

`def (self, configuration)`

Sets the server's configuration to `configuration`. The `configuration` parameter should be an instance
of [Network.Http.ServerConfiguration](network.protocols.http.server#NetworkHttpServerConfiguration).

### Network.Http.AsyncStaticResolver.getRootDirectory

`def (const self)`

Returns the root directory used by the resolver as an instance of [System.Directory](system.directory#SystemDirectory).

### Network.Http.AsyncStaticResolver.new

`def (self, rootDirectory = System.Directory.current ())`

### Network.Http.AsyncStaticResolver.onDeleteRequest

`def (self, client, message)`

Handles a `DELETE` request by removing the target file.

### Network.Http.AsyncStaticResolver.onGetRequest

`def (self, client, message)`

Handles a `GET` request by serving the file described by the request target.

### Network.Http.AsyncStaticResolver.onHeadRequest

`def (self, client, message)`

Handles a `HEAD` request by serving the target file headers without a response body.

### Network.Http.AsyncStaticResolver.onOptionsRequest

`def (self, client, message)`

Handles an `OPTIONS` request by advertising the supported methods.

### Network.Http.AsyncStaticResolver.onPostRequest

`def (self, client, message)`

Handles a `POST` request by rejecting unsupported mutations.

### Network.Http.AsyncStaticResolver.onPutRequest

`def (self, client, message)`

Handles a `PUT` request by creating or updating the target file.

### Network.Http.AsyncStaticResolver.resolve

`def (self, message)`

Resolves the given `message` into a callback that can be invoked to serve the request. The `message`
parameter is an instance of [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage). If a matching route is found, the corresponding
callback is returned; otherwise `none` is returned.

### Network.Http.AsyncStaticResolver.resolveFile

`def (const self, target)`

Returns the file targeted by the given `target` path inside the configured root directory.

### Network.Http.AsyncStaticResolver.rootDirectory

`null`

Internal root directory.

### Network.Http.AsyncStaticResolver.setRootDirectory

`def (self, rootDirectory)`

Sets the root directory used by the resolver to the given `rootDirectory`.

### Network.Http.RequestHandler.channel

`null`

Internal channel.

### Network.Http.RequestHandler.close

`def (self)`

Closes the communication with the peer. This method calls the
[Network.EventChannel.close](network.channel#NetworkEventChannelclose) method of the underlying channel.
If the socket was successfully closed, [onClose](#NetworkHttpRequestHandleronClose) is called;
otherwise the socket will be closed later.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.RequestHandler.configuration

`null`

Internal configuration.

### Network.Http.RequestHandler.getConfiguration

`def (const self)`

Returns the handler's configuration as an instance of [Network.Http.ServerConfiguration](network.protocols.http.server#NetworkHttpServerConfiguration).

### Network.Http.RequestHandler.getEndpoint

`def (const self)`

Returns the underlying end point object. This method calls the
[Network.EventChannel.getEndpoint](Network.EventChannel.getEndpoint) method of the underlying
channel.

### Network.Http.RequestHandler.getEvents

`def (const self)`

Returns the events expected by the handler as mask of values from the
[Network.PollEvent](network.poller#NetworkPollEvent) enum. This method calls the
[Network.EventChannel.getEvents](network.channel#NetworkEventChannelgetEvents) method of the underlying
channel.

### Network.Http.RequestHandler.getHandle

`def (const self)`

Returns the handler's socket's handle as an instance of `mint::handle_t`. This method calls the
[Network.EventChannel.getHandle](network.channel#NetworkEventChannelgetHandle) method of the underlying channel.

### Network.Http.RequestHandler.getState

`def (const self)`

Returns the current state of the handler as a value of
[Network.Socket.State](network.socket#NetworkSocketState). This method calls the
[Network.EventChannel.getState](network.channel#NetworkEventChannelgetState) method of the underlying
channel.

### Network.Http.RequestHandler.isNonBlocking

`def (const self)`

Returns `true` if the channel performs I/O operations asynchronously
(i.e. read or write data without blocking other channels); otherwise
returns `false`. This method calls the
[Network.EventChannel.isNonBlocking](network.channel#NetworkEventChannelisNonBlocking) method of the underlying
channel.

### Network.Http.RequestHandler.new

`def (self, socket, configuration)`

Creates a new handler for the given `socket` client. The `socket` parameter must implement the
[Network.Socket](network.socket#NetworkSocket) interface. The `configuration` parameter is the default configuration provided by the
[Network.Http.Server](network.protocols.http.server#NetworkHttpServer).

### Network.Http.RequestHandler.notifyClosed

`def (self)`

Notifies the channel that the connection was closed by the peer. This
method calls the [Network.EventChannel.notifyClosed](network.channel#NetworkEventChannelnotifyClosed) method
of the underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.RequestHandler.notifyError

`def (self)`

Notifies the channel that the underlying end point has received an error.
This method calls the [Network.EventChannel.notifyClosed](network.channel#NetworkEventChannelnotifyClosed) method
of the underlying channel and an instance of [Exception.SocketError](exception.network#ExceptionSocketError)
is raised.

### Network.Http.RequestHandler.notifyReadable

`def (self)`

Notifies the context that the underlying channel is readable. This
method calls the [Network.EventChannel.notifyReadable](network.channel#NetworkEventChannelnotifyReadable)
method of the underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.RequestHandler.notifyWritable

`def (self)`

Notifies the channel that the underlying end point is writable. This
method calls the [Network.EventChannel.notifyWritable](network.channel#NetworkEventChannelnotifyWritable)
method of the underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.RequestHandler.onBadRequest

`def (self, client, message)`

This method can be rebound to handle unresolved requests. The `client`
parameter is the context that received the event. The `message`
parameter is the message containing the request.

### Network.Http.RequestHandler.onClose

`def (self, client)`

This method can be rebound to handle close events. The `client`
parameter is the context that received the event. This can be used
to cleanup a context or try to reconnect when the connection was
closed by the peer.

### Network.Http.RequestHandler.onMessage

`def (self, client)`

This method can be rebound to handle message events. The `client`
parameter is the context that received the event. The messages can
be accessed using the [read](#NetworkHttpRequestHandlerread) method.

The default implementation asks the resolver to resolve the message into a callback and invokes it with
the client context and the message. The resolver can be overridden by setting a new resolver in the
configuration object using [setConfiguration](#NetworkHttpRequestHandlersetConfiguration). The default resolver is an instance of
[Network.Http.StaticResolver](network.protocols.http.server#NetworkHttpStaticResolver) that serves files from the current working directory.

If the HTTP method does not match any of the expected values,
[onBadRequest](#NetworkHttpRequestHandleronBadRequest) is called instead.

> [!NOTE]
> This method can be called for one or more messages and will not be
> called until the underlying end point receive more data.
> The [read](#NetworkHttpRequestHandlerread) method should then be called by this method until
> `none` is returned.

### Network.Http.RequestHandler.onOpen

`def (self, client)`

This method can be rebound to handle connection success events. The
`client` parameter is the context that received the event. This
method can be used to begin exchanges with the peer.

### Network.Http.RequestHandler.onState

`def (self, client, % state)`

This method can be rebound to handle state change events. The `client`
parameter is the context that received the event and the `state` parameter
is the state that will be applied to the underlying channel. The previous
state can still be accessed with [getState](#NetworkHttpRequestHandlergetState) until the end of the method.

> [!WARNING]
> Calling [Network.Socket.setState](network.socket#NetworkSocketsetState) in this method can result in an
> infinite loop.

### Network.Http.RequestHandler.read

`def (self)`

Returns the next message object in the reply queue or `none` if no
more message is available. This method calls the
[Network.EventChannel.read](network.channel#NetworkEventChannelread) method of the underlying channel.

### Network.Http.RequestHandler.setConfiguration

`def (self, configuration)`

Sets the handler's configuration to `configuration`. The `configuration` parameter should be an instance
of [Network.Http.ServerConfiguration](network.protocols.http.server#NetworkHttpServerConfiguration).

### Network.Http.RequestHandler.setNonBlocking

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

### Network.Http.RequestHandler.write

`def (self, data)`

Pushes the message object described by `data` to the request queue.
This method calls the [Network.EventChannel.write](network.channel#NetworkEventChannelwrite) method
of the underlying channel.

The `data` parameter can be an instance of [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage);
otherwise an instance will be created using the default method
([setDefaultMethod](setDefaultMethod)), target ([setDefaultTarget](setDefaultTarget)) and
attributes ([setDefaultAttributes](setDefaultAttributes)) of the context.

### Network.Http.Resolver.resolve

`def (self, message)`

Resolves the given `message` into a callback that can be invoked to serve the request. The `message`
parameter is an instance of [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage). If a matching route is found, the corresponding
callback is returned; otherwise `none` is returned.

### Network.Http.Router.all

`def (self, path, callback)`

Registers a new route for all HTTP methods and the given `path`. The `callback` parameter is the function
that will be invoked when a request matches the path. The callback should accept two parameters: the
client context and the request message.

### Network.Http.Router.connect

`def (self, path, callback)`

Registers a new route for the 'CONNECT' method and the given `path`. The `callback` parameter is the function
that will be invoked when a request matches the method and path. The callback should accept two parameters:
the client context and the request message.

### Network.Http.Router.del

`def (self, path, callback)`

Registers a new route for the 'DELETE' method and the given `path`. The `callback` parameter is the function
that will be invoked when a request matches the method and path. The callback should accept two parameters:
the client context and the request message.

### Network.Http.Router.get

`def (self, path, callback)`

Registers a new route for the 'GET' method and the given `path`. The `callback` parameter is the function
that will be invoked when a request matches the method and path. The callback should accept two parameters:
the client context and the request message.

### Network.Http.Router.head

`def (self, path, callback)`

Registers a new route for the 'HEAD' method and the given `path`. The `callback` parameter is the function
that will be invoked when a request matches the method and path. The callback should accept two parameters:
the client context and the request message.

### Network.Http.Router.new

`def (self, routes = {})`

Creates a new router instance with the given `routes`. The `routes` parameter should be a dictionary of
dictionaries where the first level keys are HTTP methods and the second level keys are paths. The values
are callbacks that will be invoked when a request matches the method and path.

### Network.Http.Router.options

`def (self, path, callback)`

Registers a new route for the 'OPTIONS' method and the given `path`. The `callback` parameter is the function
that will be invoked when a request matches the method and path. The callback should accept two parameters:
the client context and the request message.

### Network.Http.Router.patch

`def (self, path, callback)`

Registers a new route for the 'PATCH' method and the given `path`. The `callback` parameter is the function
that will be invoked when a request matches the method and path. The callback should accept two parameters:
the client context and the request message.

### Network.Http.Router.post

`def (self, path, callback)`

Registers a new route for the 'POST' method and the given `path`. The `callback` parameter is the function
that will be invoked when a request matches the method and path. The callback should accept two parameters:
the client context and the request message.

### Network.Http.Router.put

`def (self, path, callback)`

Registers a new route for the 'PUT' method and the given `path`. The `callback` parameter is the function
that will be invoked when a request matches the method and path. The callback should accept two parameters:
the client context and the request message.

### Network.Http.Router.resolve

`def (self, message)`

Resolves the given `message` into a callback that can be invoked to serve the request. The `message`
parameter is an instance of [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage). If a matching route is found, the corresponding
callback is returned; otherwise `none` is returned.

### Network.Http.Router.route

`def (self, method, path, callback)`

Registers a new route for the given `method` and `path`. The `callback` parameter is the function that
will be invoked when a request matches the method and path. The callback should accept two parameters:
the client context and the request message.

### Network.Http.Router.routes

`{}`

Internal routes table.

### Network.Http.Router.trace

`def (self, path, callback)`

Registers a new route for the 'TRACE' method and the given `path`. The `callback` parameter is the function
that will be invoked when a request matches the method and path. The callback should accept two parameters:
the client context and the request message.

### Network.Http.Router.use

`def (self, path, callback)`

Registers a new route for all HTTP methods and the given `path`. The `callback` parameter is the function
that will be invoked when a request matches the path. The callback should accept two parameters: the
client context and the request message.

### Network.Http.Server.channel

`null`

Internal listening channel.

### Network.Http.Server.close

`def (self)`

Stops listening if the context was opened with [listen](#NetworkHttpServerlisten). This method calls the
[Network.EventChannel.close](network.channel#NetworkEventChannelclose) method of the underlying channel. If the socket was successfully closed,
[onClose](#NetworkHttpServeronClose) is called; otherwise the socket will be closed later.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.Server.configuration

`null`

Internal configuration.

### Network.Http.Server.getConfiguration

`def (const self)`

Returns the server's configuration as an instance of [Network.Http.ServerConfiguration](network.protocols.http.server#NetworkHttpServerConfiguration).

### Network.Http.Server.getEndpoint

`def (const self)`

Returns the underlying end point object. This method calls the
[Network.EventChannel.getEndpoint](Network.EventChannel.getEndpoint) method of the underlying
channel.

### Network.Http.Server.getEvents

`def (const self)`

Returns the events expected by the context as mask of values from the
[Network.PollEvent](network.poller#NetworkPollEvent) enum. This method calls the
[Network.EventChannel.getEvents](network.channel#NetworkEventChannelgetEvents) method of the underlying
channel.

### Network.Http.Server.getHandle

`def (const self)`

Returns the context's socket's handle as an instance of `mint::handle_t`. This method calls the
[Network.EventChannel.getHandle](network.channel#NetworkEventChannelgetHandle) method of the underlying channel.

### Network.Http.Server.getState

`def (const self)`

Returns the current state of the context as a value of
[Network.Socket.State](network.socket#NetworkSocketState). This method calls the
[Network.EventChannel.getState](network.channel#NetworkEventChannelgetState) method of the underlying
channel.

### Network.Http.Server.isNonBlocking

`def (const self)`

Returns `true` if the channel performs I/O operations asynchronously
(i.e. read or write data without blocking other channels); otherwise
returns `false`. This method calls the
[Network.EventChannel.isNonBlocking](network.channel#NetworkEventChannelisNonBlocking) method of the underlying
channel.

### Network.Http.Server.listen

`def (self, endpoint)`

Tells the channel to listen for incoming connections on address configured by `endpoint`. Returns `true`
on success; otherwise returns `false`. This method calls the [Network.EventChannel.listen](network.channel#NetworkEventChannellisten) method of the
underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.Server.new

`def (self, socket, RequestHandler = Network.Http.RequestHandler)`

Creates a new server context for the given `socket`. The `socket` parameter must implement the
[Network.Socket](network.socket#NetworkSocket) interface.

The `RequestHandler` can provide a class that will be used to create clients context on client
connection.

### Network.Http.Server.notifyClosed

`def (self)`

Notifies the channel that the connection was closed by the peer. This
method calls the [Network.EventChannel.notifyClosed](network.channel#NetworkEventChannelnotifyClosed) method
of the underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.Server.notifyConnection

`def (self)`

Notifies the channel that the underlying end point has received
a new connection request. This method calls the
[Network.EventChannel.notifyConnection](network.channel#NetworkEventChannelnotifyConnection) method of the
underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.Server.notifyError

`def (self)`

Notifies the channel that the underlying end point has received an error.
This method calls the [Network.EventChannel.notifyClosed](network.channel#NetworkEventChannelnotifyClosed) method
of the underlying channel and an instance of [Exception.SocketError](exception.network#ExceptionSocketError)
is raised.

### Network.Http.Server.notifyReadable

`def (self)`

Notifies the context that the underlying channel is readable. This
method calls the [Network.EventChannel.notifyReadable](network.channel#NetworkEventChannelnotifyReadable)
method of the underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.Server.notifyWritable

`def (self)`

Notifies the channel that the underlying end point is writable. This
method calls the [Network.EventChannel.notifyWritable](network.channel#NetworkEventChannelnotifyWritable)
method of the underlying channel.

Raises [Exception.SocketError](exception.network#ExceptionSocketError) on error.

### Network.Http.Server.onAccept

`def (self, client)`

This method can be rebound to handle client connection events. The
`client` parameter is the handler that received the event. This
method can be used to begin exchanges with the peer.

### Network.Http.Server.onClose

`def (self, server)`

This method can be rebound to handle close events. The `server`
parameter is the context that received the event. This can be used
to cleanup a context or try to reconnect when the connection was
closed by the peer.

### Network.Http.Server.onOpen

`def (self, server)`

This method can be rebound to handle connection success events. The
`server` parameter is the context that received the event. This
method can be used to begin exchanges with the peer.

### Network.Http.Server.onState

`def (self, server, % state)`

This method can be rebound to handle state change events. The `server`
parameter is the context that received the event and the `state` parameter
is the state that will be applied to the underlying channel. The previous
state can still be accessed with [getState](#NetworkHttpServergetState) until the end of the method.

> [!WARNING]
> Calling [Network.Socket.setState](network.socket#NetworkSocketsetState) in this method can result in an
> infinite loop.

### Network.Http.Server.setConfiguration

`def (self, configuration)`

Sets the server's configuration to `configuration`. The `configuration` parameter should be an instance
of [Network.Http.ServerConfiguration](network.protocols.http.server#NetworkHttpServerConfiguration).

### Network.Http.Server.setNonBlocking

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

### Network.Http.Server.watchedBy

`def (self, poller)`

Makes the server watched by `poller`. The `poller` parameter should be an instance of [Network.Poller](network.poller#NetworkPoller)
that will be used to watch for network events on the server. [Network.Poller.watch](network.poller#NetworkPollerwatch) will be
automatically called for the server and also all the create client contexts.

### Network.Http.ServerConfiguration.attributes

`{}`

Server's default HTTP attributes.

### Network.Http.ServerConfiguration.resolver

`none`

Server's request resolver.

### Network.Http.StaticResolver.getRootDirectory

`def (const self)`

Returns the root directory used by the resolver as an instance of [System.Directory](system.directory#SystemDirectory).

### Network.Http.StaticResolver.new

`def (self, rootDirectory = System.Directory.current ())`

Creates a new static resolver that serves files from the given `rootDirectory`. The `rootDirectory`
parameter should be a string representing the path to the root directory or an instance of
[System.Directory](system.directory#SystemDirectory).

### Network.Http.StaticResolver.onDeleteRequest

`def (self, client, message)`

Handles a `DELETE` request by removing the target file.

### Network.Http.StaticResolver.onGetRequest

`def (self, client, message)`

Handles a `GET` request by serving the file described by the request target.

### Network.Http.StaticResolver.onHeadRequest

`def (self, client, message)`

Handles a `HEAD` request by serving the target file headers without a response body.

### Network.Http.StaticResolver.onOptionsRequest

`def (self, client, message)`

Handles an `OPTIONS` request by advertising the supported methods.

### Network.Http.StaticResolver.onPostRequest

`def (self, client, message)`

Handles a `POST` request by rejecting unsupported mutations.

### Network.Http.StaticResolver.onPutRequest

`def (self, client, message)`

Handles a `PUT` request by creating or updating the target file.

### Network.Http.StaticResolver.resolve

`def (self, message)`

Resolves the given `message` into a callback that can be invoked to serve the request. The `message`
parameter is an instance of [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage). If a matching route is found, the corresponding
callback is returned; otherwise `none` is returned.

### Network.Http.StaticResolver.resolveFile

`def (const self, target)`

Returns the file targeted by the given `target` path inside the configured root directory.

### Network.Http.StaticResolver.rootDirectory

`null`

Internal root directory.

### Network.Http.StaticResolver.setRootDirectory

`def (self, rootDirectory)`

Sets the root directory used by the resolver to the given `rootDirectory`.

