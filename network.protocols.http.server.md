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
| `+`  | [getDescriptor](#NetworkHttpServergetDescriptor) |  |
| `+`  | [getEndpoint](#NetworkHttpServergetEndpoint) |  |
| `+`  | [getEvents](#NetworkHttpServergetEvents) |  |
| `+`  | [getHandle](#NetworkHttpServergetHandle) |  |
| `+`  | [getRootDirectory](#NetworkHttpServergetRootDirectory) |  |
| `+`  | [getStatus](#NetworkHttpServergetStatus) |  |
| `#`  | [handleBadRequest](#NetworkHttpServerhandleBadRequest) |  |
| `#`  | [handleClose](#NetworkHttpServerhandleClose) |  |
| `#`  | [handleConnectRequest](#NetworkHttpServerhandleConnectRequest) |  |
| `#`  | [handleConnection](#NetworkHttpServerhandleConnection) |  |
| `#`  | [handleDeleteRequest](#NetworkHttpServerhandleDeleteRequest) |  |
| `#`  | [handleDisconnection](#NetworkHttpServerhandleDisconnection) |  |
| `#`  | [handleError](#NetworkHttpServerhandleError) |  |
| `#`  | [handleGetRequest](#NetworkHttpServerhandleGetRequest) |  |
| `#`  | [handleHeadRequest](#NetworkHttpServerhandleHeadRequest) |  |
| `#`  | [handleMessage](#NetworkHttpServerhandleMessage) |  |
| `#`  | [handleOptionsRequest](#NetworkHttpServerhandleOptionsRequest) |  |
| `#`  | [handlePatchRequest](#NetworkHttpServerhandlePatchRequest) |  |
| `#`  | [handlePostRequest](#NetworkHttpServerhandlePostRequest) |  |
| `#`  | [handlePutRequest](#NetworkHttpServerhandlePutRequest) |  |
| `#`  | [handleTraceRequest](#NetworkHttpServerhandleTraceRequest) |  |
| `+`  | [isNonBlocking](#NetworkHttpServerisNonBlocking) |  |
| `+`  | [listen](#NetworkHttpServerlisten) |  |
| `+`  | [new](#NetworkHttpServernew) |  |
| `+`  | [notifyClosed](#NetworkHttpServernotifyClosed) |  |
| `+`  | [notifyConnexion](#NetworkHttpServernotifyConnexion) |  |
| `+`  | [notifyError](#NetworkHttpServernotifyError) |  |
| `+`  | [notifyReadable](#NetworkHttpServernotifyReadable) |  |
| `+`  | [notifyWritable](#NetworkHttpServernotifyWritable) |  |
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



## Network.Http.Server.getDescriptor

`def (self)`



## Network.Http.Server.getEndpoint

`def (self)`



## Network.Http.Server.getEvents

`def (self)`



## Network.Http.Server.getHandle

`def (self)`



## Network.Http.Server.getRootDirectory

`def (self)`



## Network.Http.Server.getStatus

`def (self)`



## Network.Http.Server.handleBadRequest

`def (self, channel, message)`



## Network.Http.Server.handleClose

`def (self, channel)`



## Network.Http.Server.handleConnectRequest

`def (self, channel, message)`



## Network.Http.Server.handleConnection

`def (self, channel)`



## Network.Http.Server.handleDeleteRequest

`def (self, channel, message)`



## Network.Http.Server.handleDisconnection

`def (self, channel)`



## Network.Http.Server.handleError

`def (self, channel)`



## Network.Http.Server.handleGetRequest

`def (self, channel, message)`



## Network.Http.Server.handleHeadRequest

`def (self, channel, message)`



## Network.Http.Server.handleMessage

`def (self, channel)`



## Network.Http.Server.handleOptionsRequest

`def (self, channel, message)`



## Network.Http.Server.handlePatchRequest

`def (self, channel, message)`



## Network.Http.Server.handlePostRequest

`def (self, channel, message)`



## Network.Http.Server.handlePutRequest

`def (self, channel, message)`



## Network.Http.Server.handleTraceRequest

`def (self, channel, message)`



## Network.Http.Server.isNonBlocking

`def (self)`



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



