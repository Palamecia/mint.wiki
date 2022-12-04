# Module `network.protocols.json-rpc.message`

## Description

`load network.protocols.json-rpc.message`

This module provides the [Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage) class which implement the
structure of the messages used by [Network.JsonRpc.Serializer](network.protocols.json-rpc.serializer#NetworkJsonRpcSerializer).

## Packages

* [[Network|Package Network]]
* [[Network.JsonRpc|Package Network.JsonRpc]]

## Classes

### Network.JsonRpc.Message

This class provides a structure for the messages used by
[Network.JsonRpc.Serializer](network.protocols.json-rpc.serializer#NetworkJsonRpcSerializer) and the [Network.JsonRpc](network.protocols.json-rpc#NetworkJsonRpc) protocol. It
provides helpers for reading and writing messages informations and
for messages encoding de decoding.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [[]](#NetworkJsonRpcMessage-1) | Returns the value of the `key` attribute of the body of the message.  |
| `const`  | [[]=](#NetworkJsonRpcMessage-2) | Sets the `key` attribute of the body of the message to `value`.  |
| `@` `const`  | [decode](#NetworkJsonRpcMessagedecode) | Creates an instance of `Network.JsonRpc.Message.Network.JsonRpc.Message` from a... |
| `const`  | [encode](#NetworkJsonRpcMessageencode) | Returns the content of the message as an instance of `Network.JsonRpc.Message.`... |
| `@` `const`  | [from](#NetworkJsonRpcMessagefrom) | Returns an instance of `Network.JsonRpc.Message.Network.JsonRpc.Message` from `data`... |
| `@` `const`  | [fromString](#NetworkJsonRpcMessagefromString) | Creates a new instance of `Network.JsonRpc.Message.Network.JsonRpc.Message` fro... |
| `const`  | [getBody](#NetworkJsonRpcMessagegetBody) | Returns the body of the message as a hash.  |
| `const`  | [getBodyText](#NetworkJsonRpcMessagegetBodyText) | Returns the body of the message as a string.  |
| `const`  | [getHeader](#NetworkJsonRpcMessagegetHeader) | Returns the value of the field `name` of the header.  |
| `const`  | [in](#NetworkJsonRpcMessagein) | Returns `true` if the body of the message contains the `key` attribute; otherwise... |
| `const`  | [new](#NetworkJsonRpcMessagenew) | Creates a new empty message.  |
| `const`  | [setBody](#NetworkJsonRpcMessagesetBody) | Sets the body of the message to `body`. The `Content-Length` header will be autom... |
| `const`  | [setHeader](#NetworkJsonRpcMessagesetHeader) | Sets the field `name` of the header to `value`.  |
| `const`  | [toString](#NetworkJsonRpcMessagetoString) | Returns the content of the message as a string including headers and body, wi... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [body](#NetworkJsonRpcMessagebody) | Internal message body.  |
| `final`  | [headers](#NetworkJsonRpcMessageheaders) | Internal header data.  |



## Descriptions

### Network.JsonRpc.Message.[]

`def (const self, const key)`

Returns the value of the `key` attribute of the body of the
message.

### Network.JsonRpc.Message.[]=

`def (self, const key, value)`

Sets the `key` attribute of the body of the message to `value`.

### Network.JsonRpc.Message.body

`{}`

Internal message body.

### Network.JsonRpc.Message.decode

`def (data, length)`

Creates an instance of [Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage) from an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream) given by
`data`. The `length` parameter is the number of bytes to be used to create the message.

### Network.JsonRpc.Message.encode

`def (const self)`

Returns the content of the message as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

### Network.JsonRpc.Message.from

`def (data)`

Returns an instance of [Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage) from `data`.

If `data` is an instance of [Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage), this instance is returned; otherwise an new
instance is created from it.

### Network.JsonRpc.Message.fromString

`def (body, attributes = {})`

Creates a new instance of [Network.JsonRpc.Message](network.protocols.json-rpc.message#NetworkJsonRpcMessage) from a string.
The `body` parameter should be a string representation of the
body of the message. The `attributes` parameter can also be given
to setup the attributes of the header.

### Network.JsonRpc.Message.getBody

`def (const self)`

Returns the body of the message as a hash.

### Network.JsonRpc.Message.getBodyText

`def (const self)`

Returns the body of the message as a string.

### Network.JsonRpc.Message.getHeader

`def (const self, name)`

Returns the value of the field `name` of the header.

### Network.JsonRpc.Message.headers

`{}`

Internal header data.

### Network.JsonRpc.Message.in

`def (const self, const key)`

Returns `true` if the body of the message contains the `key`
attribute; otherwise returns `false`.

`def (const self)`

Returns an iterator containing iterators on the key and value of
each attribute of the body of the message.

### Network.JsonRpc.Message.new

`def (self)`

Creates a new empty message.

`def (self, body, attributes = {})`

Creates a new message described by `body`. The `attributes`
parameter can also be given to setup the attributes of the
header.

If `body` is a hash, it is used as the body of the message.

If `body` is an instance of [Serializer.JsonStream](serializer.json-stream#SerializerJsonStream), this
instance is read to create the body of the message.

Raises [Exception.TypeError](exception.exception#ExceptionTypeError) otherwise.

### Network.JsonRpc.Message.setBody

`def (self, body)`

Sets the body of the message to `body`. The `Content-Length` header
will be automatically updated using the length of the body.

### Network.JsonRpc.Message.setHeader

`def (self, name, value)`

Sets the field `name` of the header to `value`.

### Network.JsonRpc.Message.toString

`def (const self)`

Returns the content of the message as a string including headers and body, with CRLF line endings
converted to LF.

