# Module `container.queue`

## Description

`load container.queue`

This module provides the [Container.Queue](container.queue#ContainerQueue) class which store objects and
retrives them with the first in first out logic.

## Packages

* [[Container|Package Container]]

## Classes

### Container.Queue

This class create a queue based on a [Container.LinkedList](container.linked-list#ContainerLinkedList) which stores a
set of values.

A queue is a first in, first out (FIFO) structure. Elements are added to the
tail of the queue using [push](#ContainerQueuepush) and retrieved from the head using
[pop](#ContainerQueuepop). The [top](#ContainerQueuetop) function provides access to the head element
without removing it.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [isEmpty](#ContainerQueueisEmpty) | Returns `true` if the queue is empty; otherwise returns `false`.  |
| `const`  | [new](#ContainerQueuenew) | Creates a new instance of `Container.Queue.Container.Queue`. The created queue ... |
| `const`  | [pop](#ContainerQueuepop) | Removes the head element in the queue and returns it. This function assumes t... |
| `const`  | [push](#ContainerQueuepush) | Adds `value` to the tail of the queue.  |
| `const`  | [top](#ContainerQueuetop) | Returns the queue's head element. This function assumes that the queue isn't ... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [values](#ContainerQueuevalues) | Internal values representation.  |



## Descriptions

### Container.Queue.isEmpty

`def (const self)`

Returns `true` if the queue is empty; otherwise returns `false`.

### Container.Queue.new

`def (self)`

Creates a new instance of [Container.Queue](container.queue#ContainerQueue). The created queue is empty.

### Container.Queue.pop

`def (self)`

Removes the head element in the queue and returns it. This function
assumes that the queue isn't empty.

### Container.Queue.push

`def (self, value)`

Adds `value` to the tail of the queue.

### Container.Queue.top

`def (const self)`

Returns the queue's head element. This function assumes that the queue
isn't empty.

### Container.Queue.values

`null`

Internal values representation.

