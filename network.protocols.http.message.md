# Module `network.protocols.http.message`

## Description

`load network.protocols.http.message`

This module provides the [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage) class which implement the
structure of the messages used by [Network.Http.Serializer](network.protocols.http.serializer#NetworkHttpSerializer).

## Packages

* [[Network|Package Network]]
* [[Network.Http|Package Network.Http]]

## Classes

### Network.Http.Message

This class provides a structure for the messages used by
[Network.Http.Serializer](network.protocols.http.serializer#NetworkHttpSerializer) and the [Network.Http](network.protocols.http#NetworkHttp) protocol. It
provides helpers for reading and writing messages informations and
for messages encoding de decoding.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [decode](#NetworkHttpMessagedecode) | Creates an instance of `Network.Http.Message.Network.Http.Message` from an inst... |
| `const`  | [encode](#NetworkHttpMessageencode) | Returns the content of the message as an instance of `Network.Http.Message.Ser`... |
| `@` `const`  | [from](#NetworkHttpMessagefrom) | Returns an instance of `Network.Http.Message.Network.Http.Message` from `data`. If ``... |
| `const`  | [getBody](#NetworkHttpMessagegetBody) | Returns the body of the message as an instance of `Network.Http.Message.Serial`... |
| `const`  | [getBodyText](#NetworkHttpMessagegetBodyText) | Returns the body of the message as an instance of string.  |
| `const`  | [getHeader](#NetworkHttpMessagegetHeader) | Returns the value of the field `name` of the header.  |
| `const`  | [getMethod](#NetworkHttpMessagegetMethod) | Returns the method of the message as a string.  |
| `const`  | [getStatusCode](#NetworkHttpMessagegetStatusCode) | Returns the status code of the message as a number.  |
| `const`  | [getStatusText](#NetworkHttpMessagegetStatusText) | Returns the status message of the message as a string.  |
| `const`  | [getTarget](#NetworkHttpMessagegetTarget) | Returns the target of the message as a string.  |
| `const`  | [isTextual](#NetworkHttpMessageisTextual) | Returns true if the message is textual; false otherwise.  |
| `const`  | [new](#NetworkHttpMessagenew) | Creates a new empty message.  |
| `const`  | [setBody](#NetworkHttpMessagesetBody) | Sets the body of the message to `body`. The `Content-Length` header will be autom... |
| `const`  | [setHeader](#NetworkHttpMessagesetHeader) | Sets the field `name` of the header to `value`.  |
| `const`  | [setMethod](#NetworkHttpMessagesetMethod) | Sets the method of the message to `method` on the given `target`. The `method` para... |
| `const`  | [setStatus](#NetworkHttpMessagesetStatus) | Sets the status code of the message to `code`. If the `message` parameter is give... |
| `const`  | [toString](#NetworkHttpMessagetoString) | Returns the content of the message as a string including headers and body, wi... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [body](#NetworkHttpMessagebody) | Internal message body.  |
| `final`  | [code](#NetworkHttpMessagecode) |  |
| `final`  | [headers](#NetworkHttpMessageheaders) | Internal header fields.  |
| `final`  | [message](#NetworkHttpMessagemessage) |  |
| `final`  | [method](#NetworkHttpMessagemethod) | Internal method (request only).  |
| `final`  | [target](#NetworkHttpMessagetarget) | Internal target (request only).  |
| `final`  | [version](#NetworkHttpMessageversion) | Internal protocol version.  |



## Constants

* [Network.Http.Status](#NetworkHttpStatus)

## Descriptions

### Network.Http.Message.body

`null`

Internal message body.

### Network.Http.Message.code

`none`

### Network.Http.Message.decode

`def (data, length)`

Creates an instance of [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage) from an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream) given by
`data`. The `length` parameter is the number of bytes to be used to create the message.

### Network.Http.Message.encode

`def (const self)`

Returns the content of the message as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

### Network.Http.Message.from

`def (data)`

Returns an instance of [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage) from `data`.

If `data` is an instance of [Network.Http.Message](network.protocols.http.message#NetworkHttpMessage), this instance is returned; otherwise an new
instance is created from it.

### Network.Http.Message.getBody

`def (const self)`

Returns the body of the message as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

### Network.Http.Message.getBodyText

`def (const self)`

Returns the body of the message as an instance of string.

### Network.Http.Message.getHeader

`def (const self, name)`

Returns the value of the field `name` of the header.

### Network.Http.Message.getMethod

`def (const self)`

Returns the method of the message as a string.

### Network.Http.Message.getStatusCode

`def (const self)`

Returns the status code of the message as a number.

### Network.Http.Message.getStatusText

`def (const self)`

Returns the status message of the message as a string.

### Network.Http.Message.getTarget

`def (const self)`

Returns the target of the message as a string.

### Network.Http.Message.headers

`{}`

Internal header fields.

### Network.Http.Message.isTextual

`def (const self)`

Returns true if the message is textual; false otherwise.

### Network.Http.Message.message

`none`

### Network.Http.Message.method

`none`

Internal method (request only).

### Network.Http.Message.new

`def (self)`

Creates a new empty message.

`def (self, identifier, complement = none)`

Creates a new message described by `identifier`.

If `identifier` is a number, it is used as a status code to create
a response message. The `complement` parameter can then provides a
status message; otherwise the message will be guessed from the code.

If `identifier` is a number, it is used as an HTTP method to create
a request message.  The `complement` parameter can then provides a
target URI.

Raises [Exception.TypeError](exception.exception#ExceptionTypeError) otherwise.

### Network.Http.Message.setBody

`def (self, body, contentType = none)`

Sets the body of the message to `body`. The `Content-Length` header
will be automatically updated using the length of the body. If the
`contentType` parameter is given, the value of the parameter will
be used to setup the `Content-Type` header; otherwise the value
will be guessed from the content of `body`.

### Network.Http.Message.setHeader

`def (self, name, value)`

Sets the field `name` of the header to `value`.

### Network.Http.Message.setMethod

`def (self, method, target)`

Sets the method of the message to `method` on the given `target`.

The `method` parameter should be one of `'GET'`, `'HEAD'`,
`'POST'`, `'PUT'`, `'DELETE'`, `'CONNECT'`, `'OPTIONS'`,
`'TRACE'` or `'PATCH'`.

### Network.Http.Message.setStatus

`def (self, code, message = none)`

Sets the status code of the message to `code`. If the `message`
parameter is given, the value of the parameter will be used as
the status message; otherwise the message will be guessed from
the status code.

### Network.Http.Message.target

`none`

Internal target (request only).

### Network.Http.Message.toString

`def (const self)`

Returns the content of the message as a string including headers and body, with CRLF line endings
converted to LF. Non-textual body content is represented as base64.

### Network.Http.Message.version

`'HTTP/1.0'`

Internal protocol version.

### Network.Http.Status

`{100 : "Continue", 101 : "Switching Protocols", 103 : "Early Hints", 200 : "OK", 201 : "Created", 202 : "Accepted", 203 : "Non-Authoritative Information", 204 : "No Content", 205 : "Reset Content", 206 : "Partial Content", 300 : "Multiple Choices", 301 : "Moved Permanently", 302 : "Found", 303 : "See Other", 304 : "Not Modified", 307 : "Temporary Redirect", 308 : "Permanent Redirect", 400 : "Bad Request", 401 : "Unauthorized", 402 : "Payment Required", 403 : "Forbidden", 404 : "Not Found", 405 : "Method Not Allowed", 406 : "Not Acceptable", 407 : "Proxy Authentication Required", 408 : "Request Timeout", 409 : "Conflict", 410 : "Gone", 411 : "Length Required", 412 : "Precondition Failed", 413 : "Payload Too Large", 414 : "URI Too Long", 415 : "Unsupported Media Type", 416 : "Range Not Satisfiable", 417 : "Expectation Failed", 418 : "I'm a teapot", 422 : "Unprocessable Entity", 425 : "Too Early", 426 : "Upgrade Required", 428 : "Precondition Required", 429 : "Too Many Requests", 431 : "Request Header Fields Too Large", 451 : "Unavailable For Legal Reasons", 500 : "Internal Server Error", 501 : "Not Implemented", 502 : "Bad Gateway", 503 : "Service Unavailable", 504 : "Gateway Timeout", 505 : "HTTP Version Not Supported", 506 : "Variant Also Negotiates", 507 : "Insufficient Storage", 508 : "Loop Detected", 510 : "Not Extended", 511 : "Network Authentication Required"}`

This hash provides the mapping between an HTTP status code and its message.

