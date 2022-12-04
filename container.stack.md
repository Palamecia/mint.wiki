# Module `container.stack`

## Description

`load container.stack`

This module provides the [Container.Stack](container.stack#ContainerStack) class which store objects and
retrives them with the first in last out logic.

## Packages

* [[Container|Package Container]]

## Classes

### Container.Stack

This class create a stack based on a [Container.LinkedList](container.linked-list#ContainerLinkedList) which stores a
set of values.

A stack is a last in, first out (LIFO) structure. Elements are added to the
top of the stack using [push](#ContainerStackpush) and retrieved from the top using
[pop](#ContainerStackpop). The [top](#ContainerStacktop) function provides access to the topmost element
without removing it.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [isEmpty](#ContainerStackisEmpty) | Returns `true` if the stack is empty; otherwise returns `false`.  |
| `const`  | [new](#ContainerStacknew) | Creates a new instance of `Container.Stack.Container.Stack`. The created stack ... |
| `const`  | [pop](#ContainerStackpop) | Removes the top element from the stack and returns it. This function assumes ... |
| `const`  | [push](#ContainerStackpush) | Adds `value` to the top of the stack.  |
| `const`  | [top](#ContainerStacktop) | Returns the stack's top element. This function assumes that the stack isn't e... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [values](#ContainerStackvalues) | Internal values representation.  |



## Descriptions

### Container.Stack.isEmpty

`def (const self)`

Returns `true` if the stack is empty; otherwise returns `false`.

### Container.Stack.new

`def (self)`

Creates a new instance of [Container.Stack](container.stack#ContainerStack). The created stack is empty.

### Container.Stack.pop

`def (self)`

Removes the top element from the stack and returns it. This function
assumes that the stack isn't empty.

### Container.Stack.push

`def (self, value)`

Adds `value` to the top of the stack.

### Container.Stack.top

`def (const self)`

Returns the stack's top element. This function assumes that the stack
isn't empty.

### Container.Stack.values

`null`

Internal values representation.

