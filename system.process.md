# Module `system.process`

## Description

`load system.process`

This module provides classes and functions to manage external processes.

## Packages

* [[System|Package System]]

## Classes

### System.Process

This class is used to start external programs and to communicate with
them.

> This type is not copyable

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [current](#SystemProcesscurrent) | Returns an instance of `System.Process.System.Process` managing the current pro... |
| `const`  | [delete](#SystemProcessdelete) | Cleans up the process instance.  |
| `const`  | [exec](#SystemProcessexec) | Starts the configured process and blocks until the process has finished. Retu... |
| `const`  | [getArguments](#SystemProcessgetArguments) | Returns a list containing the command line arguments of the managed process.  |
| `const`  | [getCommand](#SystemProcessgetCommand) | Returns the command (application path) of the managed process.  |
| `const`  | [getEnvironment](#SystemProcessgetEnvironment) | Returns an hash containing the environment variables of the managed process (... |
| `const`  | [getExitCode](#SystemProcessgetExitCode) | Returns the exit code returned by the la execution of the process. A return c... |
| `const`  | [getExitStatus](#SystemProcessgetExitStatus) | Returns `false` if the last execution was terminated abnormally; otherwise retu... |
| `const`  | [getPid](#SystemProcessgetPid) | Returns the PID of the managed process or `none` if the process has no PID (i.e... |
| `const`  | [getWorkingDirectory](#SystemProcessgetWorkingDirectory) | Returns the working directory assigned to the managed process as an instance of ``... |
| `const`  | [isRunning](#SystemProcessisRunning) | Returns `true` if the managed process is running; otherwise returns `false`. The ... |
| `const`  | [kill](#SystemProcesskill) | Kills the managed process, causing it to exit immediately. Returns `true` if th... |
| `@` `const`  | [list](#SystemProcesslist) | Returns an iterator on each running process PID as a number. The returned val... |
| `const`  | [new](#SystemProcessnew) | Creates a new object managing the process identified by `ident`. If the `ident` p... |
| `const`  | [read](#SystemProcessread) | Reads all the data on the standard output of the called process.  |
| `const`  | [readError](#SystemProcessreadError) | Reads all the data on the error output of the called process.  |
| `const`  | [setEnvironment](#SystemProcesssetEnvironment) | Sets the environment variables to `environment`. The process will be started us... |
| `const`  | [setWorkingDirectory](#SystemProcesssetWorkingDirectory) | Sets the working directory to `workingDirectory`. The process will be started i... |
| `const`  | [start](#SystemProcessstart) | Starts the configured process and return immediately. Returns `true` if the pro... |
| `const`  | [terminate](#SystemProcessterminate) | Attempts to terminate the managed process. The process may not exit as a resu... |
| `const`  | [wait](#SystemProcesswait) | Blocks until the process has finished. Returns `true` if the process was correc... |
| `const`  | [write](#SystemProcesswrite) | Writes the content of `data` to the standard input of the called process. If th... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [args](#SystemProcessargs) | Internal arguments list.  |
| `const`  | [clone](#SystemProcessclone) | Disable object copy.  |
| `final`  | [command](#SystemProcesscommand) | Internal commande.  |
| `final`  | [environment](#SystemProcessenvironment) | Internal environment.  |
| `final`  | [exitCode](#SystemProcessexitCode) | Internal last exit code.  |
| `final`  | [exitStatus](#SystemProcessexitStatus) | Internal last exit status.  |
| `@` `const`  | [g_current](#SystemProcessg_current) | Global instance of current process.  |
| `@` `const`  | [g_lib](#SystemProcessg_lib) | Global library handle.  |
| `final`  | [handle](#SystemProcesshandle) | Internal process handle.  |
| `final`  | [pipes](#SystemProcesspipes) | Internal pipes for communication between processes.  |
| `final`  | [workingDirectory](#SystemProcessworkingDirectory) | Internal working directory.  |



## Functions

* [System.exec](#Systemexec)
* [System.getpid](#Systemgetpid)
* [toProcess](#toProcess)

## Descriptions

### System.Process.args

`[]`

Internal arguments list.

### System.Process.clone

`none`

Disable object copy.

### System.Process.command

`''`

Internal commande.

### System.Process.current

`def ()`

Returns an instance of [System.Process](system.process#SystemProcess) managing the current process.

### System.Process.delete

`def (self)`

Cleans up the process instance.

### System.Process.environment

`none`

Internal environment.

### System.Process.exec

`def (self, ...)`

Starts the configured process and blocks until the process has
finished. Returns `true` if the process was correctly started and
executed; otherwise returns `false`. The exit code can then be
retrived by the function [getExitCode](#SystemProcessgetExitCode) and the messages and errors
by the [read](#SystemProcessread) and [readError](#SystemProcessreadError) functions. The started process
can be configured using the [setEnvironment](#SystemProcesssetEnvironment) and
[setWorkingDirectory](#SystemProcesssetWorkingDirectory) functions. The parameters passed to this
method are used as command line arguments for the started process.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Process.exitCode

`0`

Internal last exit code.

### System.Process.exitStatus

`true`

Internal last exit status.

### System.Process.g_current

`none`

Global instance of current process.

### System.Process.g_lib

`lib ('libmint-system')`

Global library handle.

### System.Process.getArguments

`def (const self)`

Returns a list containing the command line arguments of the managed
process.

### System.Process.getCommand

`def (const self)`

Returns the command (application path) of the managed process.

### System.Process.getEnvironment

`def (const self)`

Returns an hash containing the environment variables of the managed
process (name to value).

### System.Process.getExitCode

`def (const self)`

Returns the exit code returned by the la execution of the process.
A return code of `0` is returned for process that were never
executed.

### System.Process.getExitStatus

`def (const self)`

Returns `false` if the last execution was terminated abnormally;
otherwise returns `true`. A return value of `true` can either mean
that the execution was successfull, never started or not terminated.

### System.Process.getPid

`def (const self)`

Returns the PID of the managed process or `none` if the process has
no PID (i.e. is not running).

### System.Process.getWorkingDirectory

`def (const self)`

Returns the working directory assigned to the managed process as an
instance of [System.Directory](system.directory#SystemDirectory).

### System.Process.handle

`none`

Internal process handle.

### System.Process.isRunning

`def (const self)`

Returns `true` if the managed process is running; otherwise returns
`false`. The process is not running if it was not correctly started
or has finished. The [getExitStatus](#SystemProcessgetExitStatus) and [getExitCode](#SystemProcessgetExitCode) can
used to get extra informations on non running processes.

### System.Process.kill

`def (self)`

Kills the managed process, causing it to exit immediately. Returns
`true` if the request was successfully sent to the process; otherwise
returns `false`. The process must be running.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Process.list

`def ()`

Returns an iterator on each running process PID as a number. The
returned values can be used as the parameter to create an instance
of [System.Process](system.process#SystemProcess) to manage the associated process.

### System.Process.new

`def (self, ident)`

Creates a new object managing the process identified by `ident`.

If the `ident` parameter is a number, this value is used as a process identifier (PID) to find the associated
process. The process must be already ruining.

Otherwise `desc` is cast to string to get a path to an application. The process must then be started using
the [exec](#SystemProcessexec) or [start](#SystemProcessstart) method.

### System.Process.pipes

`[]`

Internal pipes for communication between processes.

### System.Process.read

`def (self)`

Reads all the data on the standard output of the called process.

### System.Process.readError

`def (self)`

Reads all the data on the error output of the called process.

### System.Process.setEnvironment

`def (self, environment)`

Sets the environment variables to `environment`. The process will be
started using this environment. The parameter must be an hash (name
to value) and the function must be called before [start](#SystemProcessstart) or
[exec](#SystemProcessexec). By default, the environment is copied from the current
process.

### System.Process.setWorkingDirectory

`def (self, workingDirectory)`

Sets the working directory to `workingDirectory`. The process will be
started in this directory. This function must be called before
[start](#SystemProcessstart) or [exec](#SystemProcessexec). By default, the working directory is
copied from the current process.

### System.Process.start

`def (self, ...)`

Starts the configured process and return immediately. Returns `true`
if the process was correctly started; otherwise returns `false`. On
success, the [wait](#SystemProcesswait) function can be used to wait until the process
has finished. The started process can be configured using the
[setEnvironment](#SystemProcesssetEnvironment) and [setWorkingDirectory](#SystemProcesssetWorkingDirectory) functions. The
parameters passed to this method are used as command line arguments
for the started process.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Process.terminate

`def (self)`

Attempts to terminate the managed process. The process may not exit
as a result of calling this function (it is given the chance to
prompt the user for any unsaved files, etc). Returns `true` if the
request was successfully sent to the process; otherwise returns
`false`. The process must be running.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Process.wait

`def (self)`

Blocks until the process has finished. Returns `true` if the process
was correctly executed; otherwise returns `false`. The exit code can
then be retrived by the function [getExitCode](#SystemProcessgetExitCode) and the messages
and errors by the [read](#SystemProcessread) and [readError](#SystemProcessreadError) functions.

### System.Process.workingDirectory

`null`

Internal working directory.

### System.Process.write

`def (self, data)`

Writes the content of `data` to the standard input of the called
process. If the process is not running, the data will be sent once
started.

### System.exec

`def (command)`

Executes the commande line `command` as if passed to a terminal. Returns
the exit code of the command.

### System.getpid

`def ()`

Returns the PID of the current process.

### toProcess

`def (self)`

Converts `self` to [System.Process](system.process#SystemProcess). If `value` is already a [System.Process](system.process#SystemProcess), the object is returned; otherwise,
if it provides a `toProcess` method, the result of the method call is returned; otherwise, a new object is created.

