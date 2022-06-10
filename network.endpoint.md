# Module

`load network.endpoint`



# Packages

* [[Network|Package Network]]

# Enums

## Network.EndPoint.IOStatus



| Constant | Value | Description |
|----------|-------|-------------|
| [io_closed](#NetworkEndPointIOStatusio_closed) | `2` |  |
| [io_error](#NetworkEndPointIOStatusio_error) | `3` |  |
| [io_success](#NetworkEndPointIOStatusio_success) | `0` |  |
| [io_would_block](#NetworkEndPointIOStatusio_would_block) | `1` |  |

## Network.EndPoint.Status



| Constant | Value | Description |
|----------|-------|-------------|
| [closed](#NetworkEndPointStatusclosed) | `5` |  |
| [connected](#NetworkEndPointStatusconnected) | `3` |  |
| [connecting](#NetworkEndPointStatusconnecting) | `2` |  |
| [disconnected](#NetworkEndPointStatusdisconnected) | `1` |  |
| [error](#NetworkEndPointStatuserror) | `6` |  |
| [listening](#NetworkEndPointStatuslistening) | `4` |  |
| [unknown](#NetworkEndPointStatusunknown) | `0` |  |


# Classes

## Network.EndPoint



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `enum` | [IOStatus](#NetworkEndPointIOStatus) |  |
| `+` `enum` | [Status](#NetworkEndPointStatus) |  |
| `+`  | [close](#NetworkEndPointclose) |  |
| `+`  | [connect](#NetworkEndPointconnect) |  |
| `+`  | [finalizeConnexion](#NetworkEndPointfinalizeConnexion) |  |
| `+`  | [getSocket](#NetworkEndPointgetSocket) |  |
| `+`  | [getStatus](#NetworkEndPointgetStatus) |  |
| `+`  | [isNonBlocking](#NetworkEndPointisNonBlocking) |  |
| `+`  | [listen](#NetworkEndPointlisten) |  |
| `+`  | [new](#NetworkEndPointnew) |  |
| `+`  | [onStatusChanged](#NetworkEndPointonStatusChanged) |  |
| `+`  | [read](#NetworkEndPointread) |  |
| `+`  | [setNonBlocking](#NetworkEndPointsetNonBlocking) |  |
| `+`  | [setStatus](#NetworkEndPointsetStatus) |  |
| `-`  | [status](#NetworkEndPointstatus) |  |
| `+`  | [write](#NetworkEndPointwrite) |  |


# Descriptions

## Network.EndPoint.IOStatus.io_closed

`2`



## Network.EndPoint.IOStatus.io_error

`3`



## Network.EndPoint.IOStatus.io_success

`0`



## Network.EndPoint.IOStatus.io_would_block

`1`



## Network.EndPoint.Status.closed

`5`



## Network.EndPoint.Status.connected

`3`



## Network.EndPoint.Status.connecting

`2`



## Network.EndPoint.Status.disconnected

`1`



## Network.EndPoint.Status.error

`6`



## Network.EndPoint.Status.listening

`4`



## Network.EndPoint.Status.unknown

`0`



## Network.EndPoint.close

`def (self)`



## Network.EndPoint.connect

`def (self)`



## Network.EndPoint.finalizeConnexion

`def (self)`



## Network.EndPoint.getSocket

`def (const self)`



## Network.EndPoint.getStatus

`def (const self)`



## Network.EndPoint.isNonBlocking

`def (const self)`



## Network.EndPoint.listen

`def (self)`



## Network.EndPoint.new

`def (self)`



## Network.EndPoint.onStatusChanged

`def (self, % status)`



## Network.EndPoint.read

`def (self)`



## Network.EndPoint.setNonBlocking

`def (self, enabled)`



## Network.EndPoint.setStatus

`def (self, % status)`



## Network.EndPoint.status

`null`



## Network.EndPoint.write

`def (self, data)`



