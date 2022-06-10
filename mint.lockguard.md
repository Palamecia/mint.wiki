# Module

`load mint.lockguard`


This module provides the [[LockGuard|mint.lockguard#LockGuard]] class which allow to perform a scoped
[[System.Mutex|system.mutex#SystemMutex]] lock.


# Classes

## LockGuard


This class provides a scoped lock mecanisme. It allows to ensure that the
[[System.Mutex|system.mutex#SystemMutex]] lock is released after a function call.

Example :
```mint
def thread_safe_operation(mutex) {
    lock = LockGuard(mutex)
    // Performe critical operation
}
```

> *Note* : the lock can also be released by deleting the object.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [delete](#LockGuarddelete) | Releases the lock when the object is deleted.  |
| `-`  | [mutex](#LockGuardmutex) | Internal mutex. |
| `+` `const`  | [new](#LockGuardnew) | Creates a new lock on the `mutex` .  |


# Descriptions

## LockGuard.delete

`def (self)`


Releases the lock when the object is deleted.


## LockGuard.mutex

`null`

Internal mutex.

## LockGuard.new

`def (self, mutex)`


Creates a new lock on the `mutex` .


