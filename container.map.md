# Module

`load container.map`


This module provides the [[Map|container.map#Map]] class which store objects and provides fast
lookup of the value associated with a key.


# Classes

## Map


This class create a dictionary based on [[RedBlackTree|container.redblacktree#RedBlackTree]] which stores a liste
of values mapped to a key value.

When iterating over a [[Map|container.map#Map]], the elements are always sorted by key. A
`comparator` function must be provided to the class instances to be used to
sort keys. The values used as key in the instances must provide the operator
used by the function.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [!=](#Map-1) | Returns `true` if `other` is not equal to this dictionary; otherwise returns ... |
| `+` `const`  | [+](#Map-2) | Returns a dictionary which is the result of concatenating `self` and `value` ... |
| `+` `const`  | [==](#Map-3) | Returns `true` if `other` is equal to this dictionary; otherwise returns `fa`... |
| `-` `class` | [Node](#MapNode) | Internal node structure. |
| `+` `const`  | [[]](#Map-4) | Returns the value associated to the specified `key` in the dictionary. If `k`... |
| `+` `const`  | [[]=](#Map-5) | Replaces the value of the element associated to the specified `key` in the di... |
| `+` `const`  | [clear](#Mapclear) | Removes all the elements of the dictionary.  |
| `+` `const`  | [contains](#Mapcontains) | Returns `true` if the dictionary contains the `key` key element; otherwise re... |
| `+` `const`  | [count](#Mapcount) | Returns the number of occurrences of the value `value` in the dictionary.  |
| `+` `const`  | [data](#Mapdata) | Returns an `hash` containing each elements of the dictionary.  |
| `+` `const`  | [each](#Mapeach) | Apply the `func` function to each elements of the dictionary. If `func` can t... |
| `+` `const`  | [get](#Mapget) | Returns the value associated to the specified `key` in the dictionary. If `k`... |
| `+` `const`  | [in](#Mapin) | Returns an `iterator` on each element of the dictionary. The elements are pro... |
| `+` `const`  | [insert](#Mapinsert) | Inserts `value` in the dictionary associated with the specified `key` . If ``... |
| `+` `const`  | [isEmpty](#MapisEmpty) | Returns `true` if the dictionary is empty; otherwise returns `false` .  |
| `+` `const`  | [items](#Mapitems) | Returns an `array` containing each elements of the dictionary. The elements a... |
| `+` `const`  | [keys](#Mapkeys) | Returns an `array` containing each keys of the dictionary.  |
| `+` `const`  | [new](#Mapnew) | Creates a new instance of Map. If `values` is given, the dictionary will be i... |
| `+` `const`  | [remove](#Mapremove) | Removes the element associated to the specified `key` in the dictionary. If ... |
| `-`  | [root](#Maproot) | Root element node. |
| `+` `const`  | [set](#Mapset) | Replaces the value of the element associated to the specified `key` in the di... |
| `+` `const`  | [size](#Mapsize) | Returns the number of elements in the dictionary.  |
| `+` `const`  | [toArray](#MaptoArray) | Converts the dictionary to an `array` . Same as keys.  |
| `+` `const`  | [toHash](#MaptoHash) | Converts the dictionary to an `hash` . Same as data.  |
| `+` `const`  | [values](#Mapvalues) | Returns an `array` containing each values of the dictionary.  |

## Map.Node

Internal node structure.

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `class` | [Comparator](#MapNodeComparator) | Internal node comparison strategy. |
| `+`  | [key](#MapNodekey) | Node key value. |
| `+` `const`  | [new](#MapNodenew) | Creates a new node with the givens `key` and `value` . |
| `+`  | [value](#MapNodevalue) | Node mapped value. |

## Map.Node.Comparator

Internal node comparison strategy.

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [()](#MapNodeComparator-1) | Returns `true` if `left` is before `right` ; otherwise returns `false` . |
| `-`  | [comparator](#MapNodeComparatorcomparator) | Comparison function. |
| `+` `const`  | [getComparator](#MapNodeComparatorgetComparator) | Returns the comparison function used by the strategy. |
| `+` `const`  | [new](#MapNodeComparatornew) | Creates a new comparator using the given `comparator` function. |


# Descriptions

## Map.!=

`def (const self, const other)`


Returns `true` if `other` is not equal to this dictionary; otherwise
returns `false` .

Two dictionaries are considered equal if they contain the same keys
associated to the same value.

This function requires the values to have an implementation of the `!=`
operator. The keys are compared using the `comparator` function.


## Map.+

`def (self, value)`


Returns a dictionary which is the result of concatenating `self` and
`value` . The created dictionary use the `comparator` function of `self` .
If a key is contained in both `self` and `value` , the element of `self`
is used.


## Map.==

`def (const self, const other)`


Returns `true` if `other` is equal to this dictionary; otherwise returns
`false` .

Two dictionaries are considered equal if they contain the same keys
associated to the same value.

This function requires the values to have an implementation of the `!=`
operator. The keys are compared using the `comparator` function.


## Map.Node.Comparator.()

`def (self, left, right)`

Returns `true` if `left` is before `right` ; otherwise returns `false` .

## Map.Node.Comparator.comparator

`null`

Comparison function.

## Map.Node.Comparator.getComparator

`def (const self)`

Returns the comparison function used by the strategy.

## Map.Node.Comparator.new

`def (self, comparator)`

Creates a new comparator using the given `comparator` function.

## Map.Node.key

`none`

Node key value.

## Map.Node.new

`def (self, key, value = none)`

Creates a new node with the givens `key` and `value` .

## Map.Node.value

`none`

Node mapped value.

## Map.[]

`def (const self, key)`


Returns the value associated to the specified `key` in the dictionary.

If `key` is not contained in the dictionary, an instance of [[InvalidKey|exception.container#InvalidKey]]
is raised.


## Map.[]=

`def (self, key, value)`


Replaces the value of the element associated to the specified `key` in
the dictionary with the value provided by `value` .

If `key` is not contained in the dictionary, a new entry is created with
the givens `key` and `value` .


## Map.clear

`def (self)`


Removes all the elements of the dictionary.


## Map.contains

`def (const self, key)`


Returns `true` if the dictionary contains the `key` key element; otherwise
returns `false` .


## Map.count

`def (const self, value)`


Returns the number of occurrences of the value `value` in the dictionary.


## Map.data

`def (const self)`


Returns an `hash` containing each elements of the dictionary.


## Map.each

`def (const self, func)`


Apply the `func` function to each elements of the dictionary.

If `func` can take two parameters, the key is passed as first parameter
and the value as second parameter; otherwise the key and value of the
element are passed using an `iterator` .


## Map.get

`def (const self, key, default_value = none)`


Returns the value associated to the specified `key` in the dictionary.

If `key` is not contained in the dictionary, the value of `default_value`
is returned instead.


## Map.in

`def (const self)`


Returns an `iterator` on each element of the dictionary. The elements are
provided by an `iterator` with the key as first element and the value as
second element.


`def (const self, const key)`


Returns `true` if the dictionary contains the `key` key element; otherwise
returns `false` .


## Map.insert

`def (self, key, value)`


Inserts `value` in the dictionary associated with the specified `key` .
If `key` is already contained in the dictionary, this method has no
effect.


## Map.isEmpty

`def (const self)`


Returns `true` if the dictionary is empty; otherwise returns `false` .


## Map.items

`def (const self)`


Returns an `array` containing each elements of the dictionary. The
elements are represented by an `iterator` on the key and the value.


## Map.keys

`def (const self)`


Returns an `array` containing each keys of the dictionary.


## Map.new

`def (self, values = {}, comparator = hashKeyCompareOperator)`


Creates a new instance of [[Map|container.map#Map]]. If `values` is given, the dictionary
will be initialized with the given values. The `comparator` function can
be overloaded to change the key sorting behaviour of the dictionary. By
default, the same behaviour than the `hash` is used.


## Map.remove

`def (self, key)`


Removes the element associated to the specified `key` in the dictionary.

If `key` is not contained in the dictionary, `false` is returned; otherwise
`true` is returned.


## Map.root

`null`

Root element node.

## Map.set

`def (self, key, value)`


Replaces the value of the element associated to the specified `key` in
the dictionary with the value provided by `value` .

If `key` is not contained in the dictionary, a new entry is created with
the givens `key` and `value` .


## Map.size

`def (const self)`


Returns the number of elements in the dictionary.


## Map.toArray

`def (const self)`


Converts the dictionary to an `array` .

Same as [keys](#Mapkeys).


## Map.toHash

`def (const self)`


Converts the dictionary to an `hash` .

Same as [data](#Mapdata).


## Map.values

`def (const self)`


Returns an `array` containing each values of the dictionary.


