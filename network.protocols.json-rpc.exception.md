# Module `network.protocols.json-rpc.exception`

## Description

`load network.protocols.json-rpc.exception`

This module provides classes to store exception contexts raised by the
[Network.JsonRpc](Network.JsonRpc) module.

## Packages

* [[Network|Package Network]]
* [[Network.JsonRpc|Package Network.JsonRpc]]

## Classes

### Network.JsonRpc.Exception

This class provides the context of an exception raised by the
[Network.JsonRpc](network.protocols.json-rpc#NetworkJsonRpc) protocol.

#### Inherits

* [Exception.Exception](exception.exception#ExceptionException)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!=](#NetworkJsonRpcException-1) | Returns `false` if `self` is the same error as `other`; otherwise returns `true`.  |
| `const`  | [==](#NetworkJsonRpcException-2) | Returns `true` if `self` is the same error as `other`; otherwise returns `false`.  |
| `@` `const`  | [fromHash](#NetworkJsonRpcExceptionfromHash) | Creates a new instance of `Network.JsonRpc.Exception.Network.JsonRpc.Exception`... |
| `const`  | [getCode](#NetworkJsonRpcExceptiongetCode) | Returns the error code of the exception.  |
| `const`  | [getData](#NetworkJsonRpcExceptiongetData) | Returns the error data of the exception.  |
| `const`  | [getMessage](#NetworkJsonRpcExceptiongetMessage) | Returns the error message of the exception.  |
| `@` `const`  | [isServerErrorCode](#NetworkJsonRpcExceptionisServerErrorCode) | Returns `true` if `code` is a JSON RPC server error code; otherwise returns `false`.  |
| `const`  | [new](#NetworkJsonRpcExceptionnew) | Creates a new context. The `code` parameter provides the error code of the exce... |
| `const`  | [toHash](#NetworkJsonRpcExceptiontoHash) | Returns the error as a hash that can be used to create an instance of `Network`... |
| `const`  | [toString](#NetworkJsonRpcExceptiontoString) | Returns the exception informations as a string.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [code](#NetworkJsonRpcExceptioncode) | Internal error code.  |
| `final`  | [data](#NetworkJsonRpcExceptiondata) | Internal error data.  |
| `final`  | [message](#NetworkJsonRpcExceptionmessage) | Internal error message.  |



## Constants

* [Network.JsonRpc.ErrorCode](#NetworkJsonRpcErrorCode)

## Functions

* [Network.JsonRpc.InternalError](#NetworkJsonRpcInternalError)
* [Network.JsonRpc.InvalidParams](#NetworkJsonRpcInvalidParams)
* [Network.JsonRpc.InvalidRequest](#NetworkJsonRpcInvalidRequest)
* [Network.JsonRpc.MethodNotFound](#NetworkJsonRpcMethodNotFound)
* [Network.JsonRpc.ParseError](#NetworkJsonRpcParseError)
* [Network.JsonRpc.RequestCancelled](#NetworkJsonRpcRequestCancelled)
* [Network.JsonRpc.ServerError](#NetworkJsonRpcServerError)

## Descriptions

### Network.JsonRpc.ErrorCode

`{- 32700 : 'Parse Error', - 32600 : 'Invalid Request', - 32601 : 'Method Not Found', - 32602 : 'Invalid Params', - 32602 : 'Internal Error', - 32800 : 'Request Cancelled'}`

This hash provides the mapping between a JSON PRC error code and its message.

### Network.JsonRpc.Exception.!=

`def (const self, const other)`

Returns `false` if `self` is the same error as `other`; otherwise
returns `true`.

### Network.JsonRpc.Exception.==

`def (const self, const other)`

Returns `true` if `self` is the same error as `other`; otherwise
returns `false`.

### Network.JsonRpc.Exception.code

`none`

Internal error code.

### Network.JsonRpc.Exception.data

`none`

Internal error data.

### Network.JsonRpc.Exception.fromHash

`def (error)`

Creates a new instance of [Network.JsonRpc.Exception](network.protocols.json-rpc.exception#NetworkJsonRpcException) from a hash.

### Network.JsonRpc.Exception.getCode

`def (const self)`

Returns the error code of the exception.

### Network.JsonRpc.Exception.getData

`def (const self)`

Returns the error data of the exception.

### Network.JsonRpc.Exception.getMessage

`def (const self)`

Returns the error message of the exception.

### Network.JsonRpc.Exception.isServerErrorCode

`def (code)`

Returns `true` if `code` is a JSON RPC server error code; otherwise
returns `false`.

### Network.JsonRpc.Exception.message

`none`

Internal error message.

### Network.JsonRpc.Exception.new

`def (self, code, message = none, data = none)`

Creates a new context. The `code` parameter provides the error
code of the exception as a number. If the `message` parameter is
given, the value of the parameter will be used as the error message;
otherwise the message will be guessed from the error code. The `data`
parameter can provide extra data for the error message.

### Network.JsonRpc.Exception.toHash

`def (const self)`

Returns the error as a hash that can be used to create an instance
of [Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage).

### Network.JsonRpc.Exception.toString

`def (const self)`

Returns the exception informations as a string.

### Network.JsonRpc.InternalError

`def (data = none)`

Creates a new instance of [Network.JsonRpc.Exception](network.protocols.json-rpc.exception#NetworkJsonRpcException) for an internal
error.

### Network.JsonRpc.InvalidParams

`def (data = none)`

Creates a new instance of [Network.JsonRpc.Exception](network.protocols.json-rpc.exception#NetworkJsonRpcException) for an invalid
parameter.

### Network.JsonRpc.InvalidRequest

`def (data = none)`

Creates a new instance of [Network.JsonRpc.Exception](network.protocols.json-rpc.exception#NetworkJsonRpcException) for an invalid
request.

### Network.JsonRpc.MethodNotFound

`def (data = none)`

Creates a new instance of [Network.JsonRpc.Exception](network.protocols.json-rpc.exception#NetworkJsonRpcException) for a method
not found.

### Network.JsonRpc.ParseError

`def (data = none)`

Creates a new instance of [Network.JsonRpc.Exception](network.protocols.json-rpc.exception#NetworkJsonRpcException) for a parse
error.

### Network.JsonRpc.RequestCancelled

`def (data = none)`

Creates a new instance of [Network.JsonRpc.Exception](network.protocols.json-rpc.exception#NetworkJsonRpcException) for a cancelled
request.

### Network.JsonRpc.ServerError

`def (code, message = none, data = none)`

Creates a new instance of [Network.JsonRpc.Exception](network.protocols.json-rpc.exception#NetworkJsonRpcException) for a server
error.

