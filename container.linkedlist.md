# Module

`load container.linkedlist`


This module provides the [[LinkedList|container.linkedlist#LinkedList]] class which store objects with a
constant insertion or removal time.


# Classes

## LinkedList


This class creates a linked list which stores a liste of values and provides
an iterator-based access as well as constant time insertions and removals.

For most purposes, [[List|container.list#List]] is the is the right class to use. If you need a real
linked list, with guarantees of constant time insertions in the middle of the
list and iterators to items rather than indexes, use [[LinkedList|container.linkedlist#LinkedList]].


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-` `class` | [Data](#LinkedListData) | Internal root element data structure. |
| `+` `class` | [Node](#LinkedListNode) | This class store the context of a node of a LinkedList. It can be retrieved w... |
| `+` `const`  | [append](#LinkedListappend) | Inserts `value` at the end of the list.  |
| `+` `const`  | [clear](#LinkedListclear) | Removes all the elements of the list.  |
| `+` `const`  | [contains](#LinkedListcontains) | Returns `true` if the list contains `value` ; otherwise returns `false` .  |
| `+` `const`  | [count](#LinkedListcount) | Returns the number of occurrences of `value` in the list.  |
| `+` `const`  | [data](#LinkedListdata) | Returns an `array` containing each elements of the list.  |
| `+` `const`  | [delete](#LinkedListdelete) | Cleans up the list instance.  |
| `+` `const`  | [each](#LinkedListeach) | Apply the `func` function to each elements of the list.  |
| `+` `const`  | [first](#LinkedListfirst) | Returns the first element of the list. If the list is empty, `none` is return... |
| `+` `const`  | [firstNode](#LinkedListfirstNode) | Returns the first node of the list. If the list is empty, `none` is returned.  |
| `+` `const`  | [in](#LinkedListin) | Returns an `iterator` on the elements of the list.  |
| `+` `const`  | [insertAfter](#LinkedListinsertAfter) | Inserts a new node storing the given `value` after the given `node` .  |
| `+` `const`  | [insertBefore](#LinkedListinsertBefore) | Inserts a new node storing the given `value` before the given `node` .  |
| `+` `const`  | [isEmpty](#LinkedListisEmpty) | Returns `true` if the list is empty; otherwise returns `false` .  |
| `+` `const`  | [last](#LinkedListlast) | Returns the last element of the list. If the list is empty, `none` is returned.  |
| `+` `const`  | [lastNode](#LinkedListlastNode) | Returns the last node of the list. If the list is empty, `none` is returned.  |
| `+` `const`  | [moveAfter](#LinkedListmoveAfter) | Moves the `from` node after the `to` node.  |
| `+` `const`  | [moveBefore](#LinkedListmoveBefore) | Moves the `from` node before the `to` node.  |
| `+` `const`  | [new](#LinkedListnew) | Creates a new instance of LinkedList. If `values` is given, the list will be ... |
| `+` `const`  | [nodeOf](#LinkedListnodeOf) | Returns the node of the first occurrence of `value` in the list, searching fo... |
| `+` `const`  | [prepend](#LinkedListprepend) | Inserts `value` at the beginning of the list.  |
| `+` `const`  | [remove](#LinkedListremove) | Removes the `node` element of the list and returns the next node.  |
| `+` `const`  | [removeAll](#LinkedListremoveAll) | Removes all the occurences of `value` in the list.  |
| `+` `const`  | [removeFirst](#LinkedListremoveFirst) | Removes the first element of the list.  |
| `+` `const`  | [removeLast](#LinkedListremoveLast) | Removes the last element of the list.  |
| `+` `const`  | [removeOne](#LinkedListremoveOne) | Removes the first occurence of `value` in the list.  |
| `+` `const`  | [replace](#LinkedListreplace) | Replaces the `node` with a new node storing the given `value` .  |
| `-`  | [root](#LinkedListroot) | Root element data. |
| `+` `const`  | [size](#LinkedListsize) | Returns the number of elements in the list.  |
| `+` `const`  | [toArray](#LinkedListtoArray) | Converts the list to an `array` .  |

## LinkedList.Data

Internal root element data structure.

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [back](#LinkedListDataback) | Last element of the list. |
| `+`  | [front](#LinkedListDatafront) | First element of the list. |

## LinkedList.Node


This class store the context of a node of a [[LinkedList|container.linkedlist#LinkedList]]. It can be
retrieved with [[LinkedList.firstNode|container.linkedlist#LinkedListfirstNode]] or [[LinkedList.lastNode|container.linkedlist#LinkedListlastNode]].


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [getNext](#LinkedListNodegetNext) | Returns the next node. If `self` is the last node, `none` is returned.  |
| `+` `const`  | [getPrevious](#LinkedListNodegetPrevious) | Returns the previous node. If `self` is the first node, `none` is returned.  |
| `+` `const`  | [getValue](#LinkedListNodegetValue) | Returns the value of the node.  |
| `+` `const`  | [insertNext](#LinkedListNodeinsertNext) | Inserts a next node.  |
| `+` `const`  | [insertPrevious](#LinkedListNodeinsertPrevious) | Inserts a previous node.  |
| `-`  | [list](#LinkedListNodelist) | List element data |
| `+` `const`  | [new](#LinkedListNodenew) | Creates a new node storing `value` into the `list` context.  |
| `-`  | [next](#LinkedListNodenext) | Next node in the list |
| `-`  | [prev](#LinkedListNodeprev) | Previous node in the list |
| `+` `const`  | [remove](#LinkedListNoderemove) | Removes the node.  |
| `+` `const`  | [replace](#LinkedListNodereplace) | Replaces the node.  |
| `-`  | [value](#LinkedListNodevalue) | Node value |


# Descriptions

## LinkedList.Data.back

`null`

Last element of the list.

## LinkedList.Data.front

`null`

First element of the list.

## LinkedList.Node.getNext

`def (const self)`


Returns the next node. If `self` is the last node, `none` is
returned.


## LinkedList.Node.getPrevious

`def (const self)`


Returns the previous node. If `self` is the first node, `none` is
returned.


## LinkedList.Node.getValue

`def (const self)`


Returns the value of the node.


## LinkedList.Node.insertNext

`def (self, node)`


Inserts a next node.


## LinkedList.Node.insertPrevious

`def (self, node)`


Inserts a previous node.


## LinkedList.Node.list

`null`

List element data

## LinkedList.Node.new

`def (self, list, value)`


Creates a new node storing `value` into the `list` context.


## LinkedList.Node.next

`null`

Next node in the list

## LinkedList.Node.prev

`null`

Previous node in the list

## LinkedList.Node.remove

`def (self)`


Removes the node.


## LinkedList.Node.replace

`def (self, node)`


Replaces the node.


## LinkedList.Node.value

`none`

Node value

## LinkedList.append

`def (self, value)`


Inserts `value` at the end of the list.


## LinkedList.clear

`def (self)`


Removes all the elements of the list.


## LinkedList.contains

`def (const self, value)`


Returns `true` if the list contains `value` ; otherwise returns `false` .


## LinkedList.count

`def (const self, value)`


Returns the number of occurrences of `value` in the list.


## LinkedList.data

`def (const self)`


Returns an `array` containing each elements of the list.


## LinkedList.delete

`def (self)`


Cleans up the list instance.


## LinkedList.each

`def (const self, func)`


Apply the `func` function to each elements of the list.


## LinkedList.first

`def (const self)`


Returns the first element of the list. If the list is empty, `none` is
returned.


## LinkedList.firstNode

`def (const self)`


Returns the first node of the list. If the list is empty, `none` is
returned.


## LinkedList.in

`def (const self)`


Returns an `iterator` on the elements of the list.


`def (const self, const value)`


Returns `true` if the list contains `value` ; otherwise returns `false` .


## LinkedList.insertAfter

`def (self, node, value)`


Inserts a new node storing the given `value` after the given `node` .


## LinkedList.insertBefore

`def (self, node, value)`


Inserts a new node storing the given `value` before the given `node` .


## LinkedList.isEmpty

`def (const self)`


Returns `true` if the list is empty; otherwise returns `false` .


## LinkedList.last

`def (const self)`


Returns the last element of the list. If the list is empty, `none` is
returned.


## LinkedList.lastNode

`def (const self)`


Returns the last node of the list. If the list is empty, `none` is
returned.


## LinkedList.moveAfter

`def (self, from, to)`


Moves the `from` node after the `to` node.


## LinkedList.moveBefore

`def (self, from, to)`


Moves the `from` node before the `to` node.


## LinkedList.new

`def (self, values = [])`


Creates a new instance of [[LinkedList|container.linkedlist#LinkedList]]. If `values` is given, the list will
be initialized with the given values.


## LinkedList.nodeOf

`def (const self, value, from = none)`


Returns the node of the first occurrence of `value` in the list,
searching forward from node `from` if given or from the list beginning.
Returns `none` if no element matched.


## LinkedList.prepend

`def (self, value)`


Inserts `value` at the beginning of the list.


## LinkedList.remove

`def (self, node)`


Removes the `node` element of the list and returns the next node.


## LinkedList.removeAll

`def (self, value)`


Removes all the occurences of `value` in the list.


## LinkedList.removeFirst

`def (self)`


Removes the first element of the list.


## LinkedList.removeLast

`def (self)`


Removes the last element of the list.


## LinkedList.removeOne

`def (self, value)`


Removes the first occurence of `value` in the list.


## LinkedList.replace

`def (self, node, value)`


Replaces the `node` with a new node storing the given `value` .


## LinkedList.root

`null`

Root element data.

## LinkedList.size

`def (const self)`


Returns the number of elements in the list.


## LinkedList.toArray

`def (const self)`


Converts the list to an `array` .


