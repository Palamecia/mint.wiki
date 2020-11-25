# Module

`load system.file`



# Packages

* [[System|Package System]]

# Enums

## System.File.Permission



| Constant | Value | Description |
|----------|-------|-------------|
| [exec_group](#System.File.Permission.exec_group) | `0x0010` |  |
| [exec_owner](#System.File.Permission.exec_owner) | `0x1000` |  |
| [read_group](#System.File.Permission.read_group) | `0x0040` |  |
| [read_owner](#System.File.Permission.read_owner) | `0x4000` |  |
| [write_other](#System.File.Permission.write_other) | `0x0002` |  |
| [write_user](#System.File.Permission.write_user) | `0x0200` |  |


# Classes

## System.File



| Modifiers | Member |
|-----------|--------|
|  | [<<](#System.File.<<) |
|  | [>>](#System.File.>>) |
|  | [Permission](#System.File.Permission) |
|  | [absolutePath](#System.File.absolutePath) |
|  | [atEnd](#System.File.atEnd) |
|  | [baseName](#System.File.baseName) |
|  | [birthTime](#System.File.birthTime) |
|  | [close](#System.File.close) |
|  | [completeBaseName](#System.File.completeBaseName) |
|  | [completeSuffix](#System.File.completeSuffix) |
|  | [copy](#System.File.copy) |
|  | [delete](#System.File.delete) |
|  | [exists](#System.File.exists) |
|  | [flush](#System.File.flush) |
| `-` `@`  | [g_lib](#System.File.g_lib) |
|  | [getCodec](#System.File.getCodec) |
|  | [getDescriptor](#System.File.getDescriptor) |
|  | [getDirectory](#System.File.getDirectory) |
|  | [getGroup](#System.File.getGroup) |
|  | [getGroupId](#System.File.getGroupId) |
|  | [getName](#System.File.getName) |
|  | [getOwner](#System.File.getOwner) |
|  | [getOwnerId](#System.File.getOwnerId) |
|  | [getPath](#System.File.getPath) |
|  | [isAbsolute](#System.File.isAbsolute) |
|  | [isBundle](#System.File.isBundle) |
|  | [isDirectory](#System.File.isDirectory) |
|  | [isExecutable](#System.File.isExecutable) |
|  | [isFile](#System.File.isFile) |
|  | [isHidden](#System.File.isHidden) |
|  | [isOpen](#System.File.isOpen) |
|  | [isReadable](#System.File.isReadable) |
|  | [isRelative](#System.File.isRelative) |
|  | [isRoot](#System.File.isRoot) |
|  | [isSymlink](#System.File.isSymlink) |
|  | [isWritable](#System.File.isWritable) |
|  | [lastModified](#System.File.lastModified) |
|  | [lastRead](#System.File.lastRead) |
|  | [link](#System.File.link) |
|  | [makeAbsolute](#System.File.makeAbsolute) |
|  | [new](#System.File.new) |
|  | [open](#System.File.open) |
| `-`  | [path](#System.File.path) |
|  | [permission](#System.File.permission) |
|  | [read](#System.File.read) |
|  | [readByte](#System.File.readByte) |
|  | [readChar](#System.File.readChar) |
|  | [readLine](#System.File.readLine) |
|  | [readLines](#System.File.readLines) |
|  | [readWord](#System.File.readWord) |
|  | [remove](#System.File.remove) |
|  | [rename](#System.File.rename) |
|  | [setCodec](#System.File.setCodec) |
|  | [size](#System.File.size) |
|  | [suffix](#System.File.suffix) |
|  | [symlinkTarget](#System.File.symlinkTarget) |
|  | [write](#System.File.write) |


# Functions

* [System.open](#System.open)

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



