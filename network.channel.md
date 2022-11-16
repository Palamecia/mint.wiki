# Module

`load network.channel`


This module provides the [Network.Channel](network.channel#NetworkChannel) class which manages asynchronous
exchanges between network devices.


# Packages

* [[Network|Package Network]]

# Classes

## Network.Channel


This class manages asynchronous exchanges between network devices. Intances
of this class should be synchronized using the [Network.Scheduler](network.scheduler#NetworkScheduler) object.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-` `class` | [DataQueue](#NetworkChannelDataQueue) | This class manage a data queue where data can be pushed as messages or as byt... |
| `+` `const`  | [close](#NetworkChannelclose) | Closes the communication with the peer if the channel was connected using the... |
| `+` `const`  | [connect](#NetworkChannelconnect) | Attempts to make a connection to the remote device. Returns `true` if connect... |
| `-`  | [endpoint](#NetworkChannelendpoint) | Internal underling end point. |
| `+` `const`  | [getEndpoint](#NetworkChannelgetEndpoint) | Returns the underling end point object.  |
| `+` `const`  | [getEvents](#NetworkChannelgetEvents) | Returns the events expected by the channel as mask of values from the Network... |
| `+` `const`  | [getSocket](#NetworkChannelgetSocket) | Returns the channel's socket as a number. This method calls the Network.EndPo... |
| `+` `const`  | [getState](#NetworkChannelgetState) | Returns the current state of the channel as a value of Network.EndPoint.State... |
| `+` `const`  | [isNonBlocking](#NetworkChannelisNonBlocking) | Returns `true` if the channel performs I/O operations asynchronously (i.e. re... |
| `+` `const`  | [listen](#NetworkChannellisten) | Tells the channel to listen for incoming connections on address configured by... |
| `+` `const`  | [new](#NetworkChannelnew) | Creates a new channel to manage asynchronous exchanges with the device descri... |
| `+` `const`  | [notifyClosed](#NetworkChannelnotifyClosed) | Notifies the channel that the connection was closed by the peer. The connecti... |
| `+` `const`  | [notifyConnexion](#NetworkChannelnotifyConnexion) | Notifies the listening channel that the underling end point has received a ne... |
| `+` `const`  | [notifyError](#NetworkChannelnotifyError) | Notifies the channel that the underling end point has received an error. The ... |
| `+` `const`  | [notifyReadable](#NetworkChannelnotifyReadable) | Notifies the channel that the underling end point is readable. The channel wi... |
| `+` `const`  | [notifyStateChanged](#NetworkChannelnotifyStateChanged) | Notifies the channel that the underling end point's state is about to change.... |
| `+` `const`  | [notifyWritable](#NetworkChannelnotifyWritable) | Notifies the channel that the underling end point is writable. The channel wi... |
| `+`  | [onClose](#NetworkChannelonClose) | This method can be rebinded to handle close events. The `channel` parameter i... |
| `+`  | [onMessage](#NetworkChannelonMessage) | This method can be rebinded to handle message events. The `channel` parameter... |
| `+`  | [onOpen](#NetworkChannelonOpen) | This method can be rebinded to handle connection success events. The `channe`... |
| `+`  | [onState](#NetworkChannelonState) | This method can be rebinded to handle state change events. The `channel` para... |
| `+` `const`  | [read](#NetworkChannelread) | Returns the next message object in the reply queue or `none` if no more messa... |
| `-`  | [reply](#NetworkChannelreply) | Internal DataQueue instance for replies waiting to be read. |
| `-`  | [request](#NetworkChannelrequest) | Internal DataQueue instance for requests waiting to be sent. |
| `+` `const`  | [setNonBlocking](#NetworkChannelsetNonBlocking) | Sets the non blocking mode of the channel to `enabled` . This method calls th... |
| `+` `const`  | [unwatch](#NetworkChannelunwatch) | Removes the channel from the Network.Scheduler object. This method calls the ... |
| `+` `const`  | [watch](#NetworkChannelwatch) | Adds the channel to the Network.Scheduler object. This method calls the Netwo... |
| `+` `const`  | [write](#NetworkChannelwrite) | Pushes the message object described by `data` to the request queue. The messa... |

## Network.Channel.DataQueue


This class manage a data queue where data can be pushed as messages
or as byte stream and converted unsing an object implementing the
[network.serializers](network.serializers) interface.

Any method of this class is thread safe.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [isEmpty](#NetworkChannelDataQueueisEmpty) | Returns `true` if no more message can be retrieved from the queue; otherwise ... |
| `-`  | [mutex](#NetworkChannelDataQueuemutex) | Internal mutex. |
| `+` `const`  | [new](#NetworkChannelDataQueuenew) | Creates a new data queue. The `Serializer` parameter must be a class implemen... |
| `+` `const`  | [pop](#NetworkChannelDataQueuepop) | Removes the oldest message from the queue and returns it. If no more message ... |
| `+` `const`  | [push](#NetworkChannelDataQueuepush) | Pushes the message object described by `data` into the queue. The `data` para... |
| `+` `const`  | [read](#NetworkChannelDataQueueread) | Returns the content of the queue as an instance of DataStream. The content of... |
| `+` `const`  | [remove](#NetworkChannelDataQueueremove) | Removes up to `count` bytes of data from the queue. The data is removed from ... |
| `-`  | [serializer](#NetworkChannelDataQueueserializer) | Internal serializer object. |
| `+` `const`  | [write](#NetworkChannelDataQueuewrite) | Pushes the byte stream described by `data` into the queue. The `data` paramet... |


# Descriptions

## Network.Channel.DataQueue.isEmpty

`def (const self)`


Returns `true` if no more message can be retrieved from the queue;
otherwise returns `false` .


## Network.Channel.DataQueue.mutex

`null`

Internal mutex.

## Network.Channel.DataQueue.new

`def (self, Serializer)`


Creates a new data queue. The `Serializer` parameter must be a
class implementing the [network.serializers](network.serializers) interface
used to detect messages end and convert data from or to objects.


## Network.Channel.DataQueue.pop

`def (self)`


Removes the oldest message from the queue and returns it. If no
more message can be generated using the remaining byte stream,
`none` is returned.


## Network.Channel.DataQueue.push

`def (self, data)`


Pushes the message object described by `data` into the queue. The
`data` parameter must a message object that can be converted into
a byte stream by the serializer object to be stored in the queue.


## Network.Channel.DataQueue.read

`def (self)`


Returns the content of the queue as an instance of [DataStream](serializer.datastream#DataStream).
The content of the queue is not modified.


## Network.Channel.DataQueue.remove

`def (self, count)`


Removes up to `count` bytes of data from the queue. The data is
removed from the oldest inserted byte to the newest.


## Network.Channel.DataQueue.serializer

`null`

Internal serializer object.

## Network.Channel.DataQueue.write

`def (self, data)`


Pushes the byte stream described by `data` into the queue. The
`data` parameter must be an instance of [DataStream](serializer.datastream#DataStream). Returns `true`
if at least one message can be constructed from the data pushed
into the queue; otherwise returns `false` .


## Network.Channel.close

`def (self)`


Closes the communication with the peer if the channel was connected
using the [connect](#NetworkChannelconnect) method or stops listening if the channel was
openned with [listen](#NetworkChannellisten). This method calls the [Network.EndPoint.close](network.endpoint#NetworkEndPointclose)
method of the underling object.


## Network.Channel.connect

`def (self)`


Attempts to make a connection to the remote device. Returns `true` if
connection succed; otherwise returns `false` . This method calls the
[Network.EndPoint.connect](network.endpoint#NetworkEndPointconnect) method of the underling object.

The channel is connected asynchronously when the connection is accepted
by the peer. The connection will be finalized if the channel is watched
(see [watch](#NetworkChannelwatch)) and [Network.Scheduler.synchronize](network.scheduler#NetworkSchedulersynchronize) is called or if
[Network.Scheduler.poll](network.scheduler#NetworkSchedulerpoll) is called with an instance of
[Network.Scheduler.PollDescriptor](network.scheduler#NetworkSchedulerPollDescriptor) created for this object.


## Network.Channel.endpoint

`null`

Internal underling end point.

## Network.Channel.getEndpoint

`def (const self)`


Returns the underling end point object.


## Network.Channel.getEvents

`def (const self)`


Returns the events expected by the channel as mask of values from the
[Network.Scheduler.PollEvent](network.scheduler#NetworkSchedulerPollEvent) enum.


## Network.Channel.getSocket

`def (const self)`


Returns the channel's socket as a number. This method calls the
[Network.EndPoint.getSocket](network.endpoint#NetworkEndPointgetSocket) method of the underling object.


## Network.Channel.getState

`def (const self)`


Returns the current state of the channel as a value of
[Network.EndPoint.State](network.endpoint#NetworkEndPointState). This method calls the [Network.EndPoint.getState](network.endpoint#NetworkEndPointgetState)
method of the underling object.


## Network.Channel.isNonBlocking

`def (const self)`


Returns `true` if the channel performs I/O operations asynchronously
(i.e. read or write data without blocking other channels); otherwise
returns `false` . This method calls the [Network.EndPoint.isNonBlocking](network.endpoint#NetworkEndPointisNonBlocking)
method of the underling object.


## Network.Channel.listen

`def (self)`


Tells the channel to listen for incoming connections on address
configured by the end point. Returns `true` on success; otherwise
returns `false` . This method calls the [Network.EndPoint.listen](network.endpoint#NetworkEndPointlisten)
method of the underling object. The [Network.ServerSerializer](network.serializers.server#NetworkServerSerializer) should
be used has serializer class to correctly handle incomming connections.


## Network.Channel.new

`def (self, endpoint, Serializer = TextSerializer)`


Creates a new channel to manage asynchronous exchanges with the
device described by `endpoint` . The `endpoint` parameter must
implement the [Network.EndPoint](network.endpoint#NetworkEndPoint) interface. The `Serializer` parameter
must be a class implementing the [network.serializers](network.serializers) interface
used to detect messages end and convert exchanged data into objects.

If the `endpoint` parameter is `none` , the channel is not created.


## Network.Channel.notifyClosed

`def (self)`


Notifies the channel that the connection was closed by the peer. The
connection is then closed using [Network.EndPoint.close](network.endpoint#NetworkEndPointclose) and
[onClose](#NetworkChannelonClose) is called.


## Network.Channel.notifyConnexion

`def (self)`


Notifies the listening channel that the underling end point has received
a new connection request. The end point corrsponding to the new connection
is pushed to the reply queue and [onMessage](#NetworkChannelonMessage) is called.


## Network.Channel.notifyError

`def (self)`


Notifies the channel that the underling end point has received an error.
The end point status is updated to [Network.EndPoint.State.Error](network.endpoint#NetworkEndPointStateError) and
an instance of [SocketError](exception.network#SocketError) is raised.


## Network.Channel.notifyReadable

`def (self)`


Notifies the channel that the underling end point is readable. The
channel will then read all available data on the end point and send
it to the serializer object. If one or more message can created with
the data, [onMessage](#NetworkChannelonMessage) is called.

An instance of [SocketError](exception.network#SocketError) is raised on error.


## Network.Channel.notifyStateChanged

`def (self, % state)`


Notifies the channel that the underling end point's state is about
to change. The `state` parameter is the new state that will be
applied to the end point. This value is passed to a call to
[onState](#NetworkChannelonState). The previous state can still be accessed with
[getState](#NetworkChannelgetState) until the end of the method.

> **Note**: calling [Network.EndPoint.setState](Network.EndPoint.setState) in this method
> can result in an infinite loop.


## Network.Channel.notifyWritable

`def (self)`


Notifies the channel that the underling end point is writable. The
channel will then send all available data from the serializer object
to the end point. If the underling end point was connecting, the
connection is finalized and [onOpen](#NetworkChannelonOpen) is called.

An instance of [SocketError](exception.network#SocketError) is raised on error.


## Network.Channel.onClose

`def (self, channel)`


This method can be rebinded to handle close events. The `channel`
parameter is the channel that received the event. This can be used
to cleanup a context or try to reconnect when the connection was
closed by the peer.


## Network.Channel.onMessage

`def (self, channel)`


This method can be rebinded to handle message events. The `channel`
parameter is the channel that received the event. The messages can
be accessed using the [read](#NetworkChannelread) method.

> **Note**: this method can be called for one or more messages and
> will not be called until the underling end point receive more data.
> The [read](#NetworkChannelread) method should then be called by this method until
> `none` is returned.


## Network.Channel.onOpen

`def (self, channel)`


This method can be rebinded to handle connection success events. The
`channel` parameter is the channel that received the event. This
method can be used to begin exchanges with the peer.


## Network.Channel.onState

`def (self, channel, % state)`


This method can be rebinded to handle state change events. The `channel`
parameter is the channel that received the event and the `state` parameter
is the state that will be applied to the underling end point. The previous
state can still be accessed with [getState](#NetworkChannelgetState) until the end of the method.

> **Note**: calling [Network.EndPoint.setState](network.endpoint#NetworkEndPointsetState) in this method can
> result in an infinite loop.


## Network.Channel.read

`def (self)`


Returns the next message object in the reply queue or `none` if no
more message is available.

Messages are added asynchronously when the underling end point become
readable if the channel is watched (see [watch](#NetworkChannelwatch)) and
[Network.Scheduler.synchronize](network.scheduler#NetworkSchedulersynchronize) is called or if
[Network.Scheduler.poll](network.scheduler#NetworkSchedulerpoll) is called with an instance of
[Network.Scheduler.PollDescriptor](network.scheduler#NetworkSchedulerPollDescriptor) created for this object.

The message objects are created from a [DataStream](serializer.datastream#DataStream) using the
serializer class. The serializer must receive enough data from the
peer to construct a message using the [Network.EndPoint.read](network.endpoint#NetworkEndPointread) methode
of the underling end point.


## Network.Channel.reply

`null`

Internal [DataQueue](#NetworkChannelDataQueue) instance for replies waiting to be read.

## Network.Channel.request

`null`

Internal [DataQueue](#NetworkChannelDataQueue) instance for requests waiting to be sent.

## Network.Channel.setNonBlocking

`def (self, enabled)`


Sets the non blocking mode of the channel to `enabled` . This method
calls the [Network.EndPoint.setNonBlocking](network.endpoint#NetworkEndPointsetNonBlocking) method of the underling
object. Returns `true` if the mode was successfully changed; otherwise
returns `false` .

> **Note**: disable the non blocking mode on a channel can slow down
> any network I/O operations of the application. Other channels will
> not be able to perform I/O operations until the current operation's
> acknowledgment by the peer.


## Network.Channel.unwatch

`def (self)`


Removes the channel from the [Network.Scheduler](network.scheduler#NetworkScheduler) object. This method
calls the [Network.Scheduler.remove](network.scheduler#NetworkSchedulerremove) method.


## Network.Channel.watch

`def (self)`


Adds the channel to the [Network.Scheduler](network.scheduler#NetworkScheduler) object. This method calls
the [Network.Scheduler.watch](network.scheduler#NetworkSchedulerwatch) method.


## Network.Channel.write

`def (self, data)`


Pushes the message object described by `data` to the request queue.

The message is not sent directly but will be sent asynchronously when
the underling end point will become writable if the channel is watched
(see [watch](#NetworkChannelwatch)) and [Network.Scheduler.synchronize](network.scheduler#NetworkSchedulersynchronize) is called or if
[Network.Scheduler.poll](network.scheduler#NetworkSchedulerpoll) is called with an instance of
[Network.Scheduler.PollDescriptor](network.scheduler#NetworkSchedulerPollDescriptor) created for this object.

The message object will then be converted to [DataStream](serializer.datastream#DataStream) using the
serializer class and sent to the peer using the [Network.EndPoint.write](network.endpoint#NetworkEndPointwrite)
methode of the underling end point.


