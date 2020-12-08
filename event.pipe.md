# Module

`load event.pipe`


This module provides the [[Event.Pipe|event.pipe#EventPipe]] class which provides a one-way
waitable communication mechanisme and can be used for inter-process
communication.


# Packages

* [[Event|Package Event]]

# Classes

## Event.Pipe


This class provides a waitable pipe communication mechanisme that
trigger an event when data become available on the read part.

Pipes can also be used to performe inter-process communication.

> This type is not copyable


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [delete](#EventPipedelete) | Cleans up the pipe instance.  |
| `-`  | [event_handle_read](#EventPipeevent_handle_read) |  |
| `-`  | [event_handle_write](#EventPipeevent_handle_write) |  |
| `-` `@`  | [g_lib](#EventPipeg_lib) |  |
| `+`  | [getHandle](#EventPipegetHandle) | Returns the handle used by Event.Watcher.  |
| `+`  | [getReadHandle](#EventPipegetReadHandle) | Returns a handle useable by Event.Watcher to wait for data on the read end of... |
| `+`  | [getWriteHandle](#EventPipegetWriteHandle) | Returns a handle useable by Event.Watcher to wait for data on the write end o... |
| `+`  | [new](#EventPipenew) | Creates a new pipe. The created pipe is empty. If no pipe can be created, `n`... |
| `+`  | [read](#EventPiperead) | Returns the data contained in the read end of the pipe. The pipe's data is co... |
| `+`  | [reset](#EventPipereset) | Reset the internal event state  |
| `+`  | [wait](#EventPipewait) | Waits until data is available on the read end of the pipe. If `timeout` is gi... |
| `+`  | [write](#EventPipewrite) | Writes the `data` on the write end of the pipe.  |


# Descriptions

## Event.Pipe.delete

`def (self)`


Cleans up the pipe instance.


## Event.Pipe.event_handle_read

`none`



## Event.Pipe.event_handle_write

`none`



## Event.Pipe.g_lib

`lib ('libmint-event')`



## Event.Pipe.getHandle

`def (self)`


Returns the handle used by [[Event.Watcher|event.watcher#EventWatcher]].


## Event.Pipe.getReadHandle

`def (self)`


Returns a handle useable by [[Event.Watcher|event.watcher#EventWatcher]] to wait for data on the
read end of the pipe.


## Event.Pipe.getWriteHandle

`def (self)`


Returns a handle useable by [[Event.Watcher|event.watcher#EventWatcher]] to wait for data on the
write end of the pipe.


## Event.Pipe.new

`def (self)`


Creates a new pipe. The created pipe is empty.

If no pipe can be created, `none` is returned.


## Event.Pipe.read

`def (self)`


Returns the data contained in the read end of the pipe.

The pipe's data is contained in an instance of [[DataStream|serializer.datastream#DataStream]].


## Event.Pipe.reset

`def (self)`


Reset the internal event state


## Event.Pipe.wait

`def (self, timeout = none)`


Waits until data is available on the read end of the pipe. If
`timeout` is given, the wait stop after `timeout` milliseconds if
the pipe still have no data to read.

Returns `true` if data is available on the read end of the pipe;
otherwise returns `false` if the wait timed out.

After a call to this method, the event is reseted.


## Event.Pipe.write

`def (self, data)`


Writes the `data` on the write end of the pipe.


