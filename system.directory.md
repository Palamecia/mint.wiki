# Module `system.directory`

## Description

`load system.directory`

This module provides the [System.Directory](system.directory#SystemDirectory) class which allow interactions
with the filesystem for one specific directory or for navigation over the
filesystem.

## Packages

* [[System|Package System]]

## Classes

### System.Directory

This class is used to manipulate path names, access information regarding
paths and files, and manipulate the underlying file system.

The "/" character is used as a universal directory separator in the same
way that "/" is used as a path separator in URLs. If you always use "/"
as a directory separator, this class will translate your paths to conform
to the underlying operating system.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [/](#SystemDirectory-1) | Returns an instance of `System.Directory.System.Directory` that point to the su... |
| `const`  | [cd](#SystemDirectorycd) | Changes directory to `dir_name`. Raises `System.Directory.Exception.SystemError` ... |
| `const`  | [cdUp](#SystemDirectorycdUp) | Changes directory by moving one directory up from the current directory. Raises ``... |
| `const`  | [contains](#SystemDirectorycontains) | Returns `true` if the file or directory called `fileName` exists; otherwise returns ``... |
| `@` `const`  | [current](#SystemDirectorycurrent) | Returns the application's current directory.  |
| `const`  | [exists](#SystemDirectoryexists) | Returns `true` if the directory exists; otherwise returns `false`. Raises `System.`... |
| `const`  | [getAbsoluteFilePath](#SystemDirectorygetAbsoluteFilePath) | Returns the path of the file identified by `fileName` under the directory as an... |
| `const`  | [getAbsolutePath](#SystemDirectorygetAbsolutePath) | Returns the directory path as an absolute path. Raises `System.Directory.Excep`... |
| `const`  | [getCanonicalFilePath](#SystemDirectorygetCanonicalFilePath) | Returns the path of the file identified by `fileName` under the directory as a ... |
| `const`  | [getCanonicalPath](#SystemDirectorygetCanonicalPath) | Returns the directory path as a canonical path. Raises `System.Directory.Excep`... |
| `const`  | [getFile](#SystemDirectorygetFile) | Returns the file identified by `fileName` under the directory as an instance of ``... |
| `const`  | [getFilePath](#SystemDirectorygetFilePath) | Returns the path of the file identified by `fileName` under the directory.  |
| `const`  | [getName](#SystemDirectorygetName) | Returns the name of the directory, excluding the path.  |
| `const`  | [getPath](#SystemDirectorygetPath) | Returns the directory path.  |
| `const`  | [getRelativeFilePath](#SystemDirectorygetRelativeFilePath) | Returns the path of the file identified by `fileName` as a path relative to the... |
| `@` `const`  | [home](#SystemDirectoryhome) | Returns the user's home directory.  |
| `const`  | [isAbsolute](#SystemDirectoryisAbsolute) | Returns `true` if the directory's path is absolute; otherwise returns `false`. Ra... |
| `const`  | [isCanonical](#SystemDirectoryisCanonical) | Returns `true` if the directory's path is canonical; otherwise returns `false`. R... |
| `const`  | [isReadable](#SystemDirectoryisReadable) | Returns `true` if the directory is readable and we can open files by name; othe... |
| `const`  | [isRelative](#SystemDirectoryisRelative) | Returns `true` if the directory path is relative; otherwise returns `false`. (Und... |
| `const`  | [isRoot](#SystemDirectoryisRoot) | Returns `true` if the directory is the root directory; otherwise returns `false`. ... |
| `const`  | [isSubPath](#SystemDirectoryisSubPath) | Returns `true` if the path identified by `path` is a sub path of `self`; otherwise ... |
| `const`  | [list](#SystemDirectorylist) | Returns an iterator on each file and directory name contained in this directo... |
| `const`  | [makeAbsolute](#SystemDirectorymakeAbsolute) | Converts the directory path to an absolute path. If it is already absolute no... |
| `const`  | [makeCanonical](#SystemDirectorymakeCanonical) | Converts the directory path to a canonical path. If it is already canonical n... |
| `const`  | [mkdir](#SystemDirectorymkdir) | Creates a sub-directory called `path` with default permissions. Raises `System.D`... |
| `const`  | [mkpath](#SystemDirectorymkpath) | Creates the directory path `path` under this directory. The function will creat... |
| `const`  | [new](#SystemDirectorynew) | Creates a new instance pointing to the directory specified by the given `path`.... |
| `const`  | [remove](#SystemDirectoryremove) | Removes the file or directory `fileName`. If `fileName` identify a directory, all... |
| `const`  | [rename](#SystemDirectoryrename) | Renames a file or directory from `oldFileName` to `newFileName`. Raises `System.Di`... |
| `const`  | [rmdir](#SystemDirectoryrmdir) | Removes the directory specified by `path`. The directory must be empty to succeed.... |
| `const`  | [rmpath](#SystemDirectoryrmpath) | Removes the directory path `path`. The function will remove all parent director... |
| `@` `const`  | [root](#SystemDirectoryroot) | Returns the root directory.  |
| `@` `const`  | [setCurrent](#SystemDirectorysetCurrent) | Sets the application's current working directory to `path`. Raises `System.Direc`... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [g_lib](#SystemDirectoryg_lib) | Global library handle.  |
| `final`  | [path](#SystemDirectorypath) | Internal directory path.  |



## Constants

* [System.Dir](#SystemDir)

## Functions

* [toDirectory](#toDirectory)

## Descriptions

### System.Dir

`System.Directory`

Shortcut alias for [System.Directory](system.directory#SystemDirectory).

### System.Directory./

`def (self, path)`

Returns an instance of [System.Directory](system.directory#SystemDirectory) that point to the
sub-directory identified by `path`.

### System.Directory.cd

`def (self, dir_name)`

Changes directory to `dir_name`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.cdUp

`def (self)`

Changes directory by moving one directory up from the current
directory.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.contains

`def (const self, fileName)`

Returns `true` if the file or directory called `fileName` exists;
otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.current

`def ()`

Returns the application's current directory.

### System.Directory.exists

`def (const self)`

Returns `true` if the directory exists; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.g_lib

`lib ('libmint-system')`

Global library handle.

### System.Directory.getAbsoluteFilePath

`def (const self, fileName)`

Returns the path of the file identified by `fileName` under the
directory as an absolute path.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.getAbsolutePath

`def (const self)`

Returns the directory path as an absolute path.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.getCanonicalFilePath

`def (const self, fileName)`

Returns the path of the file identified by `fileName` under the
directory as a canonical path.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.getCanonicalPath

`def (const self)`

Returns the directory path as a canonical path.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.getFile

`def (const self, fileName)`

Returns the file identified by `fileName` under the directory as an
instance of [System.File](system.file#SystemFile).

### System.Directory.getFilePath

`def (const self, fileName)`

Returns the path of the file identified by `fileName` under the
directory.

### System.Directory.getName

`def (const self)`

Returns the name of the directory, excluding the path.

### System.Directory.getPath

`def (const self)`

Returns the directory path.

### System.Directory.getRelativeFilePath

`def (const self, fileName)`

Returns the path of the file identified by `fileName` as a path
relative to the directory.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.home

`def ()`

Returns the user's home directory.

### System.Directory.isAbsolute

`def (const self)`

Returns `true` if the directory's path is absolute; otherwise returns
`false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.isCanonical

`def (const self)`

Returns `true` if the directory's path is canonical; otherwise returns
`false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.isReadable

`def (const self)`

Returns `true` if the directory is readable and we can open files by
name; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.isRelative

`def (const self)`

Returns `true` if the directory path is relative; otherwise returns
`false`. (Under Unix a path is relative if it does not start with a
"/").

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.isRoot

`def (const self)`

Returns `true` if the directory is the root directory; otherwise returns
`false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.isSubPath

`def (const self, path)`

Returns `true` if the path identified by `path` is a sub path of `self`;
otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.list

`def (const self, filter = none)`

Returns an iterator on each file and directory name contained in this
directory. If `filter` is given and is a valid regex, the returned
iterator is pre-filtered to provide only name that match the pattern.

The results of this method can be used with the [System.Directory.getFile](system.directory#SystemDirectorygetFile)
method to get extra informations.

```mn
dir = System.Directory(path)

for entry in dir.list() {
    file = dir.getFile(entry)
    if file.isDirectory() {
        // handle directories
    } else {
        // handle files
    }
}
```

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.makeAbsolute

`def (self)`

Converts the directory path to an absolute path. If it is already
absolute nothing happens.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.makeCanonical

`def (self)`

Converts the directory path to a canonical path. If it is already
canonical nothing happens.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.mkdir

`def (const self, path)`

Creates a sub-directory called `path` with default permissions.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.mkpath

`def (const self, path)`

Creates the directory path `path` under this directory. The function
will create all parent directories necessary to create the directory.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

`def (const self)`

Creates the directory path of this object. The function will create
all parent directories necessary to create the directory.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.new

`def (self, path = '.')`

Creates a new instance pointing to the directory specified by the
given `path`. The parameter is used as a string to get the target directory path.

### System.Directory.path

`''`

Internal directory path.

### System.Directory.remove

`def (self, fileName)`

Removes the file or directory `fileName`. If `fileName` identify
a directory, all its content is removed recursively.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.rename

`def (self, oldFileName, newFileName)`

Renames a file or directory from `oldFileName` to `newFileName`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.rmdir

`def (const self, path)`

Removes the directory specified by `path`. The directory must be empty
to succeed.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

`def (const self)`

Removes this directory. The directory must be empty to succeed.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.rmpath

`def (const self, path)`

Removes the directory path `path`. The function will remove all parent
directories in `path`, provided that they are empty. This is the opposite
of [System.Directory.mkpath](system.directory#SystemDirectorymkpath).

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

`def (const self)`

Removes this directory path. The function will remove all parent
directories in this path, provided that they are empty. This is the
opposite of [System.Directory.mkpath](system.directory#SystemDirectorymkpath).

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Directory.root

`def ()`

Returns the root directory.

### System.Directory.setCurrent

`def (path)`

Sets the application's current working directory to `path`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### toDirectory

`def (self)`

Converts `self` to [System.Directory](system.directory#SystemDirectory). If `value` is already a [System.Directory](system.directory#SystemDirectory), the object is returned; otherwise,
if it provides a `toDirectory` method, the result of the method call is returned; otherwise, a new object is created.

