# Module `system.thread`

## Description

`load system.thread`

This module provides classes and functions to create multi-threaded
applications.

## Packages

* [[System|Package System]]

## Enums

### System.Future.State

This enum describes the state of the future.

| Constant | Value | Description |
|----------|-------|-------------|
| [Fulfilled](#SystemFutureStateFulfilled) | `1` | The operation was completed successfully.  |
| [Pending](#SystemFutureStatePending) | `0` | Initial state, neither fulfilled nor rejected.  |
| [Rejected](#SystemFutureStateRejected) | `2` | The operation failed.  |
### System.Mutex.Kind

This enum describe the behavior of the mutex.

| Constant | Value | Description |
|----------|-------|-------------|
| [Normal](#SystemMutexKindNormal) | `0` | Normal mutex must be unlocked before an other lock is performed. If the threa... |
| [Recursive](#SystemMutexKindRecursive) | `1` | Recursive mutex can be locked recursively by the same thread but must be unlo... |

## Classes

### System.Future

This class represents the eventual completion (or failure) of an
asynchronous operation and its resulting value.

Instances of this class are meant to be used only once. Once created,
the execution of the asynchronous operation is automatically started.
Other operations can be performed on completion using [then](#SystemFuturethen).

Example:
```mn
System.Future(def (a, b) {
    return a + b
}, i, j).then(def (r) {
    return r + 5
}).then(def (r) {
    print('The result is %d\n' % (r / 2))
})
```

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [except](#SystemFutureexcept) | This method is equivalent to `System.Future.then` but only provides function to... |
| `const`  | [finally](#SystemFuturefinally) | This method is equivalent to `System.Future.then` but provides the same function ... |
| `const`  | [new](#SystemFuturenew) | Creates a new future that will execute the `func` function with the given param... |
| `const`  | [then](#SystemFuturethen) | Chains a new future to be executed once the current result is known. The `onFu`... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `enum` | [State](#SystemFutureState) | This enum describes the state of the future.  |
| `final` `const`  | [continuation](#SystemFuturecontinuation) | Performs the resolution of a chained future. If `self` is in the `System.Future.`... |
| `final` `const`  | [getValue](#SystemFuturegetValue) | Returns the resulting value of the asynchronous operation.  |
| `final`  | [promise](#SystemFuturepromise) | Internal promise.  |
| `final` `const`  | [resolve](#SystemFutureresolve) | Performs the resolution of the future's function. Once resolved, the future w... |
| `final` `%`  | [state](#SystemFuturestate) | Internal state.  |
| `final`  | [value](#SystemFuturevalue) | Internal value.  |


### System.Mutex

This class protect an object, data structure or section of code so that
only one thread can access it at a time. The purpose of this class is to
be used with instances of [System.Thread](system.thread#SystemThread) to synchronize two or more
threads.

The [LockGuard](mint.lock-guard#LockGuard) class can be used to ensure that the mutex is correctly
locked and unlocked by a section of code.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `enum` | [Kind](#SystemMutexKind) | This enum describe the behavior of the mutex.  |
| `const`  | [getKind](#SystemMutexgetKind) | Returns the behavior of this mutex as a value from `System.Mutex.System.Mutex.`... |
| `const`  | [lock](#SystemMutexlock) | Locks the mutex. If another thread has locked the mutex then this call will b... |
| `const`  | [new](#SystemMutexnew) | Creates a new mutex. The `kind` parameter describe the behavior of the mutex an... |
| `const`  | [tryLock](#SystemMutextryLock) | Attempts to `System.Mutex.lock` the mutex. This function returns `true` if the lo... |
| `const`  | [unlock](#SystemMutexunlock) | Unlocks the mutex. Attempting to unlock a mutex in a different thread to the ... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#SystemMutexd_ptr) | Object data.  |
| `@` `const`  | [g_lib](#SystemMutexg_lib) | Global library handle.  |


### System.Promise

This class represents the state of an asynchronous operation.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [()](#SystemPromise-1) | Takes the associated function's result and returns it. If the result is not y... |
| `const`  | [get](#SystemPromiseget) | Takes the associated function's result and returns it. If the result is not y... |
| `const`  | [isValid](#SystemPromiseisValid) | Returns `true` if the object thread have been started and a result is or will b... |
| `const`  | [new](#SystemPromisenew) | Creates a new promise for the result of the `func` function.  |
| `const`  | [spawn](#SystemPromisespawn) | Starts the associated coroutine in a new thread. Returns the promise itself. ... |
| `const`  | [start](#SystemPromisestart) | Starts the associated function in a new thread. The parameters passed to this... |
| `const`  | [wait](#SystemPromisewait) | Waits until the associated function completion or until `time` milliseconds hav... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `const`  | [attach](#SystemPromiseattach) | Installs the native cleanup on a freshly created handle. The `d_ptr` parameter ... |
| `final`  | [d_ptr](#SystemPromised_ptr) | Object data.  |
| `final` `%`  | [function](#SystemPromisefunction) | Internal associated function.  |
| `@` `const`  | [g_lib](#SystemPromiseg_lib) | Global library handle.  |
| `final`  | [object](#SystemPromiseobject) | Internal associated object.  |


### System.Thread

This class manages one thread of control within the script. A thread can
be associated with any function or object method that will be executed
alongside the other threads by calling the [start](#SystemThreadstart) method. Once
started, the thread will continue until the end of the function.

> This type is not copyable

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [current](#SystemThreadcurrent) | Returns an instance of `System.Thread.System.Thread` for the current thread.  |
| `const`  | [delete](#SystemThreaddelete) | Waite the end of the called function before object destruction.  |
| `const`  | [getId](#SystemThreadgetId) | Returns the thread-id of the object thread or `none` if not started.  |
| `const`  | [isJoinable](#SystemThreadisJoinable) | Returns `true` if the thread is joinable; otherwise returns `false`.  |
| `const`  | [isRunning](#SystemThreadisRunning) | Returns `true` if the thread is running; otherwise returns `false`.  |
| `const`  | [join](#SystemThreadjoin) | Waite for the thread to finish. Raises `System.Thread.Exception.SystemError` on... |
| `const`  | [new](#SystemThreadnew) | Creates a new thread that will execute the `func` function.  |
| `const`  | [start](#SystemThreadstart) | Starts the associated function in a new thread. The parameters passed to this... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [clone](#SystemThreadclone) | Disable object copy.  |
| `final` `%`  | [function](#SystemThreadfunction) | Internal associated function.  |
| `@` `const`  | [g_lib](#SystemThreadg_lib) | Global library handle.  |
| `final`  | [id](#SystemThreadid) | Internal thread id.  |
| `final`  | [object](#SystemThreadobject) | Internal associated object.  |



## Functions

* [System.sleep](#Systemsleep)
* [System.spawn](#Systemspawn)
* [System.spawnAsync](#SystemspawnAsync)
* [System.spawnMethod](#SystemspawnMethod)
* [System.wait](#Systemwait)

## Descriptions

### System.Future.State.Fulfilled

`1`

The operation was completed successfully.

### System.Future.State.Pending

`0`

Initial state, neither fulfilled nor rejected.

### System.Future.State.Rejected

`2`

The operation failed.

### System.Future.continuation

`def (self, % onFulfilled, % onRejected)`

Performs the resolution of a chained future. If `self` is in the
[System.Future.State.Fulfilled](system.thread#SystemFutureStateFulfilled) state, the `onFulfilled` parameter
is called with the future's result; if `self` is in the
[System.Future.State.Rejected](system.thread#SystemFutureStateRejected) state, the `onRejected` parameter
is called with the future's error. If the required parameter is set
to `none`, the value (result or error) is returned; otherwise the
returned value is the result of the function call.

### System.Future.except

`def (self, % onRejected)`

This method is equivalent to [then](#SystemFuturethen) but only provides function
to be called on error.

### System.Future.finally

`def (self, % onComplet)`

This method is equivalent to [then](#SystemFuturethen) but provides the same function
to be called on success or error.

### System.Future.getValue

`def (self)`

Returns the resulting value of the asynchronous operation.

### System.Future.new

`def (self, % func, ...)`

Creates a new future that will execute the `func` function with the
given parameters asynchronously.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) with:
 - `EINVAL` if `func` is not callable,
 - the system error code if the underlying thread could not be started.

### System.Future.promise

`null`

Internal promise.

### System.Future.resolve

`def (self, % func, ...)`

Performs the resolution of the future's function. Once resolved, the
future will be either in the [System.Future.State.Fulfilled](system.thread#SystemFutureStateFulfilled) state
and [value](#SystemFuturevalue) will contains the function's result, or in the
[System.Future.State.Rejected](system.thread#SystemFutureStateRejected) state and [value](#SystemFuturevalue) will contains
the function's exception.

### System.Future.state

`null`

Internal state.

### System.Future.then

`def (self, % onFulfilled, % onRejected = none)`

Chains a new future to be executed once the current result is known.

The `onFulfilled` parameter must be a function taking one parameter
that will be called with the future's result on success (i.e. the
value was obtained with `return`).

The `onRejected` parameter can be a function taking one parameter
that will be called with the future's result on error (i.e. the
value was obtained with `raise`).

The created future is returned by the method to be chained.

### System.Future.value

`none`

Internal value.

### System.Mutex.Kind.Normal

`0`

Normal mutex must be unlocked before an other lock is performed.
If the thread try to re-lock an already locked normal mutex, the
mutex will deadlock.

### System.Mutex.Kind.Recursive

`1`

Recursive mutex can be locked recursively by the same thread but
must be unlocked the same amount of times to allow other threads
to lock it.

### System.Mutex.d_ptr

`null`

Object data.

### System.Mutex.g_lib

`lib ('libmint-system')`

Global library handle.

### System.Mutex.getKind

`def (const self)`

Returns the behavior of this mutex as a value from [System.Mutex.Kind](system.thread#SystemMutexKind).

### System.Mutex.lock

`def (self)`

Locks the mutex. If another thread has locked the mutex then this
call will block until that thread has unlocked it.

If the mutex use the [System.Mutex.Kind.Recursive](system.thread#SystemMutexKindRecursive) behavior, this
method can be called multiple times in the same thread; otherwise
multiple calls will cause a dead-lock.

### System.Mutex.new

`def (self, kind = System.Mutex.Kind.Normal)`

Creates a new mutex. The `kind` parameter describe the behavior of
the mutex an must be an instance of [System.Mutex.Kind](system.thread#SystemMutexKind).

### System.Mutex.tryLock

`def (self)`

Attempts to [lock](#SystemMutexlock) the mutex. This function returns `true` if
the lock was obtained; otherwise it returns `false`.

### System.Mutex.unlock

`def (self)`

Unlocks the mutex. Attempting to unlock a mutex in a different thread
to the one that locked it results in an error. Unlocking a mutex that
is not locked results in undefined behavior.

### System.Promise.()

`def (self)`

Takes the associated function's result and returns it. If the result
is not yet available, the method waits until the associated function
completion. The associated function must have been started by a call
to [start](#SystemPromisestart) otherwise the method immediately returns. After this
method's call, the object will not be valid anymore.

### System.Promise.attach

`def (self, d_ptr)`

Installs the native cleanup on a freshly created handle. The `d_ptr`
parameter must be the valid handle returned by the native start functions.

### System.Promise.d_ptr

`null`

Object data.

### System.Promise.function

`null`

Internal associated function.

### System.Promise.g_lib

`lib ('libmint-system')`

Global library handle.

### System.Promise.get

`def (self)`

Takes the associated function's result and returns it. If the result
is not yet available, the method waits until the associated function
completion. The associated function must have been started by a call
to [start](#SystemPromisestart) otherwise the method immediately returns. After this
method's call, the object will not be valid anymore.

### System.Promise.isValid

`def (self)`

Returns `true` if the object thread have been started and a result is
or will be available; otherwise returns `false`.

### System.Promise.new

`def (self, % func)`

Creates a new promise for the result of the `func` function.

`def (self, object, % member)`

Creates a new promise for the result of the `member` method of `object`.

### System.Promise.object

`none`

Internal associated object.

### System.Promise.spawn

`def (self)`

Starts the associated coroutine in a new thread.

Returns the promise itself.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) with:
 - `EINVAL` if no function is associated with this promise, or if it is a member function (not a coroutine),
 - `EBUSY` if the promise has already been started,
 - the system error code if the thread could not be started.

### System.Promise.start

`def (self, ...)`

Starts the associated function in a new thread. The parameters passed
to this method are forwarded to the called function.

Returns the promise itself.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) with:
 - `EINVAL` if no function is associated with this promise,
 - `EBUSY` if the promise has already been started,
 - the system error code if the thread could not be started.

### System.Promise.wait

`def (self, time)`

Waits until the associated function completion or until `time`
milliseconds have passed. Returns `true` if the associated function
was completed or `false` on timeout. The associated function must have
been started by a call to [start](#SystemPromisestart) otherwise the method immediately
returns `false`.

`def (self)`

Waits until the associated function completion. The associated function
must have been started by a call to [start](#SystemPromisestart) otherwise the method
immediately returns.

### System.Thread.clone

`none`

Disable object copy.

### System.Thread.current

`def ()`

Returns an instance of [System.Thread](system.thread#SystemThread) for the current thread.

### System.Thread.delete

`def (self)`

Waite the end of the called function before object destruction.

### System.Thread.function

`null`

Internal associated function.

### System.Thread.g_lib

`lib ('libmint-system')`

Global library handle.

### System.Thread.getId

`def (const self)`

Returns the thread-id of the object thread or `none` if not started.

### System.Thread.id

`none`

Internal thread id.

### System.Thread.isJoinable

`def (const self)`

Returns `true` if the thread is joinable; otherwise returns `false`.

### System.Thread.isRunning

`def (const self)`

Returns `true` if the thread is running; otherwise returns `false`.

### System.Thread.join

`def (self)`

Waite for the thread to finish.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Thread.new

`def (self, % func)`

Creates a new thread that will execute the `func` function.

`def (self, object, % member)`

Creates a new thread that will execute the `member` method of `object`.

### System.Thread.object

`none`

Internal associated object.

### System.Thread.start

`def (self, ...)`

Starts the associated function in a new thread. The parameters passed
to this method are forwarded to the called function.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) with:
 - `EINVAL` if no function is associated with this thread,
 - `EBUSY` if the thread is already running a joinable thread,
 - the system error code if the thread could not be started.

### System.sleep

`def (const time)`

Forces the current thread to sleep for `time` milliseconds.

### System.spawn

`def (% func, ...)`

Returns an instance of [System.Promise](system.thread#SystemPromise) for the result of the given `func`
function. The extra parameters passed to this function are forwarded to the
called function. The promise object is started by this function.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) if the promise could not be started.

### System.spawnAsync

`def (coroutine)`

Returns an instance of [System.Promise](system.thread#SystemPromise) for the result of the given `coroutine`
coroutine. The promise object is started by this function.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) if the promise could not be started.

### System.spawnMethod

`def (self, % func, ...)`

Returns an instance of [System.Promise](system.thread#SystemPromise) for the result of the given `func`
method called on the `self` object. The extra parameters passed to this
function are forwarded to the called method. The promise object is started
by this function.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) if the promise could not be started.

### System.wait

`def ()`

Yields execution of the current thread to another runnable thread, if any.
Note that the operating system decides to which thread to switch.

