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
| [exec_group](#SystemFilePermissionexec_group) | `0x0010` | The file is executable by the group. |
| [exec_other](#SystemFilePermissionexec_other) | `0x0001` | The file is executable by anyone. |
| [exec_owner](#SystemFilePermissionexec_owner) | `0x1000` | The file is executable by the owner of the file. |
| [exec_user](#SystemFilePermissionexec_user) | `0x0100` | The file is executable by the user. |
| [read_group](#SystemFilePermissionread_group) | `0x0040` | The file is readable by the group. |
| [read_other](#SystemFilePermissionread_other) | `0x0004` | The file is readable by anyone. |
| [read_owner](#SystemFilePermissionread_owner) | `0x4000` | The file is readable by the owner of the file. |
| [read_user](#SystemFilePermissionread_user) | `0x0400` | The file is readable by the user. |
| [write_group](#SystemFilePermissionwrite_group) | `0x0020` | The file is writable by the group. |
| [write_other](#SystemFilePermissionwrite_other) | `0x0002` | The file is writable by anyone. |
| [write_owner](#SystemFilePermissionwrite_owner) | `0x2000` | The file is writable by the owner of the file. |
| [write_user](#SystemFilePermissionwrite_user) | `0x0200` | The file is writable by the user. |


# Classes

## System.File


This class provides informations about a file in the file system like path,
size, rights, ...
It also provides an interface to read or write data from/to the file.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [<<](#SystemFile-1) |  |
| `+`  | [>>](#SystemFile-2) |  |
| `+` `enum` | [Permission](#SystemFilePermission) | This enum is used by the System.File.permission function to report the permis... |
| `+`  | [absolutePath](#SystemFileabsolutePath) | Returns an absolute path including the file name.  |
| `+`  | [atEnd](#SystemFileatEnd) | Returns `true` if the end of the file has been reached; otherwise returns `f`... |
| `+`  | [baseName](#SystemFilebaseName) | Returns the base name of the file without the path.  |
| `+`  | [birthTime](#SystemFilebirthTime) | Returns the date when the file was created / born.  |
| `+`  | [close](#SystemFileclose) | Flushes buffered modifications and closes the file.  |
| `-`  | [codec](#SystemFilecodec) |  |
| `+`  | [completeBaseName](#SystemFilecompleteBaseName) | Returns the base name of the file without the path including each parts after... |
| `+`  | [completeSuffix](#SystemFilecompleteSuffix) | Returns the suffix (extension) of the file including each parts after a `.` (... |
| `+`  | [copy](#SystemFilecopy) | Creates a copy named `target` of the the file currently specified by this obj... |
| `+`  | [delete](#SystemFiledelete) | Destroy the instance and close the file descriptor if it is open.  |
| `+`  | [exists](#SystemFileexists) | Returns `true` if the file exists; otherwise returns `false` .  |
| `+`  | [flush](#SystemFileflush) |  |
| `-` `@`  | [g_lib](#SystemFileg_lib) |  |
| `+`  | [getCodec](#SystemFilegetCodec) |  |
| `+`  | [getDescriptor](#SystemFilegetDescriptor) | Returns the file descriptor openned by this object.  |
| `+`  | [getDirectory](#SystemFilegetDirectory) | Returns the path of the object's parent directory as a System.Directory object.  |
| `+`  | [getGroup](#SystemFilegetGroup) | Returns the group of the file. On systems where files do not have groups, or ... |
| `+`  | [getGroupId](#SystemFilegetGroupId) | Returns the id of the group the file belongs to.  |
| `+`  | [getName](#SystemFilegetName) | Returns the name of the file, excluding the path.  |
| `+`  | [getOwner](#SystemFilegetOwner) | Returns the owner of the file. On systems where files do not have owners, or ... |
| `+`  | [getOwnerId](#SystemFilegetOwnerId) | Returns the id of the owner of the file.  |
| `+`  | [getPath](#SystemFilegetPath) | Returns the file name, including the path (which may be absolute or relative).  |
| `+`  | [isAbsolute](#SystemFileisAbsolute) | Returns `true` if the file path is absolute, otherwise returns `false` (i.e. ... |
| `+`  | [isBundle](#SystemFileisBundle) | Returns `true` if this object points to a bundle or to a symbolic link to a b... |
| `+`  | [isDirectory](#SystemFileisDirectory) | Returns `true` if this object points to a directory or to a symbolic link to ... |
| `+`  | [isExecutable](#SystemFileisExecutable) | Returns `true` if the file is executable; otherwise returns `false` .  |
| `+`  | [isFile](#SystemFileisFile) | Returns `true` if this object points to a regular file or to a symbolic link ... |
| `+`  | [isHidden](#SystemFileisHidden) | Returns `true` if this is a hidden file; otherwise returns `false` .  |
| `+`  | [isOpen](#SystemFileisOpen) | Returns `true` if the file is open; otherwise returns `false` .  |
| `+`  | [isReadable](#SystemFileisReadable) | Returns `true` if the user can read the file; otherwise returns `false` .  |
| `+`  | [isRelative](#SystemFileisRelative) | Returns `true` if the file path is relative, otherwise returns `false` (i.e. ... |
| `+`  | [isRoot](#SystemFileisRoot) | Returns `true` if the object points to a directory or to a symbolic link to a... |
| `+`  | [isSymlink](#SystemFileisSymlink) | Returns `true` if this object points to a symbolic link; otherwise returns ``... |
| `+`  | [isWritable](#SystemFileisWritable) | Returns `true` if the user can write to the file; otherwise returns `false` .  |
| `+`  | [lastModified](#SystemFilelastModified) | Returns the date when the file was last modified.  |
| `+`  | [lastRead](#SystemFilelastRead) | Returns the date when the file was last read (accessed).  |
| `+`  | [link](#SystemFilelink) | Creates a link named `target` that points to the file currently specified by ... |
| `+`  | [makeAbsolute](#SystemFilemakeAbsolute) | Converts the file's path to an absolute path if it is not already in that form.  |
| `+`  | [new](#SystemFilenew) | Creates a new instance pointing to the file specified by the given `path` .  |
| `-`  | [obj](#SystemFileobj) |  |
| `+`  | [open](#SystemFileopen) | Opens the file using `mode` , returning `true` if successful; otherwise `fal`... |
| `-`  | [path](#SystemFilepath) |  |
| `+`  | [permission](#SystemFilepermission) | Tests for file permissions. The permissions argument can be several flags of ... |
| `+`  | [read](#SystemFileread) |  |
| `+`  | [readChar](#SystemFilereadChar) |  |
| `+`  | [readDataStream](#SystemFilereadDataStream) |  |
| `+`  | [readLine](#SystemFilereadLine) |  |
| `+`  | [readLines](#SystemFilereadLines) |  |
| `+`  | [readUInt8](#SystemFilereadUInt8) |  |
| `+`  | [readWord](#SystemFilereadWord) |  |
| `+`  | [remove](#SystemFileremove) | Removes the file currently specified by this object. Returns `true` if succes... |
| `+`  | [rename](#SystemFilerename) | Renames the file currently specified by this object to `name` . Returns `tru`... |
| `+`  | [setCodec](#SystemFilesetCodec) |  |
| `+`  | [size](#SystemFilesize) | Returns the file size in bytes. If the file does not exist or cannot be fetch... |
| `+`  | [suffix](#SystemFilesuffix) | Returns the suffix (extension) of the file.  |
| `+`  | [symlinkTarget](#SystemFilesymlinkTarget) | Returns the absolute path to the file or directory a symbolic link points to,... |
| `+`  | [write](#SystemFilewrite) |  |


# Functions

* [System.open](#Systemopen)

# Descriptions

## System.File.<<

`def (self, data)`



## System.File.>>

`def (self, data)`



## System.File.Permission.exec_group

`0x0010`

The file is executable by the group.

## System.File.Permission.exec_other

`0x0001`

The file is executable by anyone.

## System.File.Permission.exec_owner

`0x1000`

The file is executable by the owner of the file.

## System.File.Permission.exec_user

`0x0100`

The file is executable by the user.

## System.File.Permission.read_group

`0x0040`

The file is readable by the group.

## System.File.Permission.read_other

`0x0004`

The file is readable by anyone.

## System.File.Permission.read_owner

`0x4000`

The file is readable by the owner of the file.

## System.File.Permission.read_user

`0x0400`

The file is readable by the user.

## System.File.Permission.write_group

`0x0020`

The file is writable by the group.

## System.File.Permission.write_other

`0x0002`

The file is writable by anyone.

## System.File.Permission.write_owner

`0x2000`

The file is writable by the owner of the file.

## System.File.Permission.write_user

`0x0200`

The file is writable by the user.

## System.File.absolutePath

`def (self)`


Returns an absolute path including the file name.


## System.File.atEnd

`def (self)`


Returns `true` if the end of the file has been reached; otherwise returns `false` .


## System.File.baseName

`def (self)`


Returns the base name of the file without the path.


## System.File.birthTime

`def (self)`


Returns the date when the file was created / born.


## System.File.close

`def (self)`


Flushes buffered modifications and closes the file.


## System.File.codec

`null`



## System.File.completeBaseName

`def (self)`


Returns the base name of the file without the path including each parts
after a `.` (dot) character before the last suffix.


## System.File.completeSuffix

`def (self)`


Returns the suffix (extension) of the file including each parts
after a `.` (dot) character after the base name.


## System.File.copy

`def (self, target)`


Creates a copy named `target` of the the file currently specified by
this object.
Returns `true` if successful; otherwise returns `false` .


## System.File.delete

`def (self)`


Destroy the instance and close the file descriptor if it is open.


## System.File.exists

`def (self)`


Returns `true` if the file exists; otherwise returns `false` .


## System.File.flush

`def (self)`



## System.File.g_lib

`lib ('libmint-system')`



## System.File.getCodec

`def (self)`



## System.File.getDescriptor

`def (self)`


Returns the file descriptor openned by this object.


## System.File.getDirectory

`def (self)`


Returns the path of the object's parent directory as a [[System.Directory|system.directory#SystemDirectory]]
object.


## System.File.getGroup

`def (self)`


Returns the group of the file. On systems where files do not have groups,
or if an error occurs, an empty string is returned.


## System.File.getGroupId

`def (self)`


Returns the id of the group the file belongs to.


## System.File.getName

`def (self)`


Returns the name of the file, excluding the path.


## System.File.getOwner

`def (self)`


Returns the owner of the file. On systems where files do not have owners,
or if an error occurs, an empty string is returned.


## System.File.getOwnerId

`def (self)`


Returns the id of the owner of the file.


## System.File.getPath

`def (self)`


Returns the file name, including the path (which may be absolute or relative).


## System.File.isAbsolute

`def (self)`


Returns `true` if the file path is absolute, otherwise returns `false` (i.e. the path is relative).


## System.File.isBundle

`def (self)`


Returns `true` if this object points to a bundle or to a symbolic link
to a bundle on macOS and iOS; otherwise returns `false` .


## System.File.isDirectory

`def (self)`


Returns `true` if this object points to a directory or to a symbolic
link to a directory; otherwise returns `false` .


## System.File.isExecutable

`def (self)`


Returns `true` if the file is executable; otherwise returns `false` .


## System.File.isFile

`def (self)`


Returns `true` if this object points to a regular file or to a symbolic
link to a regular file. Returns `false` if the object points to something
which isn't a file, such as a directory.


## System.File.isHidden

`def (self)`


Returns `true` if this is a hidden file; otherwise returns `false` .


## System.File.isOpen

`def (self)`


Returns `true` if the file is open; otherwise returns `false` .


## System.File.isReadable

`def (self)`


Returns `true` if the user can read the file; otherwise returns `false` .


## System.File.isRelative

`def (self)`


Returns `true` if the file path is relative, otherwise returns `false` (i.e. the path is absolute).


## System.File.isRoot

`def (self)`


Returns `true` if the object points to a directory or to a symbolic link
to a directory which is the root directory; otherwise returns `false` .


## System.File.isSymlink

`def (self)`


Returns `true` if this object points to a symbolic link; otherwise returns `false` .


## System.File.isWritable

`def (self)`


Returns `true` if the user can write to the file; otherwise returns `false` .


## System.File.lastModified

`def (self)`


Returns the date when the file was last modified.


## System.File.lastRead

`def (self)`


Returns the date when the file was last read (accessed).


## System.File.link

`def (self, target)`


Creates a link named `target` that points to the file currently specified
by this object.
Returns `true` if successful; otherwise returns `false` .


## System.File.makeAbsolute

`def (self)`


Converts the file's path to an absolute path if it is not already in that form.


## System.File.new

`def (self, path)`


Creates a new instance pointing to the file specified by the given `path` .


## System.File.obj

`null`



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


## System.File.path

`''`



## System.File.permission

`def (self, permissions)`


Tests for file permissions. The permissions argument can be several
flags of type [[System.File.Permission|system.file#SystemFilePermission]] OR-ed together to check for
permission combinations.


## System.File.read

`def (self)`



## System.File.readChar

`def (self)`



## System.File.readDataStream

`def (self)`



## System.File.readLine

`def (self)`



## System.File.readLines

`def (self)`



## System.File.readUInt8

`def (self)`



## System.File.readWord

`def (self)`



## System.File.remove

`def (self)`


Removes the file currently specified by this object.
Returns `true` if successful; otherwise returns `false` .


## System.File.rename

`def (self, name)`


Renames the file currently specified by this object to `name` .
Returns `true` if successful; otherwise returns `false` .


## System.File.setCodec

`def (self, codec)`



## System.File.size

`def (self)`


Returns the file size in bytes. If the file does not exist or cannot
be fetched, `0` is returned.


## System.File.suffix

`def (self)`


Returns the suffix (extension) of the file.


## System.File.symlinkTarget

`def (self)`


Returns the absolute path to the file or directory a symbolic link
points to, or the object's path if it is not a symbolic link.


## System.File.write

`def (self, data)`



## System.open

`def (path, mode = 'r')`


Creates a new [[System.File|system.file#SystemFile]] to represent the file with the specified `path` .
The file is then opened with the given `mode` . Returns the file on success;
otherwise returns `null` .


