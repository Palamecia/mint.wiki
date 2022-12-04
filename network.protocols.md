# Module `network.protocols`

## Description

This module groups protocol-specific helpers for layers 5 to 7 of the OSI
model. Each protocol package is organized inside the [Network](network#Network) package and
usually provides three kinds of classes:

- A `Message` class for constructing and manipulating protocol-specific
  messages.
- A `Serializer` class implementing the [network.serializers](network.serializers)
  interface to convert message objects to and from a byte stream.
- Client and server classes that expose the transport-level API used by the
  higher-level channel abstractions.

The client and server wrappers are split by execution model:

- `Client` and `Server` provide event-based implementations intended for use
  with [Network.Poller](network.poller#NetworkPoller) and the event-driven channel layer.
- `AsyncClient` and `AsyncServer` provide coroutine-friendly implementations
  intended for use with [Runtime.Scheduler](runtime.scheduler#RuntimeScheduler) and the async channel layer.

This makes it possible to use the same protocol abstraction from either an
event-driven application or a coroutine-based application.

## Packages

* [[Network|Package Network]]
* [[Network.Ftp|Package Network.Ftp]]
* [[Network.Http|Package Network.Http]]
* [[Network.JsonRpc|Package Network.JsonRpc]]

## Classes

* [Network.Ftp.Client](network.protocols.ftp.client#NetworkFtpClient)
* [Network.Http.AbstractRequestHandler](network.protocols.http.server#NetworkHttpAbstractRequestHandler)
* [Network.Http.AsyncClient](network.protocols.http.client#NetworkHttpAsyncClient)
* [Network.Http.AsyncRequestHandler](network.protocols.http.server#NetworkHttpAsyncRequestHandler)
* [Network.Http.AsyncSerializer](network.protocols.http.serializer#NetworkHttpAsyncSerializer)
* [Network.Http.AsyncServer](network.protocols.http.server#NetworkHttpAsyncServer)
* [Network.Http.AsyncStaticResolver](network.protocols.http.server#NetworkHttpAsyncStaticResolver)
* [Network.Http.Client](network.protocols.http.client#NetworkHttpClient)
* [Network.Http.ClientConfiguration](network.protocols.http.client#NetworkHttpClientConfiguration)
* [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage)
* [Network.Http.RequestHandler](network.protocols.http.server#NetworkHttpRequestHandler)
* [Network.Http.Resolver](network.protocols.http.server#NetworkHttpResolver)
* [Network.Http.Router](network.protocols.http.server#NetworkHttpRouter)
* [Network.Http.Serializer](network.protocols.http.serializer#NetworkHttpSerializer)
* [Network.Http.Server](network.protocols.http.server#NetworkHttpServer)
* [Network.Http.ServerConfiguration](network.protocols.http.server#NetworkHttpServerConfiguration)
* [Network.Http.StaticResolver](network.protocols.http.server#NetworkHttpStaticResolver)
* [Network.JsonRpc.AbstractRequestHandler](network.protocols.json-rpc.server#NetworkJsonRpcAbstractRequestHandler)
* [Network.JsonRpc.AsyncClient](network.protocols.json-rpc.client#NetworkJsonRpcAsyncClient)
* [Network.JsonRpc.AsyncRequestHandler](network.protocols.json-rpc.server#NetworkJsonRpcAsyncRequestHandler)
* [Network.JsonRpc.AsyncSerializer](network.protocols.json-rpc.serializer#NetworkJsonRpcAsyncSerializer)
* [Network.JsonRpc.AsyncServer](network.protocols.json-rpc.server#NetworkJsonRpcAsyncServer)
* [Network.JsonRpc.Client](network.protocols.json-rpc.client#NetworkJsonRpcClient)
* [Network.JsonRpc.ClientConfiguration](network.protocols.json-rpc.client#NetworkJsonRpcClientConfiguration)
* [Network.JsonRpc.Exception](network.protocols.json-rpc.exception#NetworkJsonRpcException)
* [Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage)
* [Network.JsonRpc.RequestHandler](network.protocols.json-rpc.server#NetworkJsonRpcRequestHandler)
* [Network.JsonRpc.Serializer](network.protocols.json-rpc.serializer#NetworkJsonRpcSerializer)
* [Network.JsonRpc.Server](network.protocols.json-rpc.server#NetworkJsonRpcServer)
* [Network.JsonRpc.ServerConfiguration](network.protocols.json-rpc.server#NetworkJsonRpcServerConfiguration)

## Constants

* [Network.Http.Status](network.protocols.http.message#NetworkHttpStatus)
* [Network.JsonRpc.ErrorCode](network.protocols.json-rpc.exception#NetworkJsonRpcErrorCode)

## Functions

* [Network.JsonRpc.InternalError](network.protocols.json-rpc.exception#NetworkJsonRpcInternalError)
* [Network.JsonRpc.InvalidParams](network.protocols.json-rpc.exception#NetworkJsonRpcInvalidParams)
* [Network.JsonRpc.InvalidRequest](network.protocols.json-rpc.exception#NetworkJsonRpcInvalidRequest)
* [Network.JsonRpc.MethodNotFound](network.protocols.json-rpc.exception#NetworkJsonRpcMethodNotFound)
* [Network.JsonRpc.ParseError](network.protocols.json-rpc.exception#NetworkJsonRpcParseError)
* [Network.JsonRpc.RequestCancelled](network.protocols.json-rpc.exception#NetworkJsonRpcRequestCancelled)
* [Network.JsonRpc.ServerError](network.protocols.json-rpc.exception#NetworkJsonRpcServerError)

