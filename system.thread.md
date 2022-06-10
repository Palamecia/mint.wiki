# Module

`load system.thread`


This module provides classes and functions to create multi-threaded
applications.


# Packages

* [[System|Package System]]

# Classes

## System.Thread


This class manages one thread of control within the script. A thread can
be associated with any function or object methode that will be executed
alongside the other threads by calling the [start](#SystemThreadstart) method. Once
started, the thread will continue until the end of the function.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `@` `const`  | [current](#SystemThreadcurrent) | Returns an instance of System.Thread for the current thread.  |
| `+` `const`  | [delete](#SystemThreaddelete) | Waites the end of the called function before object destruction.  |
| `-`  | [function](#SystemThreadfunction) | Internal associated function. |
| `-` `@`  | [g_lib](#SystemThreadg_lib) | Global library handle. |
| `+` `const`  | [getId](#SystemThreadgetId) | Returns the thread-id of the object thread or `none` if not started.  |
| `-`  | [id](#SystemThreadid) | Internal thread id. |
| `+` `const`  | [isJoinable](#SystemThreadisJoinable) | Returns `true` if the thread is joinable; otherwise returs `false` .  |
| `+` `const`  | [join](#SystemThreadjoin) | Waites for the thread to finish.  |
| `+` `const`  | [new](#SystemThreadnew) | Creates a new thread that will execute the `func` function.  |
| `-`  | [object](#SystemThreadobject) | Internal associated object. |
| `+` `const`  | [start](#SystemThreadstart) | Starts the associated function in a new thread. The parameters passed to this... |
| `-`  | [started](#SystemThreadstarted) | Internal started state. |


# Functions

* [System.sleep](#Systemsleep)
* [System.wait](#Systemwait)

# Descriptions

## System.Thread.current

`def ()`


Returns an instance of [[System.Thread|system.thread#SystemThread]] for the current thread.


## System.Thread.delete

`def (self)`


Waites the end of the called function before object destruction.


## System.Thread.function

`null`

Internal associated function.

## System.Thread.g_lib

`lib ('libmint-system')`

Global library handle.

## System.Thread.getId

`def (const self)`


Returns the thread-id of the object thread or `none` if not started.


## System.Thread.id

`none`

Internal thread id.

## System.Thread.isJoinable

`def (const self)`


Returns `true` if the thread is joinable; otherwise returs `false` .


## System.Thread.join

`def (self)`


Waites for the thread to finish.


## System.Thread.new

`def (self, func)`


Creates a new thread that will execute the `func` function.


`def (self, obj, func)`


Creates a new thread that will execute the `func` methode of object
`obj` .


## System.Thread.object

`none`

Internal associated object.

## System.Thread.start

`def (self, ...)`


Starts the associated function in a new thread. The parameters passed
to this method are forwarded to the called function.

Returns `true` if the thread was effectively started; otherwise returs
`false` . The object must not be already running a joinable thread.


## System.Thread.started

`false`

Internal started state.

## System.sleep

`def (time)`


Forces the current thread to sleep for `time` milliseconds.


## System.wait

`def ()`


Yields execution of the current thread to another runnable thread, if any.
Note that the operating system decides to which thread to switch.


