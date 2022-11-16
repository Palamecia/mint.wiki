# Module

`load exception.network`


This module provides classes to store exception contexts raised by the
[network](network) module.


# Classes

## InvalidNetworkOperation


This class provides the context of an exception raised on attempt to perform
an invalide operation on a network device.


### Inherits

* [Exception](exception.exception#Exception)

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [device](#InvalidNetworkOperationdevice) | Internal device object. |
| `+` `const`  | [getDevice](#InvalidNetworkOperationgetDevice) | Returns the device that raised the error.  |
| `-`  | [message](#InvalidNetworkOperationmessage) | Internal message |
| `+` `const`  | [new](#InvalidNetworkOperationnew) | Creates a new context. The `message` parameter provides a description of the ... |
| `+` `const`  | [show](#InvalidNetworkOperationshow) | Prints the exception informations on the error output.  |
| `+` `const`  | [toString](#InvalidNetworkOperationtoString) | Returns the error description.  |

## SocketError


This class provides the context of an exception raised by a socket.


### Inherits

* [Exception](exception.exception#Exception)

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [errno](#SocketErrorerrno) | Internal error identifier. |
| `-` `@`  | [g_lib](#SocketErrorg_lib) | Global library handle. |
| `+` `const`  | [getDescription](#SocketErrorgetDescription) | Returns the error description.  |
| `+` `const`  | [getErrno](#SocketErrorgetErrno) | Returns the error identifier.  |
| `+` `const`  | [getObject](#SocketErrorgetObject) | Returns the object that raised the error or `none` if not specified.  |
| `+` `const`  | [getSocket](#SocketErrorgetSocket) | Returns the object that raised the error or `none` if not specified.  |
| `+` `const`  | [new](#SocketErrornew) | Creates a new context. The `object` parameter is the object that raised the e... |
| `-`  | [object](#SocketErrorobject) | Internal involved object. |
| `+` `const`  | [show](#SocketErrorshow) | Prints the exception informations on the error output.  |
| `+` `const`  | [toString](#SocketErrortoString) | Returns the error description.  |


# Descriptions

## InvalidNetworkOperation.device

`null`

Internal device object.

## InvalidNetworkOperation.getDevice

`def (const self)`


Returns the device that raised the error.


## InvalidNetworkOperation.message

`''`

Internal message

## InvalidNetworkOperation.new

`def (self, message, device)`


Creates a new context. The `message` parameter provides a description of
the attempted operation. The `device` parameter is the object that raised
the error.


## InvalidNetworkOperation.show

`def (self)`


Prints the exception informations on the error output.


## InvalidNetworkOperation.toString

`def (const self)`


Returns the error description.


## SocketError.errno

`none`

Internal error identifier.

## SocketError.g_lib

`lib ('libmint-network')`

Global library handle.

## SocketError.getDescription

`def (const self)`


Returns the error description.


## SocketError.getErrno

`def (const self)`


Returns the error identifier.


## SocketError.getObject

`def (const self)`


Returns the object that raised the error or `none` if not specified.


## SocketError.getSocket

`def (const self)`


Returns the object that raised the error or `none` if not specified.


## SocketError.new

`def (self, object)`


Creates a new context. The `object` parameter is the object that raised
the error. It must provides a `getSocket` method. The error is retrived
from this socket.


`def (self, errno, object)`


Creates a new context. The `errno` parameter must be an instance of
[SystemError.Errno](exception.system#SystemErrorErrno) describing the error. The `object` parameter is the
object that raised the error. It must provides a `getSocket` method.


## SocketError.object

`none`

Internal involved object.

## SocketError.show

`def (self)`


Prints the exception informations on the error output.


## SocketError.toString

`def (const self)`


Returns the error description.


