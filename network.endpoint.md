# Module

`load network.endpoint`


This module provides the [Network.EndPoint](network.endpoint#NetworkEndPoint) class which provides an abstract
interface to implement end point classes that manage communication with a
peer using one specific protocol (layers 1 to 4 of the OSI model).


# Packages

* [[Network|Package Network]]

# Enums

## Network.EndPoint.IOState


This enum describes the state of an I/O operation.


| Constant | Value | Description |
|----------|-------|-------------|
| [IOClosed](#NetworkEndPointIOStateIOClosed) | `2` | The I/O operation was performed on a closed device. |
| [IOError](#NetworkEndPointIOStateIOError) | `3` | The I/O operation has failed. |
| [IOSuccess](#NetworkEndPointIOStateIOSuccess) | `0` | The I/O operation has succed. |
| [IOWouldBlock](#NetworkEndPointIOStateIOWouldBlock) | `1` | The I/O operation would block. |

## Network.EndPoint.State


This enum describes the different states in which an end point can
be.


| Constant | Value | Description |
|----------|-------|-------------|
| [Closed](#NetworkEndPointStateClosed) | `5` | The end point was closed. |
| [Connected](#NetworkEndPointStateConnected) | `3` | A connection is established. |
| [Connecting](#NetworkEndPointStateConnecting) | `2` | The end point has started establishing a connection. |
| [Disconnected](#NetworkEndPointStateDisconnected) | `1` | The end point is not connected. |
| [Error](#NetworkEndPointStateError) | `6` | The end point entered an invalid state. |
| [Listening](#NetworkEndPointStateListening) | `4` | The end point is ready to receive connection requests. |
| [Unknown](#NetworkEndPointStateUnknown) | `0` | The end point is not initialized. |


# Classes

## Network.EndPoint


This class provides an abstract interface to implement end point classes
that manage communication with a peer using one specific protocol
(layers 1 to 4 of the OSI model). It also implement the internal mechanisms
of the interface.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `enum` | [IOState](#NetworkEndPointIOState) | This enum describes the state of an I/O operation.  |
| `+` `enum` | [State](#NetworkEndPointState) | This enum describes the different states in which an end point can be.  |
| `+` `const`  | [accept](#NetworkEndPointaccept) | Returns a new end point initialized for the next waiting connection if any; o... |
| `+` `const`  | [close](#NetworkEndPointclose) | Closes the communication with the peer if the end point was in the Network.En... |
| `+` `const`  | [connect](#NetworkEndPointconnect) | Attempts to make a connection to the remote device. Returns `true` if connect... |
| `+` `const`  | [finalizeConnexion](#NetworkEndPointfinalizeConnexion) | Finalize the connection to the peer. Return `true` if the connection succed; ... |
| `+` `const`  | [getSocket](#NetworkEndPointgetSocket) | Returns the end point's socket as a number or `none` if the end point has no ... |
| `+` `const`  | [getState](#NetworkEndPointgetState) | Returns the current state of the end point as a value of Network.EndPoint.Sta... |
| `+` `const`  | [isNonBlocking](#NetworkEndPointisNonBlocking) | Returns `true` if the end point performs I/O operations without blocking (i.e... |
| `+` `const`  | [listen](#NetworkEndPointlisten) | Tells the end point to listen for incoming connections. Returns `true` on suc... |
| `+` `const`  | [new](#NetworkEndPointnew) | Creates a new end point. > This method initialize the internal end point's st... |
| `+`  | [onState](#NetworkEndPointonState) | This method can be rebinded to handle state change events. The `state` parame... |
| `+` `const`  | [read](#NetworkEndPointread) | Returns all available data received from the peer as an instance of DataStrea... |
| `+` `const`  | [setNonBlocking](#NetworkEndPointsetNonBlocking) | Sets the non blocking mode of the end point to `enabled` . Returns `true` if ... |
| `+` `const`  | [setState](#NetworkEndPointsetState) | Sets the current state of the end point to `state` . The `state` parameter mu... |
| `-`  | [state](#NetworkEndPointstate) | Internal end point's state. |
| `+` `const`  | [write](#NetworkEndPointwrite) | Sends the data described by the `data` parameter to the peer. The `data` para... |


# Descriptions

## Network.EndPoint.IOState.IOClosed

`2`

The I/O operation was performed on a closed device.

## Network.EndPoint.IOState.IOError

`3`

The I/O operation has failed.

## Network.EndPoint.IOState.IOSuccess

`0`

The I/O operation has succed.

## Network.EndPoint.IOState.IOWouldBlock

`1`

The I/O operation would block.

## Network.EndPoint.State.Closed

`5`

The end point was closed.

## Network.EndPoint.State.Connected

`3`

A connection is established.

## Network.EndPoint.State.Connecting

`2`

The end point has started establishing a connection.

## Network.EndPoint.State.Disconnected

`1`

The end point is not connected.

## Network.EndPoint.State.Error

`6`

The end point entered an invalid state.

## Network.EndPoint.State.Listening

`4`

The end point is ready to receive connection requests.

## Network.EndPoint.State.Unknown

`0`

The end point is not initialized.

## Network.EndPoint.accept

`def (self)`


Returns a new end point initialized for the next waiting connection
if any; otherwise returns `none` . The waiting connection will then
be accepted and dequeued. The end point must be in the
[Network.EndPoint.State.Listening](network.endpoint#NetworkEndPointStateListening) state.

> This method is an abstract method and should be implemented.


## Network.EndPoint.close

`def (self)`


Closes the communication with the peer if the end point was in the
[Network.EndPoint.State.Connected](network.endpoint#NetworkEndPointStateConnected) state or stops listening if the
end point was in the [Network.EndPoint.State.Listening](network.endpoint#NetworkEndPointStateListening) state. On
success, the end point should enter the [Network.EndPoint.State.Closed](network.endpoint#NetworkEndPointStateClosed)
state.

> This method is an abstract method and should be implemented.


## Network.EndPoint.connect

`def (self)`


Attempts to make a connection to the remote device. Returns `true` if
connection succed or if the connection request was successfully sent
and is waiting for acknowledgment; otherwise returns `false` . On
success, the end point should enter the [Network.EndPoint.State.Connected](network.endpoint#NetworkEndPointStateConnected)
or [Network.EndPoint.State.Connecting](network.endpoint#NetworkEndPointStateConnecting) state. On error, it should
enter the [Network.EndPoint.State.Disconnected](network.endpoint#NetworkEndPointStateDisconnected) state.

> This method is an abstract method and should be implemented.


## Network.EndPoint.finalizeConnexion

`def (self)`


Finalize the connection to the peer. Return `true` if the connection
succed; otherwise returns `false` . On success, the end point should
enter the [Network.EndPoint.State.Connected](network.endpoint#NetworkEndPointStateConnected) state. On error, it should
enter the [Network.EndPoint.State.Disconnected](network.endpoint#NetworkEndPointStateDisconnected) state.
* > This method is an abstract method and should be implemented.


## Network.EndPoint.getSocket

`def (const self)`


Returns the end point's socket as a number or `none` if the end point
has no socket.

> This method is an abstract method and should be implemented.


## Network.EndPoint.getState

`def (const self)`


Returns the current state of the end point as a value of
[Network.EndPoint.State](network.endpoint#NetworkEndPointState).


## Network.EndPoint.isNonBlocking

`def (const self)`


Returns `true` if the end point performs I/O operations without blocking
(i.e. [read](#NetworkEndPointread) or [write](#NetworkEndPointwrite) returns immediately without waiting
for I/O completion); otherwise returns `false` .

> This method is an abstract method and should be implemented.


## Network.EndPoint.listen

`def (self)`


Tells the end point to listen for incoming connections. Returns `true`
on success; otherwise returns `false` . On success, the end point should
enter the [Network.EndPoint.State.Listening](network.endpoint#NetworkEndPointStateListening) state. On error, it should
enter the [Network.EndPoint.State.Disconnected](network.endpoint#NetworkEndPointStateDisconnected) state.

> This method is an abstract method and should be implemented.


## Network.EndPoint.new

`def (self)`


Creates a new end point.

> This method initialize the internal end point's state and must be
> called in the implementation class constructor.


## Network.EndPoint.onState

`def (self, % state)`


This method can be rebinded to handle state change events. The `state`
parameter is the state that will be applied to the end point. The
previous state can still be accessed with [getState](#NetworkEndPointgetState) until the
end of the method.

> **Note**: calling [setState](#NetworkEndPointsetState) in this method can result in an
> infinite loop.


## Network.EndPoint.read

`def (self)`


Returns all available data received from the peer as an instance of
[DataStream](serializer.datastream#DataStream) or `none` if no data is available. The end point must
be in the [Network.EndPoint.State.Connected](network.endpoint#NetworkEndPointStateConnected) state.

> This method is an abstract method and should be implemented.


## Network.EndPoint.setNonBlocking

`def (self, enabled)`


Sets the non blocking mode of the end point to `enabled` . Returns
`true` if the mode was successfully changed; otherwise returns
`false` .

> This method is an abstract method and should be implemented.


## Network.EndPoint.setState

`def (self, % state)`


Sets the current state of the end point to `state` . The `state` parameter
must be a value of the [Network.EndPoint.State](network.endpoint#NetworkEndPointState) enum.


## Network.EndPoint.state

`null`

Internal end point's state.

## Network.EndPoint.write

`def (self, data)`


Sends the data described by the `data` parameter to the peer. The
`data` parameter must be an instance of [DataStream](serializer.datastream#DataStream). Returns `true`
if the data was successfully sent to the peer; otherwise returns
`false` . The end point must be in the [Network.EndPoint.State.Connected](network.endpoint#NetworkEndPointStateConnected)
state.

> This method is an abstract method and should be implemented.


