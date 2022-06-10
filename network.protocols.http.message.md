# Module

`load network.protocols.http.message`



# Packages

* [[Network|Package Network]]
* [[Network.Http|Package Network.Http]]

# Classes

## Network.Http.Message



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [body](#NetworkHttpMessagebody) |  |
| `-`  | [code](#NetworkHttpMessagecode) |  |
| `+`  | [decode](#NetworkHttpMessagedecode) |  |
| `+`  | [encode](#NetworkHttpMessageencode) |  |
| `+`  | [getAttribute](#NetworkHttpMessagegetAttribute) |  |
| `+`  | [getBody](#NetworkHttpMessagegetBody) |  |
| `+`  | [getMethode](#NetworkHttpMessagegetMethode) |  |
| `+`  | [getStatusCode](#NetworkHttpMessagegetStatusCode) |  |
| `+`  | [getStatusText](#NetworkHttpMessagegetStatusText) |  |
| `+`  | [getTarget](#NetworkHttpMessagegetTarget) |  |
| `-`  | [headers](#NetworkHttpMessageheaders) |  |
| `-`  | [message](#NetworkHttpMessagemessage) |  |
| `-`  | [methode](#NetworkHttpMessagemethode) |  |
| `+`  | [new](#NetworkHttpMessagenew) |  |
| `+`  | [setAttribute](#NetworkHttpMessagesetAttribute) |  |
| `+`  | [setBody](#NetworkHttpMessagesetBody) |  |
| `+`  | [setMethode](#NetworkHttpMessagesetMethode) |  |
| `+`  | [setStatus](#NetworkHttpMessagesetStatus) |  |
| `-`  | [target](#NetworkHttpMessagetarget) |  |
| `-`  | [version](#NetworkHttpMessageversion) |  |


# Constants

* [Network.Http.Status](#NetworkHttpStatus)

# Descriptions

## Network.Http.Message.body

`none`



## Network.Http.Message.code

`none`



## Network.Http.Message.decode

`def (self, stream, length)`



## Network.Http.Message.encode

`def (self)`



## Network.Http.Message.getAttribute

`def (const self, name)`



## Network.Http.Message.getBody

`def (const self)`



## Network.Http.Message.getMethode

`def (const self)`



## Network.Http.Message.getStatusCode

`def (const self)`



## Network.Http.Message.getStatusText

`def (const self)`



## Network.Http.Message.getTarget

`def (const self)`



## Network.Http.Message.headers

`{}`



## Network.Http.Message.message

`none`



## Network.Http.Message.methode

`none`



## Network.Http.Message.new

`def (self)`



`def (self, identifier, complement = none)`



## Network.Http.Message.setAttribute

`def (self, name, value)`



## Network.Http.Message.setBody

`def (self, body, contentType = none)`



## Network.Http.Message.setMethode

`def (self, methode, target)`



## Network.Http.Message.setStatus

`def (self, code, message = none)`



## Network.Http.Message.target

`none`



## Network.Http.Message.version

`'HTTP/1.0'`



## Network.Http.Status

`{100 : "Continue", 101 : "Switching Protocols", 103 : "Early Hints", 200 : "OK", 201 : "Created", 202 : "Accepted", 203 : "Non-Authoritative Information", 204 : "No Content", 205 : "Reset Content", 206 : "Partial Content", 300 : "Multiple Choices", 301 : "Moved Permanently", 302 : "Found", 303 : "See Other", 304 : "Not Modified", 307 : "Temporary Redirect", 308 : "Permanent Redirect", 400 : "Bad Request", 401 : "Unauthorized", 402 : "Payment Required", 403 : "Forbidden", 404 : "Not Found", 405 : "Method Not Allowed", 406 : "Not Acceptable", 407 : "Proxy Authentication Required", 408 : "Request Timeout", 409 : "Conflict", 410 : "Gone", 411 : "Length Required", 412 : "Precondition Failed", 413 : "Payload Too Large", 414 : "URI Too Long", 415 : "Unsupported Media Type", 416 : "Range Not Satisfiable", 417 : "Expectation Failed", 418 : "I'm a teapot", 422 : "Unprocessable Entity", 425 : "Too Early", 426 : "Upgrade Required", 428 : "Precondition Required", 429 : "Too Many Requests", 431 : "Request Header Fields Too Large", 451 : "Unavailable For Legal Reasons", 500 : "Internal Server Error", 501 : "Not Implemented", 502 : "Bad Gateway", 503 : "Service Unavailable", 504 : "Gateway Timeout", 505 : "HTTP Version Not Supported", 506 : "Variant Also Negotiates", 507 : "Insufficient Storage", 508 : "Loop Detected", 510 : "Not Extended", 511 : "Network Authentication Required"}`



