# Module `network.protocols.json-rpc`

## Description

This module provides the JSON-RPC protocol implementation. It exposes
event-driven client and server wrappers for use with [Network.Poller](network.poller#NetworkPoller) and
coroutine-friendly async wrappers for use with [Runtime.Scheduler](runtime.scheduler#RuntimeScheduler).

## Packages

* [[Network|Package Network]]
* [[Network.JsonRpc|Package Network.JsonRpc]]

## Classes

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

* [Network.JsonRpc.ErrorCode](network.protocols.json-rpc.exception#NetworkJsonRpcErrorCode)

## Functions

* [Network.JsonRpc.InternalError](network.protocols.json-rpc.exception#NetworkJsonRpcInternalError)
* [Network.JsonRpc.InvalidParams](network.protocols.json-rpc.exception#NetworkJsonRpcInvalidParams)
* [Network.JsonRpc.InvalidRequest](network.protocols.json-rpc.exception#NetworkJsonRpcInvalidRequest)
* [Network.JsonRpc.MethodNotFound](network.protocols.json-rpc.exception#NetworkJsonRpcMethodNotFound)
* [Network.JsonRpc.ParseError](network.protocols.json-rpc.exception#NetworkJsonRpcParseError)
* [Network.JsonRpc.RequestCancelled](network.protocols.json-rpc.exception#NetworkJsonRpcRequestCancelled)
* [Network.JsonRpc.ServerError](network.protocols.json-rpc.exception#NetworkJsonRpcServerError)

