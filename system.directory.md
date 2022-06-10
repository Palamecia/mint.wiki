# Module

`load system.directory`


This module provides the [[System.Directory|system.directory#SystemDirectory]] class which allow interactions
with the filesystem for one specific directory or for navigation over the
filesystem.


# Packages

* [[System|Package System]]

# Classes

## System.Directory


This class is used to manipulate path names, access information regarding
paths and files, and manipulate the underling file system.

The "/" character is used as a universal directory separator in the same
way that "/" is used as a path separator in URLs. If you always use "/"
as a directory separator, this class will translate your paths to conform
to the underling operating system.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [/](#SystemDirectory-1) | Returns an instance of System.Directory that point to the sub-directory ident... |
| `+` `const`  | [absoluteFilePath](#SystemDirectoryabsoluteFilePath) | Returns the path of the file identified by `file_name` under the directory as... |
| `+` `const`  | [absolutePath](#SystemDirectoryabsolutePath) | Returns the directory path as an absolute path.  |
| `+` `const`  | [cd](#SystemDirectorycd) | Changes directory to `dir_name` . An instance of SystemError is raised on err... |
| `+` `const`  | [cdUp](#SystemDirectorycdUp) | Changes directory by moving one directory up from the current directory. An i... |
| `+` `const`  | [contains](#SystemDirectorycontains) | Returns `true` if the file or directory called `file_name` exists; otherwise ... |
| `+` `@` `const`  | [current](#SystemDirectorycurrent) | Returns the application's current directory.  |
| `+` `const`  | [exists](#SystemDirectoryexists) | Returns `true` if the directory exists; otherwise returns `false` .  |
| `+` `const`  | [filePath](#SystemDirectoryfilePath) | Returns the path of the file identified by `file_name` under the directory.  |
| `-` `@`  | [g_lib](#SystemDirectoryg_lib) | Global library handle. |
| `+` `const`  | [getFile](#SystemDirectorygetFile) | Returns the file identified by `file_name` under the directory as an instance... |
| `+` `const`  | [getName](#SystemDirectorygetName) | Returns the name of the directory, excluding the path.  |
| `+` `const`  | [getPath](#SystemDirectorygetPath) | Returns the directory path.  |
| `+` `@` `const`  | [home](#SystemDirectoryhome) | Returns the user's home directory.  |
| `+` `const`  | [isAbsolute](#SystemDirectoryisAbsolute) | Returns `true` if the directory's path is absolute; otherwise returns `false` .  |
| `+` `const`  | [isReadable](#SystemDirectoryisReadable) | Returns `true` if the directory is readable and we can open files by name; ot... |
| `+` `const`  | [isRelative](#SystemDirectoryisRelative) | Returns `true` if the directory path is relative; otherwise returns `false` .... |
| `+` `const`  | [isRoot](#SystemDirectoryisRoot) | Returns `true` if the directory is the root directory; otherwise returns `fa`... |
| `+` `const`  | [list](#SystemDirectorylist) | Returns an iterator on each file and directory name contained in this directo... |
| `+` `const`  | [makeAbsolute](#SystemDirectorymakeAbsolute) | Converts the directory path to an absolute path. If it is already absolute no... |
| `+` `const`  | [mkdir](#SystemDirectorymkdir) | Creates a sub-directory called `path` with default permissions. An instance o... |
| `+` `const`  | [mkpath](#SystemDirectorymkpath) | Creates the directory path `path` under this directory. The function will cre... |
| `+` `const`  | [new](#SystemDirectorynew) | Creates a new instance pointing to the directory specified by the given `pat`... |
| `-`  | [path](#SystemDirectorypath) | Internal directory path. |
| `+` `const`  | [relativeFilePath](#SystemDirectoryrelativeFilePath) | Returns the path of the file identified by `file_name` as a path relative to ... |
| `+` `const`  | [remove](#SystemDirectoryremove) | Removes the file or directory `file_name` . If `file_name` identify a directo... |
| `+` `const`  | [rename](#SystemDirectoryrename) | Renames a file or directory from `old_file_name` to `new_file_name` . An inst... |
| `+` `const`  | [rmdir](#SystemDirectoryrmdir) | Removes the directory specified by `path` . The directory must be empty to su... |
| `+` `const`  | [rmpath](#SystemDirectoryrmpath) | Removes the directory path `path` . The function will remove all parent direc... |
| `+` `@` `const`  | [root](#SystemDirectoryroot) | Returns the root directory.  |
| `+` `@` `const`  | [separator](#SystemDirectoryseparator) | Native directory separator: "/" under Unix and "\" under Windows. |
| `+` `@` `const`  | [separatorPattern](#SystemDirectoryseparatorPattern) | Pattern used to search for a separator in a path. |
| `+` `@` `const`  | [setCurrent](#SystemDirectorysetCurrent) | Sets the application's current working directory to `path` . An instance of S... |


# Constants

* [System.Dir](#SystemDir)

# Descriptions

## System.Dir

`Directory`

Shortcut alias for [[System.Directory|system.directory#SystemDirectory]].

## System.Directory./

`def (self, path)`


Returns an instance of [[System.Directory|system.directory#SystemDirectory]] that point to the
sub-directory identified by `path` .


## System.Directory.absoluteFilePath

`def (const self, file_name)`


Returns the path of the file identified by `file_name` under the
directory as an absolute path.


## System.Directory.absolutePath

`def (const self)`


Returns the directory path as an absolute path.


## System.Directory.cd

`def (self, dir_name)`


Changes directory to `dir_name` .

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.Directory.cdUp

`def (self)`


Changes directory by moving one directory up from the current
directory.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.Directory.contains

`def (const self, file_name)`


Returns `true` if the file or directory called `file_name` exists;
otherwise returns `false` .


## System.Directory.current

`def ()`


Returns the application's current directory.


## System.Directory.exists

`def (const self)`


Returns `true` if the directory exists; otherwise returns `false` .


## System.Directory.filePath

`def (const self, file_name)`


Returns the path of the file identified by `file_name` under the
directory.


## System.Directory.g_lib

`lib ('libmint-system')`

Global library handle.

## System.Directory.getFile

`def (const self, file_name)`


Returns the file identified by `file_name` under the directory as an
instance of [[System.File|system.file#SystemFile]].


## System.Directory.getName

`def (const self)`


Returns the name of the directory, excluding the path.


## System.Directory.getPath

`def (const self)`


Returns the directory path.


## System.Directory.home

`def ()`


Returns the user's home directory.


## System.Directory.isAbsolute

`def (const self)`


Returns `true` if the directory's path is absolute; otherwise returns
`false` .


## System.Directory.isReadable

`def (const self)`


Returns `true` if the directory is readable and we can open files by
name; otherwise returns `false` .


## System.Directory.isRelative

`def (const self)`


Returns `true` if the directory path is relative; otherwise returns
`false` . (Under Unix a path is relative if it does not start with a
"/").


## System.Directory.isRoot

`def (const self)`


Returns `true` if the directory is the root directory; otherwise returns
`false` .


## System.Directory.list

`def (const self, filter = none)`


Returns an iterator on each file and directory name contained in this
directory. If `filter` is given and is a valid regex, the returned
iterator is pre-filtered to provide only name that match the pattern.

The results of this method can be used with the [[System.Directory.getFile|system.directory#SystemDirectorygetFile]]
method to get extra informations.

Example:
```mint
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


## System.Directory.makeAbsolute

`def (self)`


Converts the directory path to an absolute path. If it is already
absolute nothing happens.


## System.Directory.mkdir

`def (self, path)`


Creates a sub-directory called `path` with default permissions.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.Directory.mkpath

`def (self, path)`


Creates the directory path `path` under this directory. The function
will create all parent directories necessary to create the directory.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.Directory.new

`def (self, path = '.')`


Creates a new instance pointing to the directory specified by the
given `path` .

If `path` is already an instance of [[System.Directory|system.directory#SystemDirectory]], this instance
is returned.

If `path` provides a `toDirectory` method, this method is used to
create the returned value; otherwise the variable is used as a string
to get the target directory path.


## System.Directory.path

`''`

Internal directory path.

## System.Directory.relativeFilePath

`def (const self, file_name)`


Returns the path of the file identified by `file_name` as a path
relative to the directory.


## System.Directory.remove

`def (self, file_name)`


Removes the file or directory `file_name` . If `file_name` identify
a directory, all its content is removbed recusively.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.Directory.rename

`def (self, old_file_name, new_file_name)`


Renames a file or directory from `old_file_name` to `new_file_name` .

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.Directory.rmdir

`def (self, path)`


Removes the directory specified by `path` . The directory must be empty
to succeed.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.Directory.rmpath

`def (self, path)`


Removes the directory path `path` . The function will remove all parent
directories in `path` , provided that they are empty. This is the opposite
of [[System.Directory.mkpath|system.directory#SystemDirectorymkpath]].

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.Directory.root

`def ()`


Returns the root directory.


## System.Directory.separator

`none`

Native directory separator: "/" under Unix and "\" under Windows.

## System.Directory.separatorPattern

`none`

Pattern used to search for a separator in a path.

## System.Directory.setCurrent

`def (path)`


Sets the application's current working directory to `path` .

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


