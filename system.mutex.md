# Module

`load system.mutex`


This module provides the [[System.Mutex|system.mutex#SystemMutex]] class which provides access
serialization between threads.


# Packages

* [[System|Package System]]

# Enums

## System.Mutex.Type


This enum describe the behavior of the mutex.


| Constant | Value | Description |
|----------|-------|-------------|
| [Normal](#SystemMutexTypeNormal) | `0` | Normal mutex must be unlocked before an other lock is performed. If the threa... |
| [Recursive](#SystemMutexTypeRecursive) | `1` | Recursive mutex can be locked recursively by the same thread but must be unlo... |


# Classes

## System.Mutex


This class protect an object, data structure or section of code so that
only one thread can access it at a time. The purpose of this class is to
be used with instances of [[System.Thread|system.thread#SystemThread]] to synchronize two or more
threads.

The [[LockGuard|mint.lockguard#LockGuard]] class can be used to ensure that the mutex is correctly
locked and unlocked by a section of code.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `enum` | [Type](#SystemMutexType) | This enum describe the behavior of the mutex.  |
| `-`  | [d_ptr](#SystemMutexd_ptr) | Object data. |
| `-` `@`  | [g_lib](#SystemMutexg_lib) | Global library handle. |
| `+` `const`  | [getType](#SystemMutexgetType) | Returns the behavior of this mutex.  |
| `+` `const`  | [lock](#SystemMutexlock) | Locks the mutex. If another thread has locked the mutex then this call will b... |
| `+` `const`  | [new](#SystemMutexnew) | Creates a new mutex. The `type` parameter describe the behavior of the mutex ... |
| `+` `const`  | [tryLock](#SystemMutextryLock) | Attempts to lock the mutex. This function returns `true` if the lock was obta... |
| `+` `const`  | [unlock](#SystemMutexunlock) | Unlocks the mutex. Attempting to unlock a mutex in a different thread to the ... |


# Descriptions

## System.Mutex.Type.Normal

`0`


Normal mutex must be unlocked before an other lock is performed.
If the thread try to relock an already locked normal mutex, the
mutex will deadlock.


## System.Mutex.Type.Recursive

`1`


Recursive mutex can be locked recursively by the same thread but
must be unlocked the same amount of times to allow other threads
to lock it.


## System.Mutex.d_ptr

`null`

Object data.

## System.Mutex.g_lib

`lib ('libmint-system')`

Global library handle.

## System.Mutex.getType

`def (const self)`


Returns the behavior of this mutex.


## System.Mutex.lock

`def (self)`


Locks the mutex. If another thread has locked the mutex then this
call will block until that thread has unlocked it.

If the mutex use the `System.Mutex.Type.Recursive` behavior, this
method can be called multiple times in the same thread; otherwise
multiple calls will cause a dead-lock.


## System.Mutex.new

`def (self, type = System.Mutex.Type.Normal)`


Creates a new mutex. The `type` parameter describe the behavior of
the mutex an must be an instance of [[System.Mutex.Type|system.mutex#SystemMutexType]].


## System.Mutex.tryLock

`def (self)`


Attempts to [lock](#SystemMutexlock) the mutex. This function returns `true` if
the lock was obtained; otherwise it returns `false` .


## System.Mutex.unlock

`def (self)`


Unlocks the mutex. Attempting to unlock a mutex in a different thread
to the one that locked it results in an error. Unlocking a mutex that
is not locked results in undefined behavior.


