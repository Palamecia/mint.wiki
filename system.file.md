# Module

`load system.file`


This module provides the [[System.File|system.file#SystemFile]] class which allow interactions with the
filesystem for one specific file.


# Packages

* [[System|Package System]]

# Enums

## System.File.Permission


This enum is used by the [[System.File.permission|system.file#SystemFilepermission]] function to report the
permissions and ownership of a file. The values may be OR-ed together to
test multiple permissions and ownership values.


| Constant | Value | Description |
|----------|-------|-------------|
| [ExecGroup](#SystemFilePermissionExecGroup) | `0x0010` | The file is executable by the group. |
| [ExecOther](#SystemFilePermissionExecOther) | `0x0001` | The file is executable by anyone. |
| [ExecOwner](#SystemFilePermissionExecOwner) | `0x1000` | The file is executable by the owner of the file. |
| [ExecUser](#SystemFilePermissionExecUser) | `0x0100` | The file is executable by the user. |
| [ReadGroup](#SystemFilePermissionReadGroup) | `0x0040` | The file is readable by the group. |
| [ReadOther](#SystemFilePermissionReadOther) | `0x0004` | The file is readable by anyone. |
| [ReadOwner](#SystemFilePermissionReadOwner) | `0x4000` | The file is readable by the owner of the file. |
| [ReadUser](#SystemFilePermissionReadUser) | `0x0400` | The file is readable by the user. |
| [WriteGroup](#SystemFilePermissionWriteGroup) | `0x0020` | The file is writable by the group. |
| [WriteOther](#SystemFilePermissionWriteOther) | `0x0002` | The file is writable by anyone. |
| [WriteOwner](#SystemFilePermissionWriteOwner) | `0x2000` | The file is writable by the owner of the file. |
| [WriteUser](#SystemFilePermissionWriteUser) | `0x0200` | The file is writable by the user. |


# Classes

## System.File


This class provides informations about a file in the file system like path,
size, rights, ...
It also provides an interface to read or write data from/to the file.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [<<](#SystemFile-1) | Writes the string `data` to the stream, and returns a reference to the System... |
| `+` `const`  | [>>](#SystemFile-2) | Reads a word from the stream and stores it in `data` , then returns a referen... |
| `+` `enum` | [Permission](#SystemFilePermission) | This enum is used by the System.File.permission function to report the permis... |
| `+` `const`  | [absolutePath](#SystemFileabsolutePath) | Returns an absolute path including the file name.  |
| `+` `const`  | [atEnd](#SystemFileatEnd) | Returns `true` if the end of the file has been reached; otherwise returns `f`... |
| `+` `const`  | [baseName](#SystemFilebaseName) | Returns the base name of the file without the path.  |
| `+` `const`  | [birthTime](#SystemFilebirthTime) | Returns the date when the file was created / born.  |
| `+` `const`  | [close](#SystemFileclose) | Flushes buffered modifications and closes the file. An instance of SystemErro... |
| `-`  | [codec](#SystemFilecodec) | Internal file codec. |
| `+` `const`  | [completeBaseName](#SystemFilecompleteBaseName) | Returns the base name of the file without the path including each parts after... |
| `+` `const`  | [completeSuffix](#SystemFilecompleteSuffix) | Returns the suffix (extension) of the file including each parts after a `.` (... |
| `+` `const`  | [copy](#SystemFilecopy) | Creates a copy named `target` of the the file currently specified by this obj... |
| `-`  | [d_ptr](#SystemFiled_ptr) | Object data. |
| `+` `const`  | [delete](#SystemFiledelete) | Destroy the instance and close the file descriptor if it is open.  |
| `+` `const`  | [exists](#SystemFileexists) | Returns `true` if the file exists; otherwise returns `false` .  |
| `+` `const`  | [flush](#SystemFileflush) | Flushes any buffered data to the file. An instance of SystemError is raised o... |
| `-` `@`  | [g_lib](#SystemFileg_lib) | Global library handle. |
| `+` `const`  | [getCodec](#SystemFilegetCodec) | Returns the codec that is current assigned to the file. If the file use the d... |
| `+` `const`  | [getDescriptor](#SystemFilegetDescriptor) | Returns the file descriptor openned by this object or `none` if the file is n... |
| `+` `const`  | [getDirectory](#SystemFilegetDirectory) | Returns the path of the object's parent directory as a System.Directory object.  |
| `+` `const`  | [getGroup](#SystemFilegetGroup) | Returns the group of the file. On systems where files do not have groups, or ... |
| `+` `const`  | [getGroupId](#SystemFilegetGroupId) | Returns the id of the group the file belongs to.  |
| `+` `const`  | [getName](#SystemFilegetName) | Returns the name of the file, excluding the path.  |
| `+` `const`  | [getOwner](#SystemFilegetOwner) | Returns the owner of the file. On systems where files do not have owners, or ... |
| `+` `const`  | [getOwnerId](#SystemFilegetOwnerId) | Returns the id of the owner of the file.  |
| `+` `const`  | [getPath](#SystemFilegetPath) | Returns the file name, including the path (which may be absolute or relative).  |
| `+` `const`  | [isAbsolute](#SystemFileisAbsolute) | Returns `true` if the file path is absolute, otherwise returns `false` (i.e. ... |
| `+` `const`  | [isBundle](#SystemFileisBundle) | Returns `true` if this object points to a bundle or to a symbolic link to a b... |
| `+` `const`  | [isDirectory](#SystemFileisDirectory) | Returns `true` if this object points to a directory or to a symbolic link to ... |
| `+` `const`  | [isExecutable](#SystemFileisExecutable) | Returns `true` if the file is executable; otherwise returns `false` .  |
| `+` `const`  | [isFile](#SystemFileisFile) | Returns `true` if this object points to a regular file or to a symbolic link ... |
| `+` `const`  | [isHidden](#SystemFileisHidden) | Returns `true` if this is a hidden file; otherwise returns `false` .  |
| `+` `const`  | [isOpen](#SystemFileisOpen) | Returns `true` if the file is open; otherwise returns `false` .  |
| `+` `const`  | [isReadable](#SystemFileisReadable) | Returns `true` if the user can read the file; otherwise returns `false` .  |
| `+` `const`  | [isRelative](#SystemFileisRelative) | Returns `true` if the file path is relative, otherwise returns `false` (i.e. ... |
| `+` `const`  | [isRoot](#SystemFileisRoot) | Returns `true` if the object points to a directory or to a symbolic link to a... |
| `+` `const`  | [isSymlink](#SystemFileisSymlink) | Returns `true` if this object points to a symbolic link; otherwise returns ``... |
| `+` `const`  | [isWritable](#SystemFileisWritable) | Returns `true` if the user can write to the file; otherwise returns `false` .  |
| `+` `const`  | [lastModified](#SystemFilelastModified) | Returns the date when the file was last modified.  |
| `+` `const`  | [lastRead](#SystemFilelastRead) | Returns the date when the file was last read (accessed).  |
| `+` `const`  | [link](#SystemFilelink) | Creates a link named `target` that points to the file currently specified by ... |
| `+` `const`  | [makeAbsolute](#SystemFilemakeAbsolute) | Converts the file's path to an absolute path if it is not already in that form.  |
| `+` `const`  | [new](#SystemFilenew) | Creates a new instance pointing to the file specified by the given `path` .  |
| `+` `const`  | [open](#SystemFileopen) | Opens the file using `mode` , returning `true` if successful; otherwise `fal`... |
| `-`  | [path](#SystemFilepath) | Internal file path. |
| `+` `const`  | [permission](#SystemFilepermission) | Tests for file permissions. The permissions argument can be several flags of ... |
| `+` `const`  | [read](#SystemFileread) | Reads all remaining data from the file, and returns it as a string. An instan... |
| `+` `const`  | [readChar](#SystemFilereadChar) | Reads the next character from the file, and returns it as a string. Data is r... |
| `+` `const`  | [readDataStream](#SystemFilereadDataStream) | Reads all remaining data from the file, and returns it as a DataStream. > Not... |
| `+` `const`  | [readLine](#SystemFilereadLine) | Reads the next line from the file, and returns it as a string. Data is read u... |
| `+` `const`  | [readLines](#SystemFilereadLines) | Returns an iterator on each remaining lines of the file. An instance of Syste... |
| `+` `const`  | [readUInt8](#SystemFilereadUInt8) | Reads the next byte from the file, and returns it as a uint8. An instance of ... |
| `+` `const`  | [readWord](#SystemFilereadWord) | Reads a word from the file, and returns it as a string. Words are separated b... |
| `+` `const`  | [remove](#SystemFileremove) | Removes the file currently specified by this object. An instance of SystemErr... |
| `+` `const`  | [rename](#SystemFilerename) | Renames the file currently specified by this object to `name` . An instance o... |
| `+` `const`  | [seek](#SystemFileseek) | Sets the position that data is written to or read from to `pos` . If `pos` is... |
| `+` `const`  | [setCodec](#SystemFilesetCodec) | Sets the codec for this file to `codec` . The codec is used for decoding any ... |
| `+` `const`  | [size](#SystemFilesize) | Returns the file size in bytes. If the file does not exist or cannot be fetch... |
| `+` `const`  | [suffix](#SystemFilesuffix) | Returns the suffix (extension) of the file.  |
| `+` `const`  | [symlinkTarget](#SystemFilesymlinkTarget) | Returns the absolute path to the file or directory a symbolic link points to,... |
| `+` `const`  | [tell](#SystemFiletell) | Returns the position that data is written to or read from. An instance of Sys... |
| `+` `const`  | [write](#SystemFilewrite) | Writes the content of `data` to the file. Returns the number of bytes that we... |


# Functions

* [System.open](#Systemopen)

# Descriptions

## System.File.<<

`def (self, data)`


Writes the string `data` to the stream, and returns a reference to the
[[System.File|system.file#SystemFile]]. The string is first encoded using the assigned codec
(the default is UTF-8) before it is written to the stream.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.>>

`def (self, data)`


Reads a word from the stream and stores it in `data` , then returns a
reference to the stream. Words are separated by whitespace (i.e., all
characters for which [[isSpace|mint.string#isSpace]] returns `true` ).

Leading whitespace are skipped.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.Permission.ExecGroup

`0x0010`

The file is executable by the group.

## System.File.Permission.ExecOther

`0x0001`

The file is executable by anyone.

## System.File.Permission.ExecOwner

`0x1000`

The file is executable by the owner of the file.

## System.File.Permission.ExecUser

`0x0100`

The file is executable by the user.

## System.File.Permission.ReadGroup

`0x0040`

The file is readable by the group.

## System.File.Permission.ReadOther

`0x0004`

The file is readable by anyone.

## System.File.Permission.ReadOwner

`0x4000`

The file is readable by the owner of the file.

## System.File.Permission.ReadUser

`0x0400`

The file is readable by the user.

## System.File.Permission.WriteGroup

`0x0020`

The file is writable by the group.

## System.File.Permission.WriteOther

`0x0002`

The file is writable by anyone.

## System.File.Permission.WriteOwner

`0x2000`

The file is writable by the owner of the file.

## System.File.Permission.WriteUser

`0x0200`

The file is writable by the user.

## System.File.absolutePath

`def (const self)`


Returns an absolute path including the file name.


## System.File.atEnd

`def (const self)`


Returns `true` if the end of the file has been reached; otherwise returns `false` .

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.baseName

`def (const self)`


Returns the base name of the file without the path.


## System.File.birthTime

`def (const self)`


Returns the date when the file was created / born.


## System.File.close

`def (self)`


Flushes buffered modifications and closes the file.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.codec

`null`

Internal file codec.

## System.File.completeBaseName

`def (const self)`


Returns the base name of the file without the path including each parts
after a `.` (dot) character before the last suffix.


## System.File.completeSuffix

`def (const self)`


Returns the suffix (extension) of the file including each parts
after a `.` (dot) character after the base name.


## System.File.copy

`def (self, target)`


Creates a copy named `target` of the the file currently specified by
this object.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.d_ptr

`null`

Object data.

## System.File.delete

`def (self)`


Destroy the instance and close the file descriptor if it is open.


## System.File.exists

`def (const self)`


Returns `true` if the file exists; otherwise returns `false` .


## System.File.flush

`def (self)`


Flushes any buffered data to the file.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.g_lib

`lib ('libmint-system')`

Global library handle.

## System.File.getCodec

`def (const self)`


Returns the codec that is current assigned to the file. If the file
use the default codec (UTF-8), `null` is returned.


## System.File.getDescriptor

`def (const self)`


Returns the file descriptor openned by this object or `none` if the
file is not oppened.


## System.File.getDirectory

`def (const self)`


Returns the path of the object's parent directory as a [[System.Directory|system.directory#SystemDirectory]]
object.


## System.File.getGroup

`def (const self)`


Returns the group of the file. On systems where files do not have groups,
or if an error occurs, an empty string is returned.


## System.File.getGroupId

`def (const self)`


Returns the id of the group the file belongs to.


## System.File.getName

`def (const self)`


Returns the name of the file, excluding the path.


## System.File.getOwner

`def (const self)`


Returns the owner of the file. On systems where files do not have owners,
or if an error occurs, an empty string is returned.


## System.File.getOwnerId

`def (const self)`


Returns the id of the owner of the file.


## System.File.getPath

`def (const self)`


Returns the file name, including the path (which may be absolute or relative).


## System.File.isAbsolute

`def (const self)`


Returns `true` if the file path is absolute, otherwise returns `false` (i.e. the path is relative).


## System.File.isBundle

`def (const self)`


Returns `true` if this object points to a bundle or to a symbolic link
to a bundle on macOS and iOS; otherwise returns `false` .


## System.File.isDirectory

`def (const self)`


Returns `true` if this object points to a directory or to a symbolic
link to a directory; otherwise returns `false` .


## System.File.isExecutable

`def (const self)`


Returns `true` if the file is executable; otherwise returns `false` .


## System.File.isFile

`def (const self)`


Returns `true` if this object points to a regular file or to a symbolic
link to a regular file. Returns `false` if the object points to something
which isn't a file, such as a directory.


## System.File.isHidden

`def (const self)`


Returns `true` if this is a hidden file; otherwise returns `false` .


## System.File.isOpen

`def (const self)`


Returns `true` if the file is open; otherwise returns `false` .


## System.File.isReadable

`def (const self)`


Returns `true` if the user can read the file; otherwise returns `false` .


## System.File.isRelative

`def (const self)`


Returns `true` if the file path is relative, otherwise returns `false` (i.e. the path is absolute).


## System.File.isRoot

`def (const self)`


Returns `true` if the object points to a directory or to a symbolic link
to a directory which is the root directory; otherwise returns `false` .


## System.File.isSymlink

`def (const self)`


Returns `true` if this object points to a symbolic link; otherwise returns `false` .


## System.File.isWritable

`def (const self)`


Returns `true` if the user can write to the file; otherwise returns `false` .


## System.File.lastModified

`def (const self)`


Returns the date when the file was last modified.


## System.File.lastRead

`def (const self)`


Returns the date when the file was last read (accessed).


## System.File.link

`def (self, target)`


Creates a link named `target` that points to the file currently specified
by this object.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.makeAbsolute

`def (self)`


Converts the file's path to an absolute path if it is not already in that form.


## System.File.new

`def (self, path)`


Creates a new instance pointing to the file specified by the given `path` .


## System.File.open

`def (self, mode = 'r')`


Opens the file using `mode` , returning `true` if successful; otherwise `false` .

The `mode` parameter can be one of the following strings :
| String | Meaning |
|--------|---------|
| 'r' | Open file for input operations. The file must exist. |
| 'r+' | Open a file for update (both for input and output). The file must exist. |
| 'w' | Create an empty file for output operations. If a file with the same name already exists, its contents are discarded and the file is treated as a new empty file. |
| 'w+' | Create an empty file and open it for update (both for input and output). If a file with the same name already exists its contents are discarded and the file is treated as a new empty file. |
| 'a' | Open file for output at the end of a file. Output operations always write data at the end of the file, expanding it. The file is created if it does not exist. |
| 'a+' | Open a file for update (both for input and output) with all output operations writing data at the end of the file. The file is created if it does not exist. |

The `'b'` character can be added at the second position of any string to open the file in binary mode.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.path

`''`

Internal file path.

## System.File.permission

`def (const self, permissions)`


Tests for file permissions. The permissions argument can be several
flags of type [[System.File.Permission|system.file#SystemFilePermission]] OR-ed together to check for
permission combinations.


## System.File.read

`def (self)`


Reads all remaining data from the file, and returns it as a string.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.readChar

`def (self)`


Reads the next character from the file, and returns it as a string.
Data is read until a valid character is read or if the end of file
is detected.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.readDataStream

`def (self)`


Reads all remaining data from the file, and returns it as a
[[DataStream|serializer.datastream#DataStream]].

> Note: The purpose of this methode is to read raw data,
to read text use [[System.File.read|system.file#SystemFileread]].

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.readLine

`def (self)`


Reads the next line from the file, and returns it as a string.
Data is read until a `'\n'` character is read or if the end of
file is detected.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.readLines

`def (self)`


Returns an iterator on each remaining lines of the file.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.readUInt8

`def (self)`


Reads the next byte from the file, and returns it as a [[uint8|mint.inttypes#uint8]].

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.readWord

`def (self)`


Reads a word from the file, and returns it as a string. Words are
separated by whitespace (i.e., all characters for which [[isSpace|mint.string#isSpace]]
returns `true` ).

Leading whitespace are skipped.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.remove

`def (self)`


Removes the file currently specified by this object.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.rename

`def (self, name)`


Renames the file currently specified by this object to `name` .

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.seek

`def (self, pos)`


Sets the position that data is written to or read from to `pos` .

If `pos` is in the range `0...self.size()` , the position is moved
relatively from the begin of the file.

If `pos` is in the range `-1..-self.size()` , the position is moved
relatively from the end of the file.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.setCodec

`def (self, codec)`


Sets the codec for this file to `codec` . The codec is used for decoding
any data that is read from the file, and for encoding any data that
is written. By default, UTF-8 is used. This default behaviour can be
re enabled by setting a `null` codec.


## System.File.size

`def (const self)`


Returns the file size in bytes. If the file does not exist or cannot
be fetched, `0` is returned.


## System.File.suffix

`def (const self)`


Returns the suffix (extension) of the file.


## System.File.symlinkTarget

`def (const self)`


Returns the absolute path to the file or directory a symbolic link
points to, or the object's path if it is not a symbolic link.


## System.File.tell

`def (const self)`


Returns the position that data is written to or read from.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.File.write

`def (self, data)`


Writes the content of `data` to the file. Returns the number of bytes
that were actually written. The content of data is converted to string
using the codec set by [[System.File.setCodec|system.file#SystemFilesetCodec]] or to an UTF-8 string by
default.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.open

`def (path, mode = 'r')`


Creates a new [[System.File|system.file#SystemFile]] to represent the file with the specified `path` .
The file is then opened with the given `mode` . Returns the file on success;
otherwise returns `null` .


