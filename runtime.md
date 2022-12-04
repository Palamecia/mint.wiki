# Module `runtime`

## Description

This module provides the coroutine scheduling primitives used to execute
asynchronous Mint coroutines.

A [Runtime.Scheduler](runtime.scheduler#RuntimeScheduler) is used to spawn coroutines and coordinate their execution.
A spawned coroutine can suspend by providing an [Runtime.Operation](runtime.operation#RuntimeOperation), allowing it
to wait asynchronously until the operation completes. Once the operation
completes, the scheduler resumes the suspended coroutine.

Spawning a coroutine produces a [Runtime.Promise](runtime.promise#RuntimePromise) representing its eventual
completion. The promise can be used to determine whether the coroutine has
completed and to retrieve its result.

The module provides three core abstractions:
* [Runtime.Scheduler](runtime.scheduler#RuntimeScheduler) schedules and executes coroutines.
* [Runtime.Operation](runtime.operation#RuntimeOperation) represents an asynchronous operation on which a coroutine can suspend.
* [Runtime.Promise](runtime.promise#RuntimePromise) represents the completion and result of a spawned coroutine.

```mn
let scheduler = Runtime.Scheduler()

let promise = scheduler.spawn(def [...]() {
    return await scheduler.suspend(MyOperation())
})

scheduler.run()

let result = promise.get()
```

## Packages

* [[Runtime|Package Runtime]]

## Classes

* [Runtime.Operation](runtime.operation#RuntimeOperation)
* [Runtime.Promise](runtime.promise#RuntimePromise)
* [Runtime.Scheduler](runtime.scheduler#RuntimeScheduler)

