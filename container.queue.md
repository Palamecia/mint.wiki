# Module

`load container.queue`


This module provides the [[Queue|container.queue#Queue]] class which store objects and retrives them
with the first in first out logic.


# Classes

## Queue


This class create a queue based on a [[LinkedList|container.linkedlist#LinkedList]] which stores a set of
values.

A queue is a first in, first out (FIFO) structure. Elements are added to the
tail of the queue using [push](#Queuepush) and retrieved from the head using
[pop](#Queuepop). The [top](#Queuetop) function provides access to the head element
without removing it.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [isEmpty](#QueueisEmpty) | Returns `true` if the queue is empty; otherwise returns `false` .  |
| `+` `const`  | [new](#Queuenew) | Creates a new instance of Queue. The created queue is empty.  |
| `+` `const`  | [pop](#Queuepop) | Removes the head element in the queue and returns it. This function assumes t... |
| `+` `const`  | [push](#Queuepush) | Adds `value` to the tail of the queue.  |
| `+` `const`  | [top](#Queuetop) | Returns the queue's head element. This function assumes that the queue isn't ... |
| `-`  | [values](#Queuevalues) | Internal values representation. |


# Descriptions

## Queue.isEmpty

`def (const self)`


Returns `true` if the queue is empty; otherwise returns `false` .


## Queue.new

`def (self)`


Creates a new instance of [[Queue|container.queue#Queue]]. The created queue is empty.


## Queue.pop

`def (self)`


Removes the head element in the queue and returns it. This function
assumes that the queue isn't empty.


## Queue.push

`def (self, value)`


Adds `value` to the tail of the queue.


## Queue.top

`def (const self)`


Returns the queue's head element. This function assumes that the queue
isn't empty.


## Queue.values

`null`

Internal values representation.

