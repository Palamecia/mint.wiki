# Module `container.linked-list`

## Description

`load container.linked-list`

This module provides the [Container.LinkedList](container.linked-list#ContainerLinkedList) class which store objects
with a constant insertion or removal time.

## Packages

* [[Container|Package Container]]

## Classes

### Container.LinkedList

This class creates a linked list which stores a liste of values and provides
an iterator-based access as well as constant time insertions and removals.

For most purposes, [Container.List](container.list#ContainerList) is the is the right class to use. If you
need a real linked list, with guarantees of constant time insertions in the
middle of the list and iterators to items rather than indexes, use
[Container.LinkedList](container.linked-list#ContainerLinkedList).

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `class` | [Node](#ContainerLinkedListNode) | This class store the context of a node of a `Container.LinkedList.Node.Contain`... |
| `const`  | [append](#ContainerLinkedListappend) | Inserts `value` at the end of the list.  |
| `const`  | [clear](#ContainerLinkedListclear) | Removes all the elements of the list.  |
| `const`  | [contains](#ContainerLinkedListcontains) | Returns `true` if the list contains `value`; otherwise returns `false`.  |
| `const`  | [count](#ContainerLinkedListcount) | Returns the number of occurrences of `value` in the list.  |
| `const`  | [data](#ContainerLinkedListdata) | Returns an `array` containing each elements of the list.  |
| `const`  | [delete](#ContainerLinkedListdelete) | Cleans up the list instance.  |
| `const`  | [each](#ContainerLinkedListeach) | Apply the `func` function to each elements of the list.  |
| `const`  | [first](#ContainerLinkedListfirst) | Returns the first element of the list. If the list is empty, `none` is returned.  |
| `const`  | [firstNode](#ContainerLinkedListfirstNode) | Returns the first node of the list. If the list is empty, `none` is returned.  |
| `const`  | [in](#ContainerLinkedListin) | Returns an `iterator` on the elements of the list.  |
| `const`  | [insertAfter](#ContainerLinkedListinsertAfter) | Inserts a new node storing the given `value` after the given `node`.  |
| `const`  | [insertBefore](#ContainerLinkedListinsertBefore) | Inserts a new node storing the given `value` before the given `node`.  |
| `const`  | [isEmpty](#ContainerLinkedListisEmpty) | Returns `true` if the list is empty; otherwise returns `false`.  |
| `const`  | [last](#ContainerLinkedListlast) | Returns the last element of the list. If the list is empty, `none` is returned.  |
| `const`  | [lastNode](#ContainerLinkedListlastNode) | Returns the last node of the list. If the list is empty, `none` is returned.  |
| `const`  | [moveAfter](#ContainerLinkedListmoveAfter) | Moves the `from` node after the `to` node.  |
| `const`  | [moveBefore](#ContainerLinkedListmoveBefore) | Moves the `from` node before the `to` node.  |
| `const`  | [new](#ContainerLinkedListnew) | Creates a new instance of `Container.LinkedList.Container.LinkedList`. If `values`... |
| `const`  | [nodeOf](#ContainerLinkedListnodeOf) | Returns the node of the first occurrence of `value` in the list, searching forw... |
| `const`  | [prepend](#ContainerLinkedListprepend) | Inserts `value` at the beginning of the list.  |
| `const`  | [remove](#ContainerLinkedListremove) | Removes the `node` element of the list and returns the next node.  |
| `const`  | [removeAll](#ContainerLinkedListremoveAll) | Removes all the occurences of `value` in the list.  |
| `const`  | [removeFirst](#ContainerLinkedListremoveFirst) | Removes the first element of the list.  |
| `const`  | [removeLast](#ContainerLinkedListremoveLast) | Removes the last element of the list.  |
| `const`  | [removeOne](#ContainerLinkedListremoveOne) | Removes the first occurence of `value` in the list.  |
| `const`  | [replace](#ContainerLinkedListreplace) | Replaces the `node` with a new node storing the given `value`.  |
| `const`  | [size](#ContainerLinkedListsize) | Returns the number of elements in the list.  |
| `const`  | [toArray](#ContainerLinkedListtoArray) | Converts the list to an `array`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `class` | [Data](#ContainerLinkedListData) | Internal root element data structure.  |
| `final`  | [root](#ContainerLinkedListroot) | Root element data.  |


### Container.LinkedList.Data

Internal root element data structure.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
|  | [back](#ContainerLinkedListDataback) | Last element of the list.  |
|  | [front](#ContainerLinkedListDatafront) | First element of the list.  |


### Container.LinkedList.Node

This class store the context of a node of a [Container.LinkedList](container.linked-list#ContainerLinkedList). It
can be retrieved with [Container.LinkedList.firstNode](container.linked-list#ContainerLinkedListfirstNode) or
[Container.LinkedList.lastNode](container.linked-list#ContainerLinkedListlastNode).

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [getNext](#ContainerLinkedListNodegetNext) | Returns the next node. If `self` is the last node, `none` is returned.  |
| `const`  | [getPrevious](#ContainerLinkedListNodegetPrevious) | Returns the previous node. If `self` is the first node, `none` is returned.  |
| `const`  | [getValue](#ContainerLinkedListNodegetValue) | Returns the value of the node.  |
| `const`  | [insertNext](#ContainerLinkedListNodeinsertNext) | Inserts a next node.  |
| `const`  | [insertPrevious](#ContainerLinkedListNodeinsertPrevious) | Inserts a previous node.  |
| `const`  | [new](#ContainerLinkedListNodenew) | Creates a new node storing `value` into the `list` context.  |
| `const`  | [remove](#ContainerLinkedListNoderemove) | Removes the node.  |
| `const`  | [replace](#ContainerLinkedListNodereplace) | Replaces the node.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [list](#ContainerLinkedListNodelist) | List element data  |
| `final`  | [next](#ContainerLinkedListNodenext) | Next node in the list  |
| `final`  | [prev](#ContainerLinkedListNodeprev) | Previous node in the list  |
| `final`  | [value](#ContainerLinkedListNodevalue) | Node value  |



## Descriptions

### Container.LinkedList.Data.back

`null`

Last element of the list.

### Container.LinkedList.Data.front

`null`

First element of the list.

### Container.LinkedList.Node.getNext

`def (const self)`

Returns the next node. If `self` is the last node, `none` is
returned.

### Container.LinkedList.Node.getPrevious

`def (const self)`

Returns the previous node. If `self` is the first node, `none` is
returned.

### Container.LinkedList.Node.getValue

`def (const self)`

Returns the value of the node.

### Container.LinkedList.Node.insertNext

`def (self, node)`

Inserts a next node.

### Container.LinkedList.Node.insertPrevious

`def (self, node)`

Inserts a previous node.

### Container.LinkedList.Node.list

`null`

List element data

### Container.LinkedList.Node.new

`def (self, list, value)`

Creates a new node storing `value` into the `list` context.

### Container.LinkedList.Node.next

`null`

Next node in the list

### Container.LinkedList.Node.prev

`null`

Previous node in the list

### Container.LinkedList.Node.remove

`def (self)`

Removes the node.

### Container.LinkedList.Node.replace

`def (self, node)`

Replaces the node.

### Container.LinkedList.Node.value

`none`

Node value

### Container.LinkedList.append

`def (self, value)`

Inserts `value` at the end of the list.

### Container.LinkedList.clear

`def (self)`

Removes all the elements of the list.

### Container.LinkedList.contains

`def (const self, value)`

Returns `true` if the list contains `value`; otherwise returns `false`.

### Container.LinkedList.count

`def (const self, value)`

Returns the number of occurrences of `value` in the list.

### Container.LinkedList.data

`def (const self)`

Returns an `array` containing each elements of the list.

### Container.LinkedList.delete

`def (self)`

Cleans up the list instance.

### Container.LinkedList.each

`def (const self, func)`

Apply the `func` function to each elements of the list.

### Container.LinkedList.first

`def (const self)`

Returns the first element of the list. If the list is empty, `none` is
returned.

### Container.LinkedList.firstNode

`def (const self)`

Returns the first node of the list. If the list is empty, `none` is
returned.

### Container.LinkedList.in

`def (const self)`

Returns an `iterator` on the elements of the list.

`def (const self, const value)`

Returns `true` if the list contains `value`; otherwise returns `false`.

### Container.LinkedList.insertAfter

`def (self, node, value)`

Inserts a new node storing the given `value` after the given `node`.

### Container.LinkedList.insertBefore

`def (self, node, value)`

Inserts a new node storing the given `value` before the given `node`.

### Container.LinkedList.isEmpty

`def (const self)`

Returns `true` if the list is empty; otherwise returns `false`.

### Container.LinkedList.last

`def (const self)`

Returns the last element of the list. If the list is empty, `none` is
returned.

### Container.LinkedList.lastNode

`def (const self)`

Returns the last node of the list. If the list is empty, `none` is
returned.

### Container.LinkedList.moveAfter

`def (self, from, to)`

Moves the `from` node after the `to` node.

### Container.LinkedList.moveBefore

`def (self, from, to)`

Moves the `from` node before the `to` node.

### Container.LinkedList.new

`def (self, values = [])`

Creates a new instance of [Container.LinkedList](container.linked-list#ContainerLinkedList). If `values` is given,
the list will be initialized with the given values.

### Container.LinkedList.nodeOf

`def (const self, value, from = none)`

Returns the node of the first occurrence of `value` in the list,
searching forward from node `from` if given or from the list beginning.
Returns `none` if no element matched.

### Container.LinkedList.prepend

`def (self, value)`

Inserts `value` at the beginning of the list.

### Container.LinkedList.remove

`def (self, node)`

Removes the `node` element of the list and returns the next node.

### Container.LinkedList.removeAll

`def (self, value)`

Removes all the occurences of `value` in the list.

### Container.LinkedList.removeFirst

`def (self)`

Removes the first element of the list.

### Container.LinkedList.removeLast

`def (self)`

Removes the last element of the list.

### Container.LinkedList.removeOne

`def (self, value)`

Removes the first occurence of `value` in the list.

### Container.LinkedList.replace

`def (self, node, value)`

Replaces the `node` with a new node storing the given `value`.

### Container.LinkedList.root

`null`

Root element data.

### Container.LinkedList.size

`def (const self)`

Returns the number of elements in the list.

### Container.LinkedList.toArray

`def (const self)`

Converts the list to an `array`.

