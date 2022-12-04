# Module `system.file`

## Description

`load system.file`

This module provides the [System.File](system.file#SystemFile) class which allow interactions with the
filesystem for one specific file.

## Packages

* [[System|Package System]]

## Enums

### System.File.Permission

This enum is used by the [System.File.permission](system.file#SystemFilepermission) function to report the
permissions and ownership of a file. The values may be OR-ed together to
test multiple permissions and ownership values.

| Constant | Value | Description |
|----------|-------|-------------|
| [ExecGroup](#SystemFilePermissionExecGroup) | `0x0010` | The file is executable by the group.  |
| [ExecOther](#SystemFilePermissionExecOther) | `0x0001` | The file is executable by anyone.  |
| [ExecOwner](#SystemFilePermissionExecOwner) | `0x1000` | The file is executable by the owner of the file.  |
| [ExecUser](#SystemFilePermissionExecUser) | `0x0100` | The file is executable by the user.  |
| [ReadGroup](#SystemFilePermissionReadGroup) | `0x0040` | The file is readable by the group.  |
| [ReadOther](#SystemFilePermissionReadOther) | `0x0004` | The file is readable by anyone.  |
| [ReadOwner](#SystemFilePermissionReadOwner) | `0x4000` | The file is readable by the owner of the file.  |
| [ReadUser](#SystemFilePermissionReadUser) | `0x0400` | The file is readable by the user.  |
| [WriteGroup](#SystemFilePermissionWriteGroup) | `0x0020` | The file is writable by the group.  |
| [WriteOther](#SystemFilePermissionWriteOther) | `0x0002` | The file is writable by anyone.  |
| [WriteOwner](#SystemFilePermissionWriteOwner) | `0x2000` | The file is writable by the owner of the file.  |
| [WriteUser](#SystemFilePermissionWriteUser) | `0x0200` | The file is writable by the user.  |

## Classes

### System.AsyncFileStream

This class provides a stream interface to read and write data to a file asynchronously.

> This type is not copyable

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `class` | [FlushOperation](#SystemAsyncFileStreamFlushOperation) | Scheduler operation used to flush buffered file's modifications asynchronously. ... |
| `class` | [ReadOperation](#SystemAsyncFileStreamReadOperation) | Scheduler operation used to read all the remaining data from a file asynchron... |
| `class` | [ReadSomeOperation](#SystemAsyncFileStreamReadSomeOperation) | Scheduler operation used to read some data from a file asynchronously. Instan... |
| `class` | [WriteOperation](#SystemAsyncFileStreamWriteOperation) | Scheduler operation used to write data into a file asynchronously. Instances ... |
| `const`  | [atEnd](#SystemAsyncFileStreamatEnd) | Returns `true` if the end of the file has been reached; otherwise returns `false`. ... |
| `const`  | [close](#SystemAsyncFileStreamclose) | Flushes buffered modifications and closes the file. Raises `System.AsyncFileSt`... |
| `const`  | [delete](#SystemAsyncFileStreamdelete) | Destroy the instance and close the file handle if it is open.  |
|  | [flush](#SystemAsyncFileStreamflush) | Flushes any buffered data to the file. Raises `System.AsyncFileStream.Exceptio`... |
| `const`  | [getHandle](#SystemAsyncFileStreamgetHandle) | Returns the file's handle as an instance of `mint::handle_t` or `none` if the fil... |
| `const`  | [getScheduler](#SystemAsyncFileStreamgetScheduler) | Returns the scheduler associated with the file.  |
| `const`  | [isOpen](#SystemAsyncFileStreamisOpen) | Returns `true` if the file is open; otherwise returns `false`.  |
| `const`  | [new](#SystemAsyncFileStreamnew) | Creates a new file stream bound to `scheduler`. The `scheduler` parameter an inst... |
| `const`  | [open](#SystemAsyncFileStreamopen) | Opens the file pointed by `path` using `mode`, returning `true` if successful; othe... |
|  | [read](#SystemAsyncFileStreamread) | Returns all remaining data from the file as an instance of `System.AsyncFileSt`... |
|  | [readSome](#SystemAsyncFileStreamreadSome) | Returns at most `count` bytes of data from the file as an instance of `System.As`... |
| `const`  | [rewind](#SystemAsyncFileStreamrewind) | Sets the position that data is written to or read from to the beginning of th... |
| `const`  | [seek](#SystemAsyncFileStreamseek) | Sets the position that data is written to or read from to `pos`. If `pos` is in t... |
| `const`  | [tell](#SystemAsyncFileStreamtell) | Returns the position that data is written to or read from. Raises `System.Asyn`... |
|  | [write](#SystemAsyncFileStreamwrite) | Writes the content of `data` to the file. The `data` parameter must be an instanc... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [clone](#SystemAsyncFileStreamclone) | Disable object copy.  |
| `final`  | [d_ptr](#SystemAsyncFileStreamd_ptr) | Object data.  |
| `@` `const`  | [g_lib](#SystemAsyncFileStreamg_lib) | Global library handle.  |
| `final`  | [scheduler](#SystemAsyncFileStreamscheduler) | Internal scheduler.  |


### System.AsyncFileStream.FlushOperation

Scheduler operation used to flush buffered file's modifications asynchronously.

Instances of this operation are created by [System.AsyncFileStream.flush](system.file#SystemAsyncFileStreamflush).

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#SystemAsyncFileStreamFlushOperationcheck) | Checks for the operation completion.  |
| `const`  | [new](#SystemAsyncFileStreamFlushOperationnew) | Creates a new flush operation for the given `stream`.  |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#SystemAsyncFileStreamFlushOperationsetup) | Setup the operation by calling the underlying asynchronous flush function. Re... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [g_lib](#SystemAsyncFileStreamFlushOperationg_lib) | Global library handle.  |
| `final`  | [stream](#SystemAsyncFileStreamFlushOperationstream) | Internal stream.  |


### System.AsyncFileStream.ReadOperation

Scheduler operation used to read all the remaining data from a file asynchronously.

Instances of this operation are created by [System.AsyncFileStream.readWord](System.AsyncFileStream.readWord).

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#SystemAsyncFileStreamReadOperationcheck) | Checks for the operation completion.  |
| `override` `const`  | [get](#SystemAsyncFileStreamReadOperationget) | Returns the word that was actually read.  |
| `const`  | [new](#SystemAsyncFileStreamReadOperationnew) | Creates a new read operation to read all the remaining data from the given `st`... |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#SystemAsyncFileStreamReadOperationsetup) | Setup the operation by calling the underlying asynchronous read function. Ret... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [buffer](#SystemAsyncFileStreamReadOperationbuffer) | Internal read buffer.  |
| `@` `const`  | [g_lib](#SystemAsyncFileStreamReadOperationg_lib) | Global library handle.  |
| `final`  | [stream](#SystemAsyncFileStreamReadOperationstream) | Internal stream.  |


### System.AsyncFileStream.ReadSomeOperation

Scheduler operation used to read some data from a file asynchronously.

Instances of this operation are created by [System.AsyncFileStream.readWord](System.AsyncFileStream.readWord).

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#SystemAsyncFileStreamReadSomeOperationcheck) | Checks for the operation completion.  |
| `override` `const`  | [get](#SystemAsyncFileStreamReadSomeOperationget) | Returns the word that was actually read.  |
| `const`  | [new](#SystemAsyncFileStreamReadSomeOperationnew) | Creates a new read operation to read at most `count` bytes from the given `stream`.  |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#SystemAsyncFileStreamReadSomeOperationsetup) | Setup the operation by calling the underlying asynchronous read function. Ret... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [buffer](#SystemAsyncFileStreamReadSomeOperationbuffer) | Internal read buffer.  |
| `final`  | [count](#SystemAsyncFileStreamReadSomeOperationcount) | Internal byte count.  |
| `@` `const`  | [g_lib](#SystemAsyncFileStreamReadSomeOperationg_lib) | Global library handle.  |
| `final`  | [stream](#SystemAsyncFileStreamReadSomeOperationstream) | Internal stream.  |


### System.AsyncFileStream.WriteOperation

Scheduler operation used to write data into a file asynchronously.

Instances of this operation are created by [System.AsyncFileStream.write](system.file#SystemAsyncFileStreamwrite).

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

#### Inherits

* [Runtime.Operation](runtime.operation#RuntimeOperation)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [check](#SystemAsyncFileStreamWriteOperationcheck) | Checks for the operation completion.  |
| `override` `const`  | [get](#SystemAsyncFileStreamWriteOperationget) | Returns the number of bytes that were actually written.  |
| `const`  | [new](#SystemAsyncFileStreamWriteOperationnew) | Creates a new write operation to send `buffer` on the given `stream`.  |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [setup](#SystemAsyncFileStreamWriteOperationsetup) | Setup the operation by calling the underlying asynchronous write function. Re... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [buffer](#SystemAsyncFileStreamWriteOperationbuffer) | Internal write buffer.  |
| `@` `const`  | [g_lib](#SystemAsyncFileStreamWriteOperationg_lib) | Global library handle.  |
| `final`  | [stream](#SystemAsyncFileStreamWriteOperationstream) | Internal stream.  |
| `final`  | [written](#SystemAsyncFileStreamWriteOperationwritten) | Internal written byte count.  |


### System.File

This class provides informations about a file in the file system like path,
size, rights, ...

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `enum` | [Permission](#SystemFilePermission) | This enum is used by the `System.File.Permission.System.File.permission` functi... |
| `const`  | [copy](#SystemFilecopy) | Creates a copy named `target` of the the file currently specified by this object. ... |
| `const`  | [createSymlink](#SystemFilecreateSymlink) | Creates a symbolic link named `target` that points to the file currently specif... |
| `const`  | [exists](#SystemFileexists) | Returns `true` if the file exists; otherwise returns `false`. Raises `System.File.`... |
| `const`  | [getAbsolutePath](#SystemFilegetAbsolutePath) | Returns an absolute path including the file name. Raises `System.File.Exceptio`... |
| `const`  | [getBaseName](#SystemFilegetBaseName) | Returns the base name of the file without the path.  |
| `const`  | [getBirthDate](#SystemFilegetBirthDate) | Returns the date when the file was created / born. Raises `System.File.Excepti`... |
| `const`  | [getCanonicalPath](#SystemFilegetCanonicalPath) | Returns a canonical path including the file name. Raises `System.File.Exceptio`... |
| `const`  | [getCompleteBaseName](#SystemFilegetCompleteBaseName) | Returns the base name of the file without the path including each parts after a ``... |
| `const`  | [getCompleteSuffix](#SystemFilegetCompleteSuffix) | Returns the suffix (extension) of the file including each parts after a `.` (do... |
| `const`  | [getDirectory](#SystemFilegetDirectory) | Returns the path of the object's parent directory as a `System.File.System.Dir`... |
| `const`  | [getGroup](#SystemFilegetGroup) | Returns the group of the file. On systems where files do not have groups, or ... |
| `const`  | [getGroupId](#SystemFilegetGroupId) | Returns the id of the group the file belongs to. Raises `System.File.Exception`... |
| `const`  | [getLastReadDate](#SystemFilegetLastReadDate) | Returns the date when the file was last read (accessed). Raises `System.File.E`... |
| `const`  | [getLastWriteDate](#SystemFilegetLastWriteDate) | Returns the date when the file was last write (modified). Raises `System.File.`... |
| `const`  | [getName](#SystemFilegetName) | Returns the name of the file, excluding the path.  |
| `const`  | [getOwner](#SystemFilegetOwner) | Returns the owner of the file. On systems where files do not have owners, or ... |
| `const`  | [getOwnerId](#SystemFilegetOwnerId) | Returns the id of the owner of the file. Raises `System.File.Exception.SystemE`... |
| `const`  | [getPath](#SystemFilegetPath) | Returns the file name, including the path (which may be absolute or relative).  |
| `const`  | [getSuffix](#SystemFilegetSuffix) | Returns the suffix (extension) of the file.  |
| `const`  | [isAbsolute](#SystemFileisAbsolute) | Returns `true` if the file path is absolute, otherwise returns `false` (i.e. the ... |
| `const`  | [isCanonical](#SystemFileisCanonical) | Returns `true` if the file path is canonical; otherwise returns `false`. Raises `S`... |
| `const`  | [isDirectory](#SystemFileisDirectory) | Returns `true` if this object points to a directory or to a symbolic link to a ... |
| `const`  | [isExecutable](#SystemFileisExecutable) | Returns `true` if the file is executable; otherwise returns `false`. Raises `Syste`... |
| `const`  | [isHidden](#SystemFileisHidden) | Returns `true` if this is a hidden file; otherwise returns `false`. Raises `System`... |
| `const`  | [isReadable](#SystemFileisReadable) | Returns `true` if the user can read the file; otherwise returns `false`. Raises `S`... |
| `const`  | [isRegularFile](#SystemFileisRegularFile) | Returns `true` if this object points to a regular file or to a symbolic link to... |
| `const`  | [isRelative](#SystemFileisRelative) | Returns `true` if the file path is relative, otherwise returns `false` (i.e. the ... |
| `const`  | [isRoot](#SystemFileisRoot) | Returns `true` if the object points to a directory or to a symbolic link to a d... |
| `const`  | [isSymlink](#SystemFileisSymlink) | Returns `true` if this object points to a symbolic link; otherwise returns `false`. ... |
| `const`  | [isWritable](#SystemFileisWritable) | Returns `true` if the user can write to the file; otherwise returns `false`. Raises ``... |
| `const`  | [makeAbsolute](#SystemFilemakeAbsolute) | Converts the file's path to an absolute path if it is not already in that form. ... |
| `const`  | [makeCanonical](#SystemFilemakeCanonical) | Converts the file's path to a canonical path if it is not already in that form. ... |
| `const`  | [new](#SystemFilenew) | Creates a new instance pointing to the file specified by the given `path`. The ... |
| `const`  | [open](#SystemFileopen) | Opens the file using `mode`, returning an instance of `System.File.System.FileSt`... |
| `const`  | [openAsync](#SystemFileopenAsync) | Opens the file using `mode`, returning an instance of `System.File.System.AsyncF`... |
| `const`  | [permission](#SystemFilepermission) | Tests for file permissions. The permissions argument can be several flags of ... |
| `const`  | [readSymlink](#SystemFilereadSymlink) | Returns the absolute path to the file or directory a symbolic link points to,... |
| `const`  | [remove](#SystemFileremove) | Removes the file currently specified by this object. Raises `System.File.Excep`... |
| `const`  | [rename](#SystemFilerename) | Renames the file currently specified by this object to `name`. Raises `System.Fi`... |
| `const`  | [size](#SystemFilesize) | Returns the file size in bytes. If the file does not exist or cannot be fetch... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [g_lib](#SystemFileg_lib) | Global library handle.  |
| `const`  | [getNameBounds](#SystemFilegetNameBounds) | Returns the `[start, end)` bounds of the file or directory name, ignoring any t... |
| `final`  | [path](#SystemFilepath) | Internal file path.  |


### System.FileStream

This class provides a stream interface to read and write data to a file.

> This type is not copyable

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [atEnd](#SystemFileStreamatEnd) | Returns `true` if the end of the file has been reached; otherwise returns `false`. ... |
| `const`  | [close](#SystemFileStreamclose) | Flushes buffered modifications and closes the file. Raises `System.FileStream.`... |
| `const`  | [delete](#SystemFileStreamdelete) | Destroy the instance and close the file handle if it is open.  |
| `const`  | [flush](#SystemFileStreamflush) | Flushes any buffered data to the file. Raises `System.FileStream.Exception.Sys`... |
| `const`  | [getHandle](#SystemFileStreamgetHandle) | Returns the file's handle as an instance of `mint::handle_t` or `none` if the fil... |
| `const`  | [isOpen](#SystemFileStreamisOpen) | Returns `true` if the file is open; otherwise returns `false`.  |
| `const`  | [open](#SystemFileStreamopen) | Opens the file pointed by `path` using `mode`, returning `true` if successful; othe... |
| `const`  | [read](#SystemFileStreamread) | Returns all remaining data from the file as an instance of `System.FileStream.`... |
| `const`  | [readSome](#SystemFileStreamreadSome) | Returns at most `count` bytes of data from the file as an instance of `System.Fi`... |
| `const`  | [rewind](#SystemFileStreamrewind) | Sets the position that data is written to or read from to the beginning of th... |
| `const`  | [seek](#SystemFileStreamseek) | Sets the position that data is written to or read from to `pos`. If `pos` is in t... |
| `const`  | [tell](#SystemFileStreamtell) | Returns the position that data is written to or read from. Raises `System.File`... |
| `const`  | [write](#SystemFileStreamwrite) | Writes the content of `data` to the file. The `data` parameter must be an instanc... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [clone](#SystemFileStreamclone) | Disable object copy.  |
| `final`  | [d_ptr](#SystemFileStreamd_ptr) | Object data.  |
| `@` `const`  | [g_lib](#SystemFileStreamg_lib) | Global library handle.  |



## Functions

* [System.open](#Systemopen)
* [System.openAsync](#SystemopenAsync)
* [toFile](#toFile)

## Descriptions

### System.AsyncFileStream.FlushOperation.check

`def (self, result)`

Checks for the operation completion.

### System.AsyncFileStream.FlushOperation.g_lib

`lib ('libmint-system')`

Global library handle.

### System.AsyncFileStream.FlushOperation.new

`def (self, stream)`

Creates a new flush operation for the given `stream`.

### System.AsyncFileStream.FlushOperation.setup

`def (self, scheduler)`

Setup the operation by calling the underlying asynchronous flush function. Returns the internal object data
of the operation. The operation will be completed using `scheduler`.

### System.AsyncFileStream.FlushOperation.stream

`null`

Internal stream.

### System.AsyncFileStream.ReadOperation.buffer

`null`

Internal read buffer.

### System.AsyncFileStream.ReadOperation.check

`def (self, result)`

Checks for the operation completion.

### System.AsyncFileStream.ReadOperation.g_lib

`lib ('libmint-system')`

Global library handle.

### System.AsyncFileStream.ReadOperation.get

`def (self)`

Returns the word that was actually read.

### System.AsyncFileStream.ReadOperation.new

`def (self, stream)`

Creates a new read operation to read all the remaining data from the given `stream`.

### System.AsyncFileStream.ReadOperation.setup

`def (self, scheduler)`

Setup the operation by calling the underlying asynchronous read function. Returns the internal object data
of the operation. The operation will be completed using `scheduler`.

### System.AsyncFileStream.ReadOperation.stream

`null`

Internal stream.

### System.AsyncFileStream.ReadSomeOperation.buffer

`null`

Internal read buffer.

### System.AsyncFileStream.ReadSomeOperation.check

`def (self, result)`

Checks for the operation completion.

### System.AsyncFileStream.ReadSomeOperation.count

`0`

Internal byte count.

### System.AsyncFileStream.ReadSomeOperation.g_lib

`lib ('libmint-system')`

Global library handle.

### System.AsyncFileStream.ReadSomeOperation.get

`def (self)`

Returns the word that was actually read.

### System.AsyncFileStream.ReadSomeOperation.new

`def (self, stream, count)`

Creates a new read operation to read at most `count` bytes from the given `stream`.

### System.AsyncFileStream.ReadSomeOperation.setup

`def (self, scheduler)`

Setup the operation by calling the underlying asynchronous read function. Returns the internal object data
of the operation. The operation will be completed using `scheduler`.

### System.AsyncFileStream.ReadSomeOperation.stream

`null`

Internal stream.

### System.AsyncFileStream.WriteOperation.buffer

`null`

Internal write buffer.

### System.AsyncFileStream.WriteOperation.check

`def (self, result)`

Checks for the operation completion.

### System.AsyncFileStream.WriteOperation.g_lib

`lib ('libmint-system')`

Global library handle.

### System.AsyncFileStream.WriteOperation.get

`def (self)`

Returns the number of bytes that were actually written.

### System.AsyncFileStream.WriteOperation.new

`def (self, stream, buffer)`

Creates a new write operation to send `buffer` on the given `stream`.

### System.AsyncFileStream.WriteOperation.setup

`def (self, scheduler)`

Setup the operation by calling the underlying asynchronous write function. Returns the internal object data
of the operation. The operation will be completed using `scheduler`.

### System.AsyncFileStream.WriteOperation.stream

`null`

Internal stream.

### System.AsyncFileStream.WriteOperation.written

`none`

Internal written byte count.

### System.AsyncFileStream.atEnd

`def (const self)`

Returns `true` if the end of the file has been reached; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.AsyncFileStream.clone

`none`

Disable object copy.

### System.AsyncFileStream.close

`def (self)`

Flushes buffered modifications and closes the file.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.AsyncFileStream.d_ptr

`null`

Object data.

### System.AsyncFileStream.delete

`def (self)`

Destroy the instance and close the file handle if it is open.

### System.AsyncFileStream.flush

`def (self)`

Flushes any buffered data to the file.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.AsyncFileStream.g_lib

`lib ('libmint-system')`

Global library handle.

### System.AsyncFileStream.getHandle

`def (const self)`

Returns the file's handle as an instance of `mint::handle_t` or `none` if the file has no handle.

### System.AsyncFileStream.getScheduler

`def (const self)`

Returns the scheduler associated with the file.

### System.AsyncFileStream.isOpen

`def (const self)`

Returns `true` if the file is open; otherwise returns `false`.

### System.AsyncFileStream.new

`def (self, scheduler)`

Creates a new file stream bound to `scheduler`. The `scheduler` parameter an instance of [Runtime.Scheduler](runtime.scheduler#RuntimeScheduler)
used to schedule asynchronous operations on the file.

### System.AsyncFileStream.open

`def (self, path, mode = 'r')`

Opens the file pointed by `path` using `mode`, returning `true` if successful; otherwise `false`.

The `mode` parameter can be one of the following strings :
| String | Meaning                                                                                                                                                                                      |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `'r+'` | Open a file for update (both for input and output). The file must exist.                                                                                                                     |
| `'r' ` | Open file for input operations. The file must exist.                                                                                                                                         |
| `'w' ` | Create an empty file for output operations. If a file with the same name already exists, its contents are discarded and the file is treated as a new empty file.                             |
| `'w+'` | Create an empty file and open it for update (both for input and output). If a file with the same name already exists its contents are discarded and the file is treated as a new empty file. |
| `'a' ` | Open file for output at the end of a file. Output operations always write data at the end of the file, expanding it. The file is created if it does not exist.                               |
| `'a+'` | Open a file for update (both for input and output) with all output operations writing data at the end of the file. The file is created if it does not exist.                                 |

The `'b'` character can be added at the second position of any string to open the file in binary mode.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.AsyncFileStream.read

`def (self)`

Returns all remaining data from the file as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream) or `none` if no data is
available.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.AsyncFileStream.readSome

`def (self, count)`

Returns at most `count` bytes of data from the file as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream) or `none`
if no data is available.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.AsyncFileStream.rewind

`def (self)`

Sets the position that data is written to or read from to the beginning
of the file.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.AsyncFileStream.scheduler

`null`

Internal scheduler.

### System.AsyncFileStream.seek

`def (self, pos)`

Sets the position that data is written to or read from to `pos`.

If `pos` is in the range `0...self.size()`, the position is moved
relatively from the begin of the file.

If `pos` is in the range `-1..-self.size()`, the position is moved
relatively from the end of the file.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.AsyncFileStream.tell

`def (const self)`

Returns the position that data is written to or read from.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.AsyncFileStream.write

`def (self, data)`

Writes the content of `data` to the file. The `data` parameter must be an instance of
[Serializer.DataStream](serializer.data-stream#SerializerDataStream). Returns the number of bytes that were actually written.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.Permission.ExecGroup

`0x0010`

The file is executable by the group.

### System.File.Permission.ExecOther

`0x0001`

The file is executable by anyone.

### System.File.Permission.ExecOwner

`0x1000`

The file is executable by the owner of the file.

### System.File.Permission.ExecUser

`0x0100`

The file is executable by the user.

### System.File.Permission.ReadGroup

`0x0040`

The file is readable by the group.

### System.File.Permission.ReadOther

`0x0004`

The file is readable by anyone.

### System.File.Permission.ReadOwner

`0x4000`

The file is readable by the owner of the file.

### System.File.Permission.ReadUser

`0x0400`

The file is readable by the user.

### System.File.Permission.WriteGroup

`0x0020`

The file is writable by the group.

### System.File.Permission.WriteOther

`0x0002`

The file is writable by anyone.

### System.File.Permission.WriteOwner

`0x2000`

The file is writable by the owner of the file.

### System.File.Permission.WriteUser

`0x0200`

The file is writable by the user.

### System.File.copy

`def (self, target)`

Creates a copy named `target` of the the file currently specified by
this object.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.createSymlink

`def (self, target)`

Creates a symbolic link named `target` that points to the file 
currently specified by this object.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.exists

`def (const self)`

Returns `true` if the file exists; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.g_lib

`lib ('libmint-system')`

Global library handle.

### System.File.getAbsolutePath

`def (const self)`

Returns an absolute path including the file name.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.getBaseName

`def (const self)`

Returns the base name of the file without the path.

### System.File.getBirthDate

`def (const self)`

Returns the date when the file was created / born.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.getCanonicalPath

`def (const self)`

Returns a canonical path including the file name.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.getCompleteBaseName

`def (const self)`

Returns the base name of the file without the path including each parts
after a `.` (dot) character before the last suffix.

### System.File.getCompleteSuffix

`def (const self)`

Returns the suffix (extension) of the file including each parts
after a `.` (dot) character after the base name.

### System.File.getDirectory

`def (const self)`

Returns the path of the object's parent directory as a [System.Directory](system.directory#SystemDirectory)
object.

### System.File.getGroup

`def (const self)`

Returns the group of the file. On systems where files do not have groups,
or if an error occurs, an empty string is returned.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.getGroupId

`def (const self)`

Returns the id of the group the file belongs to.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.getLastReadDate

`def (const self)`

Returns the date when the file was last read (accessed).

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.getLastWriteDate

`def (const self)`

Returns the date when the file was last write (modified).

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.getName

`def (const self)`

Returns the name of the file, excluding the path.

### System.File.getNameBounds

`def (const self)`

Returns the `[start, end)` bounds of the file or directory name,
ignoring any trailing directory separators.

### System.File.getOwner

`def (const self)`

Returns the owner of the file. On systems where files do not have owners,
or if an error occurs, an empty string is returned.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.getOwnerId

`def (const self)`

Returns the id of the owner of the file.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.getPath

`def (const self)`

Returns the file name, including the path (which may be absolute or relative).

### System.File.getSuffix

`def (const self)`

Returns the suffix (extension) of the file.

### System.File.isAbsolute

`def (const self)`

Returns `true` if the file path is absolute, otherwise returns `false` (i.e. the path is relative).

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.isCanonical

`def (const self)`

Returns `true` if the file path is canonical; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.isDirectory

`def (const self)`

Returns `true` if this object points to a directory or to a symbolic
link to a directory; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.isExecutable

`def (const self)`

Returns `true` if the file is executable; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.isHidden

`def (const self)`

Returns `true` if this is a hidden file; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.isReadable

`def (const self)`

Returns `true` if the user can read the file; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.isRegularFile

`def (const self)`

Returns `true` if this object points to a regular file or to a symbolic
link to a regular file. Returns `false` if the object points to something
which isn't a file, such as a directory.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.isRelative

`def (const self)`

Returns `true` if the file path is relative, otherwise returns `false` (i.e. the path is absolute).

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.isRoot

`def (const self)`

Returns `true` if the object points to a directory or to a symbolic link
to a directory which is the root directory; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.isSymlink

`def (const self)`

Returns `true` if this object points to a symbolic link; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.isWritable

`def (const self)`

Returns `true` if the user can write to the file; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.makeAbsolute

`def (self)`

Converts the file's path to an absolute path if it is not already in that form.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.makeCanonical

`def (self)`

Converts the file's path to a canonical path if it is not already in that form.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.new

`def (self, path)`

Creates a new instance pointing to the file specified by the given `path`.

The parameter is used as a string to get the target file path.

### System.File.open

`def (self, mode = 'r')`

Opens the file using `mode`, returning an instance of [System.FileStream](system.file#SystemFileStream) if successful; otherwise `none`.

The `mode` parameter can be one of the following strings :
| String | Meaning                                                                                                                                                                                      |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `'r+'` | Open a file for update (both for input and output). The file must exist.                                                                                                                     |
| `'r' ` | Open file for input operations. The file must exist.                                                                                                                                         |
| `'w' ` | Create an empty file for output operations. If a file with the same name already exists, its contents are discarded and the file is treated as a new empty file.                             |
| `'w+'` | Create an empty file and open it for update (both for input and output). If a file with the same name already exists its contents are discarded and the file is treated as a new empty file. |
| `'a' ` | Open file for output at the end of a file. Output operations always write data at the end of the file, expanding it. The file is created if it does not exist.                               |
| `'a+'` | Open a file for update (both for input and output) with all output operations writing data at the end of the file. The file is created if it does not exist.                                 |

The `'b'` character can be added at the second position of any string to open the file in binary mode.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.openAsync

`def (self, scheduler, mode = 'r')`

Opens the file using `mode`, returning an instance of [System.AsyncFileStream](system.file#SystemAsyncFileStream) bound to `scheduler` if
successful; otherwise `none`. The `scheduler` parameter an instance of [Runtime.Scheduler](runtime.scheduler#RuntimeScheduler) used to schedule
asynchronous operations on the file.

The `mode` parameter can be one of the following strings :
| String | Meaning                                                                                                                                                                                      |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `'r+'` | Open a file for update (both for input and output). The file must exist.                                                                                                                     |
| `'r' ` | Open file for input operations. The file must exist.                                                                                                                                         |
| `'w' ` | Create an empty file for output operations. If a file with the same name already exists, its contents are discarded and the file is treated as a new empty file.                             |
| `'w+'` | Create an empty file and open it for update (both for input and output). If a file with the same name already exists its contents are discarded and the file is treated as a new empty file. |
| `'a' ` | Open file for output at the end of a file. Output operations always write data at the end of the file, expanding it. The file is created if it does not exist.                               |
| `'a+'` | Open a file for update (both for input and output) with all output operations writing data at the end of the file. The file is created if it does not exist.                                 |

The `'b'` character can be added at the second position of any string to open the file in binary mode.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.path

`''`

Internal file path.

### System.File.permission

`def (const self, permissions)`

Tests for file permissions. The permissions argument can be several
flags of type [System.File.Permission](system.file#SystemFilePermission) OR-ed together to check for
permission combinations.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.readSymlink

`def (const self)`

Returns the absolute path to the file or directory a symbolic link
points to, or the object's path if it is not a symbolic link.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.remove

`def (self)`

Removes the file currently specified by this object.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.rename

`def (self, name)`

Renames the file currently specified by this object to `name`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.File.size

`def (const self)`

Returns the file size in bytes. If the file does not exist or cannot
be fetched, `0` is returned.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.FileStream.atEnd

`def (const self)`

Returns `true` if the end of the file has been reached; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.FileStream.clone

`none`

Disable object copy.

### System.FileStream.close

`def (self)`

Flushes buffered modifications and closes the file.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.FileStream.d_ptr

`null`

Object data.

### System.FileStream.delete

`def (self)`

Destroy the instance and close the file handle if it is open.

### System.FileStream.flush

`def (self)`

Flushes any buffered data to the file.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.FileStream.g_lib

`lib ('libmint-system')`

Global library handle.

### System.FileStream.getHandle

`def (const self)`

Returns the file's handle as an instance of `mint::handle_t` or `none` if the file has no handle.

### System.FileStream.isOpen

`def (const self)`

Returns `true` if the file is open; otherwise returns `false`.

### System.FileStream.open

`def (self, path, mode = 'r')`

Opens the file pointed by `path` using `mode`, returning `true` if successful; otherwise `false`.

The `mode` parameter can be one of the following strings :
| String | Meaning                                                                                                                                                                                      |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `'r+'` | Open a file for update (both for input and output). The file must exist.                                                                                                                     |
| `'r' ` | Open file for input operations. The file must exist.                                                                                                                                         |
| `'w' ` | Create an empty file for output operations. If a file with the same name already exists, its contents are discarded and the file is treated as a new empty file.                             |
| `'w+'` | Create an empty file and open it for update (both for input and output). If a file with the same name already exists its contents are discarded and the file is treated as a new empty file. |
| `'a' ` | Open file for output at the end of a file. Output operations always write data at the end of the file, expanding it. The file is created if it does not exist.                               |
| `'a+'` | Open a file for update (both for input and output) with all output operations writing data at the end of the file. The file is created if it does not exist.                                 |

The `'b'` character can be added at the second position of any string to open the file in binary mode.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.FileStream.read

`def (self)`

Returns all remaining data from the file as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream) or `none` if no data is
available.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.FileStream.readSome

`def (self, count)`

Returns at most `count` bytes of data from the file as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream) or `none`
if no data is available.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.FileStream.rewind

`def (self)`

Sets the position that data is written to or read from to the beginning
of the file.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.FileStream.seek

`def (self, pos)`

Sets the position that data is written to or read from to `pos`.

If `pos` is in the range `0...self.size()`, the position is moved
relatively from the begin of the file.

If `pos` is in the range `-1..-self.size()`, the position is moved
relatively from the end of the file.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.FileStream.tell

`def (const self)`

Returns the position that data is written to or read from.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.FileStream.write

`def (self, data)`

Writes the content of `data` to the file. The `data` parameter must be an instance of
[Serializer.DataStream](serializer.data-stream#SerializerDataStream). Returns the number of bytes that were actually written.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.open

`def (path, mode = 'r')`

Creates a new [System.FileStream](system.file#SystemFileStream) to represent the file with the specified `path`.
The file is then opened with the given `mode`. Returns the file on success;
otherwise returns `null`.

### System.openAsync

`def (scheduler, path, mode = 'r')`

Creates a new [System.AsyncFileStream](system.file#SystemAsyncFileStream) to represent the file with the specified `path`.
The file is then opened with the given `mode`. Returns the file on success;
otherwise returns `null`.

### toFile

`def (self)`

Converts `self` to [System.File](system.file#SystemFile). If `value` is already a [System.File](system.file#SystemFile), the object is returned; otherwise,
if it provides a `toFile` method, the result of the method call is returned; otherwise, a new object is created.

