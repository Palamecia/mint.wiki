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
| [Black](#RedBlackTreeColorBlack) | `1` | The node is black. |
| [Red](#RedBlackTreeColorRed) | `0` | The node is red. |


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
| `-` `class` | [Node](#RedBlackTreeNode) | This class describe a node of the tree. A node store a color and a key value.  |
| `-`  | [comparator](#RedBlackTreecomparator) | Internal comparator function. |
| `+` `const`  | [delete](#RedBlackTreedelete) | Cleans up the tree instance.  |
| `+` `const`  | [each](#RedBlackTreeeach) | Apply the `func` function to each elements of the tree.  |
| `+` `const`  | [find](#RedBlackTreefind) | Returns the value `key` in the tree. If `key` is not contained in the tree, ... |
| `+` `const`  | [getComparator](#RedBlackTreegetComparator) | Returns the comparator function used by the tree.  |
| `+` `const`  | [insert](#RedBlackTreeinsert) | Inserts `key` in the tree. If `key` is already contained in the tree, this me... |
| `+` `const`  | [isEmpty](#RedBlackTreeisEmpty) | Returns `true` if the tree is empty; otherwise returns `false` .  |
| `+` `const`  | [new](#RedBlackTreenew) | Creates a new instance of RedBlackTree. The `comparator` function can be over... |
| `+` `const`  | [remove](#RedBlackTreeremove) | Removes the element associated to the specified `key` in the tree. If `key` i... |
| `-`  | [root](#RedBlackTreeroot) | Internal root node. |

## RedBlackTree.Node


This class describe a node of the tree. A node store a color and a key
value.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [color](#RedBlackTreeNodecolor) | Internal color. |
| `-` `const`  | [deleteCase1](#RedBlackTreeNodedeleteCase1) | Repaires after deletion case 1 : if the current node is the new root then we ... |
| `-` `const`  | [deleteCase2](#RedBlackTreeNodedeleteCase2) | Repaires after deletion case 2 : the current node's sibling is **red**. The c... |
| `-` `const`  | [deleteCase3](#RedBlackTreeNodedeleteCase3) | Repaires after deletion case 3 : if the parent node, sibling node and sibling... |
| `-` `const`  | [deleteCase4](#RedBlackTreeNodedeleteCase4) | Repaires after deletion case 4 : if the sibling node and sibling children are... |
| `-` `const`  | [deleteCase5](#RedBlackTreeNodedeleteCase5) | Repaires after deletion case 5 : if the sibling node is **black**, the siblin... |
| `-` `const`  | [deleteCase6](#RedBlackTreeNodedeleteCase6) | Repaires after deletion case 6 : the sibling node is **black**, the sibling n... |
| `+` `const`  | [deleteOneChild](#RedBlackTreeNodedeleteOneChild) | Deletes the last child of this node.  |
| `+` `const`  | [each](#RedBlackTreeNodeeach) | Applies recursively the `func` function to the key value of each node.  |
| `+` `const`  | [find](#RedBlackTreeNodefind) | Searchs recursively for a node with a key value that match `key` using the ``... |
| `+` `const`  | [getGrandParent](#RedBlackTreeNodegetGrandParent) | Returns the parent of this node's parent or `null` if this node or his parent... |
| `+` `const`  | [getKey](#RedBlackTreeNodegetKey) | Returns the key value of the node.  |
| `+` `const`  | [getParent](#RedBlackTreeNodegetParent) | Returns the parent node of the node or `null` if the node is the root node.  |
| `+` `const`  | [getSibling](#RedBlackTreeNodegetSibling) | Returns the sibling node of this node or `null` if this node has no sibling. ... |
| `+` `const`  | [getUncle](#RedBlackTreeNodegetUncle) | Returns the uncle node of this node or `null` if this node has no uncle. The ... |
| `+` `const`  | [insert](#RedBlackTreeNodeinsert) | Inserts the `node` new node under this node. The `comparator` function is use... |
| `-` `const`  | [insertCase1](#RedBlackTreeNodeinsertCase1) | Repaires after insertion case 1 : the current node is the root of the tree. T... |
| `-` `const`  | [insertCase2](#RedBlackTreeNodeinsertCase2) | Repaires after insertion case 2 : the current node parent is **balck**, then ... |
| `-` `const`  | [insertCase3](#RedBlackTreeNodeinsertCase3) | Repaires after insertion case 3 : the current node's parent is **red**. The c... |
| `-` `const`  | [insertCase4](#RedBlackTreeNodeinsertCase4) | Repaires after insertion case 4 : if the uncle is **black**, a rotation must ... |
| `-` `const`  | [insertCase5](#RedBlackTreeNodeinsertCase5) | Repaires after insertion case 5 : the parent must be swapped with the grand-p... |
| `-` `const`  | [insertRecurse](#RedBlackTreeNodeinsertRecurse) | Tries recursively to insert the `node` new node in the tree using the `compa`... |
| `-` `const`  | [insertRepairTree](#RedBlackTreeNodeinsertRepairTree) | Repaires the tree after an insertion.  |
| `-`  | [key](#RedBlackTreeNodekey) | Internal key value. |
| `-`  | [left](#RedBlackTreeNodeleft) | Internal left child node. |
| `+` `const`  | [new](#RedBlackTreeNodenew) | Creates a new node with the color `color` and the value `key` .  |
| `-`  | [parent](#RedBlackTreeNodeparent) | Internal parent node. |
| `+` `const`  | [replaceChild](#RedBlackTreeNodereplaceChild) | Replaces this node by child.  |
| `-`  | [right](#RedBlackTreeNoderight) | Internal right child node. |
| `+` `const`  | [rotateLeft](#RedBlackTreeNoderotateLeft) | Rotates the node to the left.  |
| `+` `const`  | [rotateRight](#RedBlackTreeNoderotateRight) | Rotates the node to the right.  |


# Descriptions

## RedBlackTree.Color.Black

`1`

The node is black.

## RedBlackTree.Color.Red

`0`

The node is red.

## RedBlackTree.Node.color

`none`

Internal color.

## RedBlackTree.Node.deleteCase1

`def (self)`


Repaires after deletion case 1 : if the current node is the new root
then we are done; otherwise [deleteCase2](#RedBlackTreeNodedeleteCase2) must be executed.


## RedBlackTree.Node.deleteCase2

`def (self)`


Repaires after deletion case 2 : the current node's sibling is **red**.
The color of the parent node and the sibling node must be reversed
and the parent must be rotated left turning the sibling into node's
grand-parent. The resulting subtree has a path short one black node so
[deleteCase3](#RedBlackTreeNodedeleteCase3) must be executed.


## RedBlackTree.Node.deleteCase3

`def (self)`


Repaires after deletion case 3 : if the parent node, sibling node and
sibling children are both **black**, the sibling color is changed into
**red** and [deleteCase3](#RedBlackTreeNodedeleteCase3) is applied to parent node; otherwise
[deleteCase4](#RedBlackTreeNodedeleteCase4) must be executed.


## RedBlackTree.Node.deleteCase4

`def (self)`


Repaires after deletion case 4 : if the sibling node and sibling
children are both **black** but the parent node is **red**, the
sibling node's and parent node's color must be swapped; otherwise
[deleteCase5](#RedBlackTreeNodedeleteCase5) must be executed.


## RedBlackTree.Node.deleteCase5

`def (self)`


Repaires after deletion case 5 : if the sibling node is **black**,
the sibling node's left child is **red**, the sibling node's right
child is **black** and the current node is the left child of its parent,
the sibling node must be rotated right, so that the sibling node's
left child becomes the sibling node's parent and the current node's
new sibling. The color of the sibling node and its new parent must then
be exchanged. In any case, [deleteCase6](#RedBlackTreeNodedeleteCase6) must be executed.


## RedBlackTree.Node.deleteCase6

`def (self)`


Repaires after deletion case 6 : the sibling node is **black**, the
sibling node's right child is **red**.

If the current node is the left child of its parent, the parent node
must be rotated left, so that the sibling node becomes the parent of
the parent node and the sibling node's right child. The color of the
parent node and the sibling node must then be exchanged and the sibling
node's right child must be turned **black**.

If the current node is the right child of its parent, the parent node
must be rotated right. The color of the parent node and the sibling
node must then be exchanged and the sibling node's left child must be
turned **black**.


## RedBlackTree.Node.deleteOneChild

`def (self)`


Deletes the last child of this node.


## RedBlackTree.Node.each

`def (const self, func)`


Applies recursively the `func` function to the key value of each
node.


## RedBlackTree.Node.find

`def (const self, key, comparator)`


Searchs recursively for a node with a key value that match `key`
using the `comparator` function. The `comparator` function must
return `true` if the first parameter value is less tahn the second
parameter value.

Returns the first node that have a match or `none` if no node was
found.


## RedBlackTree.Node.getGrandParent

`def (const self)`


Returns the parent of this node's parent or `null` if this node or his
parent is the root node.


## RedBlackTree.Node.getKey

`def (const self)`


Returns the key value of the node.


## RedBlackTree.Node.getParent

`def (const self)`


Returns the parent node of the node or `null` if the node is the root
node.


## RedBlackTree.Node.getSibling

`def (const self)`


Returns the sibling node of this node or `null` if this node has no
sibling. The sibling node is the other child node of this node
parent.


## RedBlackTree.Node.getUncle

`def (const self)`


Returns the uncle node of this node or `null` if this node has no
uncle. The uncle node is the other child node of the parent node
of this node's parent.


## RedBlackTree.Node.insert

`def (self, node, comparator)`


Inserts the `node` new node under this node. The `comparator`
function is used to sort the newly inserted node.

Returns the new root node of the tree.


## RedBlackTree.Node.insertCase1

`def (self)`


Repaires after insertion case 1 : the current node is the root of the
tree. The only correction to apply is to set the node's color to
**black**.


## RedBlackTree.Node.insertCase2

`def (self)`


Repaires after insertion case 2 : the current node parent is **balck**,
then the tree is valid.


## RedBlackTree.Node.insertCase3

`def (self)`


Repaires after insertion case 3 : the current node's parent is **red**.
The correction to apply denpend on the uncle node's color : if it is
**red**, then the parent node and the uncle node should be **black**
and the grand-parent (that was necessarily black) should be **red**.
This change could however have created a new violation in the tree.
The grand-parent must now be repaired.


## RedBlackTree.Node.insertCase4

`def (self)`


Repaires after insertion case 4 : if the uncle is **black**, a rotation
must be applied depending on the inserted node parent and grand-parent
and [insertCase5](#RedBlackTreeNodeinsertCase5) must be executed.


## RedBlackTree.Node.insertCase5

`def (self)`


Repaires after insertion case 5 : the parent must be swapped with the
grand-parent and the grand-parent with the uncle. The parent become
**red** and the tree is repaired.


## RedBlackTree.Node.insertRecurse

`def (self, node, comparator)`


Tries recursively to insert the `node` new node in the tree
using the `comparator` function. The `comparator` function must
return `true` if the first parameter value is less tahn the second
parameter value.

Returns `true` if the node can be inserted in the tree; otherwise
returns `false` and the node is not inserted.


## RedBlackTree.Node.insertRepairTree

`def (self)`


Repaires the tree after an insertion.


## RedBlackTree.Node.key

`none`

Internal key value.

## RedBlackTree.Node.left

`null`

Internal left child node.

## RedBlackTree.Node.new

`def (self, color, key)`


Creates a new node with the color `color` and the value `key` .


## RedBlackTree.Node.parent

`null`

Internal parent node.

## RedBlackTree.Node.replaceChild

`def (self, child)`


Replaces this node by child.


## RedBlackTree.Node.right

`null`

Internal right child node.

## RedBlackTree.Node.rotateLeft

`def (self)`


Rotates the node to the left.


## RedBlackTree.Node.rotateRight

`def (self)`


Rotates the node to the right.


## RedBlackTree.comparator

`none`

Internal comparator function.

## RedBlackTree.delete

`def (self)`


Cleans up the tree instance.


## RedBlackTree.each

`def (const self, func)`


Apply the `func` function to each elements of the tree.


## RedBlackTree.find

`def (const self, key)`


Returns the value `key` in the tree.

If `key` is not contained in the tree, `none` is returned instead.


## RedBlackTree.getComparator

`def (const self)`


Returns the comparator function used by the tree.


## RedBlackTree.insert

`def (self, key)`


Inserts `key` in the tree. If `key` is already contained in the tree,
this method has no effect.


## RedBlackTree.isEmpty

`def (const self)`


Returns `true` if the tree is empty; otherwise returns `false` .


## RedBlackTree.new

`def (self, comparator = hashKeyCompareOperator)`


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

Internal root node.

