# Module

`load container.redblacktree`


This module provides the [[RedBlackTree|container.redblacktree#RedBlackTree]] class which is a low level class to
store and search ordered elements.


# Enums

## RedBlackTree.Color


The color of a node used to ensure that the tree remains approximately
balanced during insertions and deletions.


| Constant | Value | Description |
|----------|-------|-------------|
| [black](#RedBlackTreeColorblack) | `1` | The node is black. |
| [red](#RedBlackTreeColorred) | `0` | The node is red. |


# Classes

## RedBlackTree


This class create a self-balancing binary search tree. Each node stores a
[[RedBlackTree.Color|container.redblacktree#RedBlackTreeColor]], used to ensure that the tree remains approximately
balanced during insertions and deletions.

Each node of the tree store a key value. A `comparator` function must be
provided to the class instances to be used to sort keys. The values used
as key in the instances must provide the operator used by the function.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `enum` | [Color](#RedBlackTreeColor) | The color of a node used to ensure that the tree remains approximately balanc... |
| `-` `class` | [Node](#RedBlackTreeNode) |  |
| `-`  | [comparator](#RedBlackTreecomparator) |  |
| `+`  | [delete](#RedBlackTreedelete) | Cleans up the tree instance.  |
| `+`  | [each](#RedBlackTreeeach) | Apply the `func` function to each elements of the tree.  |
| `+`  | [find](#RedBlackTreefind) | Returns the value `key` in the tree. If `key` is not contained in the tree, ... |
| `+`  | [getComparator](#RedBlackTreegetComparator) | Returns the comparator function used by the tree.  |
| `+`  | [insert](#RedBlackTreeinsert) | Inserts `key` in the tree. If `key` is already contained in the tree, this me... |
| `+`  | [isEmpty](#RedBlackTreeisEmpty) | Returns `true` if the tree is empty; otherwise returns `false` .  |
| `+`  | [new](#RedBlackTreenew) | Creates a new instance of RedBlackTree. The `comparator` function can be over... |
| `+`  | [remove](#RedBlackTreeremove) | Removes the element associated to the specified `key` in the tree. If `key` i... |
| `-`  | [root](#RedBlackTreeroot) |  |

## RedBlackTree.Node



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [color](#RedBlackTreeNodecolor) |  |
| `-`  | [deleteCase1](#RedBlackTreeNodedeleteCase1) |  |
| `-`  | [deleteCase2](#RedBlackTreeNodedeleteCase2) |  |
| `-`  | [deleteCase3](#RedBlackTreeNodedeleteCase3) |  |
| `-`  | [deleteCase4](#RedBlackTreeNodedeleteCase4) |  |
| `-`  | [deleteCase5](#RedBlackTreeNodedeleteCase5) |  |
| `-`  | [deleteCase6](#RedBlackTreeNodedeleteCase6) |  |
| `+`  | [deleteOneChild](#RedBlackTreeNodedeleteOneChild) |  |
| `+`  | [each](#RedBlackTreeNodeeach) |  |
| `+`  | [find](#RedBlackTreeNodefind) |  |
| `+`  | [getGrandParent](#RedBlackTreeNodegetGrandParent) |  |
| `+`  | [getKey](#RedBlackTreeNodegetKey) |  |
| `+`  | [getParent](#RedBlackTreeNodegetParent) |  |
| `+`  | [getSibling](#RedBlackTreeNodegetSibling) |  |
| `+`  | [getUncle](#RedBlackTreeNodegetUncle) |  |
| `+`  | [insert](#RedBlackTreeNodeinsert) |  |
| `-`  | [insertCase1](#RedBlackTreeNodeinsertCase1) |  |
| `-`  | [insertCase2](#RedBlackTreeNodeinsertCase2) |  |
| `-`  | [insertCase3](#RedBlackTreeNodeinsertCase3) |  |
| `-`  | [insertCase4](#RedBlackTreeNodeinsertCase4) |  |
| `-`  | [insertCase4Step2](#RedBlackTreeNodeinsertCase4Step2) |  |
| `-`  | [insertRecurse](#RedBlackTreeNodeinsertRecurse) |  |
| `-`  | [insertRepairTree](#RedBlackTreeNodeinsertRepairTree) |  |
| `-`  | [key](#RedBlackTreeNodekey) |  |
| `-`  | [left](#RedBlackTreeNodeleft) |  |
| `+`  | [new](#RedBlackTreeNodenew) |  |
| `-`  | [parent](#RedBlackTreeNodeparent) |  |
| `+`  | [replaceChild](#RedBlackTreeNodereplaceChild) |  |
| `-`  | [right](#RedBlackTreeNoderight) |  |
| `+`  | [rotateLeft](#RedBlackTreeNoderotateLeft) |  |
| `+`  | [rotateRight](#RedBlackTreeNoderotateRight) |  |


# Descriptions

## RedBlackTree.Color.black

`1`

The node is black.

## RedBlackTree.Color.red

`0`

The node is red.

## RedBlackTree.Node.color

`none`



## RedBlackTree.Node.deleteCase1

`def (self)`



## RedBlackTree.Node.deleteCase2

`def (self)`



## RedBlackTree.Node.deleteCase3

`def (self)`



## RedBlackTree.Node.deleteCase4

`def (self)`



## RedBlackTree.Node.deleteCase5

`def (self)`



## RedBlackTree.Node.deleteCase6

`def (self)`



## RedBlackTree.Node.deleteOneChild

`def (self)`



## RedBlackTree.Node.each

`def (self, func)`



## RedBlackTree.Node.find

`def (self, key, comparator)`



## RedBlackTree.Node.getGrandParent

`def (self)`



## RedBlackTree.Node.getKey

`def (self)`



## RedBlackTree.Node.getParent

`def (self)`



## RedBlackTree.Node.getSibling

`def (self)`



## RedBlackTree.Node.getUncle

`def (self)`



## RedBlackTree.Node.insert

`def (self, node, comparator)`



## RedBlackTree.Node.insertCase1

`def (self)`



## RedBlackTree.Node.insertCase2

`def (self)`



## RedBlackTree.Node.insertCase3

`def (self)`



## RedBlackTree.Node.insertCase4

`def (self)`



## RedBlackTree.Node.insertCase4Step2

`def (self)`



## RedBlackTree.Node.insertRecurse

`def (self, node, comparator)`



## RedBlackTree.Node.insertRepairTree

`def (self)`



## RedBlackTree.Node.key

`none`



## RedBlackTree.Node.left

`null`



## RedBlackTree.Node.new

`def (self, color, key)`



## RedBlackTree.Node.parent

`null`



## RedBlackTree.Node.replaceChild

`def (self, child)`



## RedBlackTree.Node.right

`null`



## RedBlackTree.Node.rotateLeft

`def (self)`



## RedBlackTree.Node.rotateRight

`def (self)`



## RedBlackTree.comparator

`none`



## RedBlackTree.delete

`def (self)`


Cleans up the tree instance.


## RedBlackTree.each

`def (self, func)`


Apply the `func` function to each elements of the tree.


## RedBlackTree.find

`def (self, key)`


Returns the value `key` in the tree.

If `key` is not contained in the tree, `none` is returned instead.


## RedBlackTree.getComparator

`def (self)`


Returns the comparator function used by the tree.


## RedBlackTree.insert

`def (self, key)`


Inserts `key` in the tree. If `key` is already contained in the tree,
this method has no effect.


## RedBlackTree.isEmpty

`def (self)`


Returns `true` if the tree is empty; otherwise returns `false` .


## RedBlackTree.new

`def (self, comparator = hash_key_compare_operator)`


Creates a new instance of [[RedBlackTree|container.redblacktree#RedBlackTree]]. The `comparator` function can
be overloaded to change the key sorting behaviour of the tree. By
default, the same behaviour than the `hash` keys is used.


## RedBlackTree.remove

`def (self, key)`


Removes the element associated to the specified `key` in the tree.

If `key` is not contained in the tree, `false` is returned; otherwise
`true` is returned.


## RedBlackTree.root

`null`



