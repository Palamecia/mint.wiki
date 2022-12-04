# Module `mint.lock-guard`

## Description

`load mint.lock-guard`

This module provides the [LockGuard](mint.lock-guard#LockGuard) class which allow to perform a scoped
[System.Mutex](system.thread#SystemMutex) lock.

## Classes

### LockGuard

This class provides a scoped lock mechanism. It allows to ensure that the
[System.Mutex](system.thread#SystemMutex) lock is released after a function call.

```mn
def thread_safe_operation(mutex) {
    lock = LockGuard(mutex)
    // Perform critical operation
}
```

> [!NOTE]
> The lock can also be released by deleting the object.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [delete](#LockGuarddelete) | Releases the lock when the object is deleted.  |
| `const`  | [new](#LockGuardnew) | Creates a new lock on the `mutex`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [mutex](#LockGuardmutex) | Internal mutex.  |



## Descriptions

### LockGuard.delete

`def (self)`

Releases the lock when the object is deleted.

### LockGuard.mutex

`null`

Internal mutex.

### LockGuard.new

`def (self, mutex)`

Creates a new lock on the `mutex`.

