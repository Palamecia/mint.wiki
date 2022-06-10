# Module

`load network.protocols.http.server`



# Packages

* [[Network|Package Network]]
* [[Network.Http|Package Network.Http]]

# Classes

## Network.Http.Server



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [channel](#NetworkHttpServerchannel) |  |
| `+`  | [close](#NetworkHttpServerclose) |  |
| `+`  | [getEndpoint](#NetworkHttpServergetEndpoint) |  |
| `+`  | [getEvents](#NetworkHttpServergetEvents) |  |
| `+`  | [getHandle](#NetworkHttpServergetHandle) |  |
| `+`  | [getRootDirectory](#NetworkHttpServergetRootDirectory) |  |
| `+`  | [getSocket](#NetworkHttpServergetSocket) |  |
| `+`  | [getStatus](#NetworkHttpServergetStatus) |  |
| `+`  | [isNonBlocking](#NetworkHttpServerisNonBlocking) |  |
| `+`  | [listen](#NetworkHttpServerlisten) |  |
| `+`  | [new](#NetworkHttpServernew) |  |
| `+`  | [notifyClosed](#NetworkHttpServernotifyClosed) |  |
| `+`  | [notifyConnexion](#NetworkHttpServernotifyConnexion) |  |
| `+`  | [notifyError](#NetworkHttpServernotifyError) |  |
| `+`  | [notifyReadable](#NetworkHttpServernotifyReadable) |  |
| `+`  | [notifyWritable](#NetworkHttpServernotifyWritable) |  |
| `#`  | [onBadRequest](#NetworkHttpServeronBadRequest) |  |
| `#`  | [onClose](#NetworkHttpServeronClose) |  |
| `#`  | [onConnectRequest](#NetworkHttpServeronConnectRequest) |  |
| `#`  | [onConnection](#NetworkHttpServeronConnection) |  |
| `#`  | [onDeleteRequest](#NetworkHttpServeronDeleteRequest) |  |
| `#`  | [onDisconnection](#NetworkHttpServeronDisconnection) |  |
| `#`  | [onError](#NetworkHttpServeronError) |  |
| `#`  | [onGetRequest](#NetworkHttpServeronGetRequest) |  |
| `#`  | [onHeadRequest](#NetworkHttpServeronHeadRequest) |  |
| `#`  | [onMessage](#NetworkHttpServeronMessage) |  |
| `#`  | [onOptionsRequest](#NetworkHttpServeronOptionsRequest) |  |
| `#`  | [onPatchRequest](#NetworkHttpServeronPatchRequest) |  |
| `#`  | [onPostRequest](#NetworkHttpServeronPostRequest) |  |
| `#`  | [onPutRequest](#NetworkHttpServeronPutRequest) |  |
| `#`  | [onTraceRequest](#NetworkHttpServeronTraceRequest) |  |
| `+`  | [read](#NetworkHttpServerread) |  |
| `-`  | [rootDirectory](#NetworkHttpServerrootDirectory) |  |
| `+`  | [setNonBlocking](#NetworkHttpServersetNonBlocking) |  |
| `+`  | [setRootDirectory](#NetworkHttpServersetRootDirectory) |  |
| `+`  | [unwatch](#NetworkHttpServerunwatch) |  |
| `+`  | [watch](#NetworkHttpServerwatch) |  |
| `+`  | [write](#NetworkHttpServerwrite) |  |


# Descriptions

## Network.Http.Server.channel

`null`



## Network.Http.Server.close

`def (self)`



## Network.Http.Server.getEndpoint

`def (const self)`



## Network.Http.Server.getEvents

`def (const self)`



## Network.Http.Server.getHandle

`def (const self)`



## Network.Http.Server.getRootDirectory

`def (const self)`



## Network.Http.Server.getSocket

`def (const self)`



## Network.Http.Server.getStatus

`def (const self)`



## Network.Http.Server.isNonBlocking

`def (const self)`



## Network.Http.Server.listen

`def (self)`



## Network.Http.Server.new

`def (self, endpoint)`



## Network.Http.Server.notifyClosed

`def (self)`



## Network.Http.Server.notifyConnexion

`def (self)`



## Network.Http.Server.notifyError

`def (self)`



## Network.Http.Server.notifyReadable

`def (self)`



## Network.Http.Server.notifyWritable

`def (self)`



## Network.Http.Server.onBadRequest

`def (self, channel, message)`



## Network.Http.Server.onClose

`def (self, channel)`



## Network.Http.Server.onConnectRequest

`def (self, channel, message)`



## Network.Http.Server.onConnection

`def (self, channel)`



## Network.Http.Server.onDeleteRequest

`def (self, channel, message)`



## Network.Http.Server.onDisconnection

`def (self, channel)`



## Network.Http.Server.onError

`def (self, channel)`



## Network.Http.Server.onGetRequest

`def (self, channel, message)`



## Network.Http.Server.onHeadRequest

`def (self, channel, message)`



## Network.Http.Server.onMessage

`def (self, channel)`



## Network.Http.Server.onOptionsRequest

`def (self, channel, message)`



## Network.Http.Server.onPatchRequest

`def (self, channel, message)`



## Network.Http.Server.onPostRequest

`def (self, channel, message)`



## Network.Http.Server.onPutRequest

`def (self, channel, message)`



## Network.Http.Server.onTraceRequest

`def (self, channel, message)`



## Network.Http.Server.read

`def (self)`



## Network.Http.Server.rootDirectory

`null`



## Network.Http.Server.setNonBlocking

`def (self, enabled)`



## Network.Http.Server.setRootDirectory

`def (self, directory)`



## Network.Http.Server.unwatch

`def (self)`



## Network.Http.Server.watch

`def (self)`



## Network.Http.Server.write

`def (self, data)`



