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
| `-` `class` | [Data](#LinkedListData) |  |
| `+` `class` | [Node](#LinkedListNode) | This class store the context of a node of a LinkedList|container.linkedlist#L... |
| `+`  | [append](#LinkedListappend) | Inserts `value` at the end of the list.  |
| `+`  | [clear](#LinkedListclear) | Removes all the elements of the list.  |
| `+`  | [contains](#LinkedListcontains) | Returns `true` if the list contains `value` ; otherwise returns `false` .  |
| `+`  | [count](#LinkedListcount) | Returns the number of occurrences of `value` in the list.  |
| `+`  | [data](#LinkedListdata) | Returns an `array` containing each elements of the list.  |
| `+`  | [delete](#LinkedListdelete) | Cleans up the list instance.  |
| `+`  | [each](#LinkedListeach) | Apply the `func` function to each elements of the list.  |
| `+`  | [first](#LinkedListfirst) | Returns the first element of the list. If the list is empty, `none` is return... |
| `+`  | [firstNode](#LinkedListfirstNode) | Returns the first node of the list. If the list is empty, `none` is returned.  |
| `+`  | [in](#LinkedListin) | Returns an `iterator` on the elements of the list.  |
| `+`  | [insertAfter](#LinkedListinsertAfter) | Inserts a new node storing the given `value` after the given `node` .  |
| `+`  | [insertBefore](#LinkedListinsertBefore) | Inserts a new node storing the given `value` before the given `node` .  |
| `+`  | [isEmpty](#LinkedListisEmpty) | Returns `true` if the list is empty; otherwise returns `false` .  |
| `+`  | [last](#LinkedListlast) | Returns the last element of the list. If the list is empty, `none` is returned.  |
| `+`  | [lastNode](#LinkedListlastNode) | Returns the last node of the list. If the list is empty, `none` is returned.  |
| `+`  | [moveAfter](#LinkedListmoveAfter) | Moves the `from` node after the `to` node.  |
| `+`  | [moveBefore](#LinkedListmoveBefore) | Moves the `from` node before the `to` node.  |
| `+`  | [new](#LinkedListnew) | Creates a new instance of LinkedList. If `values` is given, the list will be ... |
| `+`  | [nodeOf](#LinkedListnodeOf) | Returns the node of the first occurrence of `value` in the list, searching fo... |
| `+`  | [prepend](#LinkedListprepend) | Inserts `value` at the beginning of the list.  |
| `+`  | [remove](#LinkedListremove) | Removes the `node` element of the list and returns the next node.  |
| `+`  | [removeAll](#LinkedListremoveAll) | Removes all the occurences of `value` in the list.  |
| `+`  | [removeFirst](#LinkedListremoveFirst) | Removes the first element of the list.  |
| `+`  | [removeLast](#LinkedListremoveLast) | Removes the last element of the list.  |
| `+`  | [removeOne](#LinkedListremoveOne) | Removes the first occurence of `value` in the list.  |
| `+`  | [replace](#LinkedListreplace) | Replaces the `node` with a new node storing the given `value` .  |
| `-`  | [root](#LinkedListroot) |  |
| `+`  | [size](#LinkedListsize) | Returns the number of elements in the list.  |
| `+`  | [toArray](#LinkedListtoArray) | Converts the list to an `array` .  |

## LinkedList.Data



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [back](#LinkedListDataback) |  |
| `+`  | [front](#LinkedListDatafront) |  |

## LinkedList.Node


This class store the context of a node of a [[LinkedList|container.linkedlist#LinkedList]]. It can be
retrieved with [[LinkedList.firstNode|container.linkedlist#LinkedListfirstNode]] or [[LinkedList.lastNode|container.linkedlist#LinkedListlastNode]].


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [getNext](#LinkedListNodegetNext) | Returns the next node. If `self` is the last node, `none` is returned.  |
| `+`  | [getPrevious](#LinkedListNodegetPrevious) | Returns the previous node. If `self` is the first node, `none` is returned.  |
| `+`  | [getValue](#LinkedListNodegetValue) | Returns the value of the node.  |
| `+`  | [insertNext](#LinkedListNodeinsertNext) | Inserts a next node.  |
| `+`  | [insertPrevious](#LinkedListNodeinsertPrevious) | Inserts a previous node.  |
| `-`  | [list](#LinkedListNodelist) |  |
| `+`  | [new](#LinkedListNodenew) | Creates a new node storing `value` into the `list` context.  |
| `-`  | [next](#LinkedListNodenext) |  |
| `-`  | [prev](#LinkedListNodeprev) |  |
| `+`  | [remove](#LinkedListNoderemove) | Removes the node.  |
| `+`  | [replace](#LinkedListNodereplace) | Replaces the node.  |
| `-`  | [value](#LinkedListNodevalue) |  |


# Descriptions

## LinkedList.Data.back

`null`



## LinkedList.Data.front

`null`



## LinkedList.Node.getNext

`def (self)`


Returns the next node. If `self` is the last node, `none` is
returned.


## LinkedList.Node.getPrevious

`def (self)`


Returns the previous node. If `self` is the first node, `none` is
returned.


## LinkedList.Node.getValue

`def (self)`


Returns the value of the node.


## LinkedList.Node.insertNext

`def (self, node)`


Inserts a next node.


## LinkedList.Node.insertPrevious

`def (self, node)`


Inserts a previous node.


## LinkedList.Node.list

`null`



## LinkedList.Node.new

`def (self, list, value)`


Creates a new node storing `value` into the `list` context.


## LinkedList.Node.next

`null`



## LinkedList.Node.prev

`null`



## LinkedList.Node.remove

`def (self)`


Removes the node.


## LinkedList.Node.replace

`def (self, node)`


Replaces the node.


## LinkedList.Node.value

`none`



## LinkedList.append

`def (self, value)`


Inserts `value` at the end of the list.


## LinkedList.clear

`def (self)`


Removes all the elements of the list.


## LinkedList.contains

`def (self, value)`


Returns `true` if the list contains `value` ; otherwise returns `false` .


## LinkedList.count

`def (self, value)`


Returns the number of occurrences of `value` in the list.


## LinkedList.data

`def (self)`


Returns an `array` containing each elements of the list.


## LinkedList.delete

`def (self)`


Cleans up the list instance.


## LinkedList.each

`def (self, func)`


Apply the `func` function to each elements of the list.


## LinkedList.first

`def (self)`


Returns the first element of the list. If the list is empty, `none` is
returned.


## LinkedList.firstNode

`def (self)`


Returns the first node of the list. If the list is empty, `none` is
returned.


## LinkedList.in

`def (self)`


Returns an `iterator` on the elements of the list.


`def (self, value)`


Returns `true` if the list contains `value` ; otherwise returns `false` .


## LinkedList.insertAfter

`def (self, node, value)`


Inserts a new node storing the given `value` after the given `node` .


## LinkedList.insertBefore

`def (self, node, value)`


Inserts a new node storing the given `value` before the given `node` .


## LinkedList.isEmpty

`def (self)`


Returns `true` if the list is empty; otherwise returns `false` .


## LinkedList.last

`def (self)`


Returns the last element of the list. If the list is empty, `none` is
returned.


## LinkedList.lastNode

`def (self)`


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

`def (self, value, from = none)`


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



## LinkedList.size

`def (self)`


Returns the number of elements in the list.


## LinkedList.toArray

`def (self)`


Converts the list to an `array` .


