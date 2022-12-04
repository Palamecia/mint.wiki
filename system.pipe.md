# Module `system.pipe`

## Description

`load system.pipe`

This module provides the [System.Pipe](system.pipe#SystemPipe) class which provides a one-way awaitable communication mechanism.

## Packages

* [[System|Package System]]

## Classes

### System.Pipe

This class provides an awaitable pipe communication mechanism that trigger an event when data become available on
the read part.

> This type is not copyable

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [delete](#SystemPipedelete) | Cleans up the pipe instance.  |
| `const`  | [getHandle](#SystemPipegetHandle) | Returns the handle used by `System.Pipe.System.Poller`.  |
| `const`  | [getReadHandle](#SystemPipegetReadHandle) | Returns a handle useable by `System.Pipe.System.Poller` to wait for data on the... |
| `const`  | [getWriteHandle](#SystemPipegetWriteHandle) | Returns a handle useable by `System.Pipe.System.Poller` to wait for data on the... |
| `const`  | [new](#SystemPipenew) | Creates a new pipe. The created pipe is empty. Raises `System.Pipe.Exception.S`... |
| `const`  | [read](#SystemPiperead) | Returns the data contained in the read end of the pipe. The pipe's data is co... |
| `const`  | [readSome](#SystemPipereadSome) | Returns at most `count` bytes of data contained in the read end of the pipe. Th... |
| `const`  | [reset](#SystemPipereset) | Reset the internal event state  |
| `const`  | [wait](#SystemPipewait) | Waits until data is available on the read end of the pipe. If `timeout` is give... |
| `const`  | [write](#SystemPipewrite) | Writes the `data` on the write end of the pipe.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [clone](#SystemPipeclone) | Disable object copy.  |
| `final`  | [eventHandleRead](#SystemPipeeventHandleRead) | Internal read handle.  |
| `final`  | [eventHandleWrite](#SystemPipeeventHandleWrite) | Internal write handle.  |
| `@` `const`  | [g_lib](#SystemPipeg_lib) | Global library handle.  |



## Descriptions

### System.Pipe.clone

`none`

Disable object copy.

### System.Pipe.delete

`def (self)`

Cleans up the pipe instance.

### System.Pipe.eventHandleRead

`none`

Internal read handle.

### System.Pipe.eventHandleWrite

`none`

Internal write handle.

### System.Pipe.g_lib

`lib ('libmint-system')`

Global library handle.

### System.Pipe.getHandle

`def (const self)`

Returns the handle used by [System.Poller](system.poller#SystemPoller).

### System.Pipe.getReadHandle

`def (const self)`

Returns a handle useable by [System.Poller](system.poller#SystemPoller) to wait for data on the read end of the pipe.

### System.Pipe.getWriteHandle

`def (const self)`

Returns a handle useable by [System.Poller](system.poller#SystemPoller) to wait for data on the write end of the pipe.

### System.Pipe.new

`def (self)`

Creates a new pipe. The created pipe is empty.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) if no pipe can be created.

### System.Pipe.read

`def (self)`

Returns the data contained in the read end of the pipe.

The pipe's data is contained in an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

### System.Pipe.readSome

`def (self, count)`

Returns at most `count` bytes of data contained in the read end of the pipe.

The pipe's data is contained in an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream).

### System.Pipe.reset

`def (self)`

Reset the internal event state

### System.Pipe.wait

`def (self, timeout = none)`

Waits until data is available on the read end of the pipe. If
`timeout` is given, the wait stop after `timeout` milliseconds if
the pipe still have no data to read.

Returns `true` if data is available on the read end of the pipe;
otherwise returns `false` if the wait timed out.

After a call to this method, the event is reset.

### System.Pipe.write

`def (self, data)`

Writes the `data` on the write end of the pipe.

