# Module `runtime.promise`

## Description

`load runtime.promise`

This module provides the [Runtime.Promise](runtime.promise#RuntimePromise) helper used to track the state of
a coroutine scheduled by the runtime scheduler.

## Packages

* [[Runtime|Package Runtime]]

## Classes

### Runtime.Promise

This class represents the state of an asynchronous operation.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!=](#RuntimePromise-1) | Returns `false` if `other` is equal to this promise; otherwise returns `true`.  |
| `const`  | [()](#RuntimePromise-2) | Takes the associated operation's result and returns it. If the result is not ... |
| `const`  | [==](#RuntimePromise-3) | Returns `true` if `other` is equal to this promise; otherwise returns `false`.  |
| `const`  | [get](#RuntimePromiseget) | Takes the associated operation's result and returns it. If the result is not ... |
| `const`  | [new](#RuntimePromisenew) | Creates a new promise for the result of the `coroutine` operation.  |
|  | [start](#RuntimePromisestart) | Starts the associated operation.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [coroutine](#RuntimePromisecoroutine) | Internal associated coroutine.  |
| `final`  | [result](#RuntimePromiseresult) | Internal result.  |
| `final`  | [scheduler](#RuntimePromisescheduler) | Internal associated scheduler.  |



## Descriptions

### Runtime.Promise.!=

`def (const self, const other)`

Returns `false` if `other` is equal to this promise; otherwise returns `true`.

### Runtime.Promise.()

`def (self)`

Takes the associated operation's result and returns it. If the result is not yet available, the method
returns `none`.

### Runtime.Promise.==

`def (const self, const other)`

Returns `true` if `other` is equal to this promise; otherwise returns `false`.

### Runtime.Promise.coroutine

`null`

Internal associated coroutine.

### Runtime.Promise.get

`def (self)`

Takes the associated operation's result and returns it. If the result is not yet available, the method
returns `none`.

### Runtime.Promise.new

`def (self, scheduler, coroutine)`

Creates a new promise for the result of the `coroutine` operation.

### Runtime.Promise.result

`none`

Internal result.

### Runtime.Promise.scheduler

`null`

Internal associated scheduler.

### Runtime.Promise.start

`def (self)`

Starts the associated operation.

