# Module

`load container.stack`


This module provides the [[Stack|container.stack#Stack]] class which store objects and retrives them
with the first in last out logic.


# Classes

## Stack


This class create a stack based on a [[LinkedList|container.linkedlist#LinkedList]] which stores a set of
values.

A stack is a last in, first out (LIFO) structure. Elements are added to the
top of the stack using [push](#Stackpush) and retrieved from the top using
[pop](#Stackpop). The [top](#Stacktop) function provides access to the topmost element
without removing it.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [isEmpty](#StackisEmpty) | Returns `true` if the stack is empty; otherwise returns `false` .  |
| `+` `const`  | [new](#Stacknew) | Creates a new instance of Stack. The created stack is empty.  |
| `+` `const`  | [pop](#Stackpop) | Removes the top element from the stack and returns it. This function assumes ... |
| `+` `const`  | [push](#Stackpush) | Adds `value` to the top of the stack.  |
| `+` `const`  | [top](#Stacktop) | Returns the stack's top element. This function assumes that the stack isn't e... |
| `-`  | [values](#Stackvalues) | Internal values representation. |


# Descriptions

## Stack.isEmpty

`def (const self)`


Returns `true` if the stack is empty; otherwise returns `false` .


## Stack.new

`def (self)`


Creates a new instance of [[Stack|container.stack#Stack]]. The created stack is empty.


## Stack.pop

`def (self)`


Removes the top element from the stack and returns it. This function
assumes that the stack isn't empty.


## Stack.push

`def (self, value)`


Adds `value` to the top of the stack.


## Stack.top

`def (const self)`


Returns the stack's top element. This function assumes that the stack
isn't empty.


## Stack.values

`null`

Internal values representation.

