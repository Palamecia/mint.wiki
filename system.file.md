# Module

`load system.file`



# Packages

* [[System|Package System]]

# Enums

## System.File.Permission



| Constant | Value | Description |
|----------|-------|-------------|
| [exec_group](#SystemFilePermissionexec_group) | `0x0010` |  |
| [exec_owner](#SystemFilePermissionexec_owner) | `0x1000` |  |
| [read_group](#SystemFilePermissionread_group) | `0x0040` |  |
| [read_owner](#SystemFilePermissionread_owner) | `0x4000` |  |
| [write_other](#SystemFilePermissionwrite_other) | `0x0002` |  |
| [write_user](#SystemFilePermissionwrite_user) | `0x0200` |  |


# Classes

## System.File



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [<<](#SystemFile-1) |  |
| `+`  | [>>](#SystemFile-2) |  |
| `+`  | [Permission](#SystemFilePermission) |  |
| `+`  | [absolutePath](#SystemFileabsolutePath) |  |
| `+`  | [atEnd](#SystemFileatEnd) |  |
| `+`  | [baseName](#SystemFilebaseName) |  |
| `+`  | [birthTime](#SystemFilebirthTime) |  |
| `+`  | [close](#SystemFileclose) |  |
| `+`  | [completeBaseName](#SystemFilecompleteBaseName) |  |
| `+`  | [completeSuffix](#SystemFilecompleteSuffix) |  |
| `+`  | [copy](#SystemFilecopy) |  |
| `+`  | [delete](#SystemFiledelete) |  |
| `+`  | [exists](#SystemFileexists) |  |
| `+`  | [flush](#SystemFileflush) |  |
| `-` `@`  | [g_lib](#SystemFileg_lib) |  |
| `+`  | [getCodec](#SystemFilegetCodec) |  |
| `+`  | [getDescriptor](#SystemFilegetDescriptor) |  |
| `+`  | [getDirectory](#SystemFilegetDirectory) |  |
| `+`  | [getGroup](#SystemFilegetGroup) |  |
| `+`  | [getGroupId](#SystemFilegetGroupId) |  |
| `+`  | [getName](#SystemFilegetName) |  |
| `+`  | [getOwner](#SystemFilegetOwner) |  |
| `+`  | [getOwnerId](#SystemFilegetOwnerId) |  |
| `+`  | [getPath](#SystemFilegetPath) |  |
| `+`  | [isAbsolute](#SystemFileisAbsolute) |  |
| `+`  | [isBundle](#SystemFileisBundle) |  |
| `+`  | [isDirectory](#SystemFileisDirectory) |  |
| `+`  | [isExecutable](#SystemFileisExecutable) |  |
| `+`  | [isFile](#SystemFileisFile) |  |
| `+`  | [isHidden](#SystemFileisHidden) |  |
| `+`  | [isOpen](#SystemFileisOpen) |  |
| `+`  | [isReadable](#SystemFileisReadable) |  |
| `+`  | [isRelative](#SystemFileisRelative) |  |
| `+`  | [isRoot](#SystemFileisRoot) |  |
| `+`  | [isSymlink](#SystemFileisSymlink) |  |
| `+`  | [isWritable](#SystemFileisWritable) |  |
| `+`  | [lastModified](#SystemFilelastModified) |  |
| `+`  | [lastRead](#SystemFilelastRead) |  |
| `+`  | [link](#SystemFilelink) |  |
| `+`  | [makeAbsolute](#SystemFilemakeAbsolute) |  |
| `+`  | [new](#SystemFilenew) |  |
| `+`  | [open](#SystemFileopen) |  |
| `-`  | [path](#SystemFilepath) |  |
| `+`  | [permission](#SystemFilepermission) |  |
| `+`  | [read](#SystemFileread) |  |
| `+`  | [readByte](#SystemFilereadByte) |  |
| `+`  | [readChar](#SystemFilereadChar) |  |
| `+`  | [readLine](#SystemFilereadLine) |  |
| `+`  | [readLines](#SystemFilereadLines) |  |
| `+`  | [readWord](#SystemFilereadWord) |  |
| `+`  | [remove](#SystemFileremove) |  |
| `+`  | [rename](#SystemFilerename) |  |
| `+`  | [setCodec](#SystemFilesetCodec) |  |
| `+`  | [size](#SystemFilesize) |  |
| `+`  | [suffix](#SystemFilesuffix) |  |
| `+`  | [symlinkTarget](#SystemFilesymlinkTarget) |  |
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



## System.File.Permission.exec_owner

`0x1000`



## System.File.Permission.read_group

`0x0040`



## System.File.Permission.read_owner

`0x4000`



## System.File.Permission.write_other

`0x0002`



## System.File.Permission.write_user

`0x0200`



## System.File.absolutePath

`def (self)`



## System.File.atEnd

`def (self)`



## System.File.baseName

`def (self)`



## System.File.birthTime

`def (self)`



## System.File.close

`def (self)`



## System.File.completeBaseName

`def (self)`



## System.File.completeSuffix

`def (self)`



## System.File.copy

`def (self, target)`



## System.File.delete

`def (self)`



## System.File.exists

`def (self)`



## System.File.flush

`def (self)`



## System.File.g_lib

`lib ('libmint-system')`



## System.File.getCodec

`def (self)`



## System.File.getDescriptor

`def (self)`



## System.File.getDirectory

`def (self)`



## System.File.getGroup

`def (self)`



## System.File.getGroupId

`def (self)`



## System.File.getName

`def (self)`



## System.File.getOwner

`def (self)`



## System.File.getOwnerId

`def (self)`



## System.File.getPath

`def (self)`



## System.File.isAbsolute

`def (self)`



## System.File.isBundle

`def (self)`



## System.File.isDirectory

`def (self)`



## System.File.isExecutable

`def (self)`



## System.File.isFile

`def (self)`



## System.File.isHidden

`def (self)`



## System.File.isOpen

`def (self)`



## System.File.isReadable

`def (self)`



## System.File.isRelative

`def (self)`



## System.File.isRoot

`def (self)`



## System.File.isSymlink

`def (self)`



## System.File.isWritable

`def (self)`



## System.File.lastModified

`def (self)`



## System.File.lastRead

`def (self)`



## System.File.link

`def (self, target)`



## System.File.makeAbsolute

`def (self)`



## System.File.new

`def (self, path)`



## System.File.open

`def (self, mode = 'r')`



## System.File.path

`''`



## System.File.permission

`def (self, permissions)`



## System.File.read

`def (self)`



## System.File.readByte

`def (self)`



## System.File.readChar

`def (self)`



## System.File.readLine

`def (self)`



## System.File.readLines

`def (self)`



## System.File.readWord

`def (self)`



## System.File.remove

`def (self)`



## System.File.rename

`def (self, name)`



## System.File.setCodec

`def (self, codec)`



## System.File.size

`def (self)`



## System.File.suffix

`def (self)`



## System.File.symlinkTarget

`def (self)`



## System.File.write

`def (self, data)`



## System.open

`def (path, mode = 'r')`



