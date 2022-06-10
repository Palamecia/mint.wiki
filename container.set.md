# Module

`load container.set`


This module provides the [[Set|container.set#Set]] class which store unique objects and provides
fast lookup of a value.


# Classes

## Set


This class create a set based on [[RedBlackTree|container.redblacktree#RedBlackTree]] which stores a liste
of unique values.

When iterating over a [[Set|container.set#Set]], the elements are always sorted. A `comparator`
function must be provided to the class instances to be used to sort values.
The values inserted in the instances must provide the operator used by the
function.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [clear](#Setclear) | Removes all the elements of the set.  |
| `+` `const`  | [each](#Seteach) | Apply the `func` function to each elements of the set.  |
| `+` `const`  | [in](#Setin) | Returns an `iterator` on each element of the set.  |
| `+` `const`  | [insert](#Setinsert) | Inserts `value` in the set. If `value` is already contained in the set, this ... |
| `+` `const`  | [isEmpty](#SetisEmpty) | Returns `true` if the set is empty; otherwise returns `false` .  |
| `+` `const`  | [new](#Setnew) | Creates a new instance of Set. If `values` is given, the set will be initiali... |
| `+` `const`  | [remove](#Setremove) | Removes `value` from the set. If `value` is not contained in the set, `false`... |
| `-`  | [root](#Setroot) | Root element node. |
| `+` `const`  | [size](#Setsize) | Returns the number of elements in the set.  |
| `+` `const`  | [toArray](#SettoArray) | Converts the set to an `array` .  |
| `+` `const`  | [values](#Setvalues) | Returns an `array` containing each elements of the set.  |


# Descriptions

## Set.clear

`def (self)`


Removes all the elements of the set.


## Set.each

`def (const self, func)`


Apply the `func` function to each elements of the set.


## Set.in

`def (const self)`


Returns an `iterator` on each element of the set.


`def (const self, const value)`


Returns `true` if the set contains the `value` value; otherwise returns
`false` .


## Set.insert

`def (self, value)`


Inserts `value` in the set. If `value` is already contained in the set,
this method has no effect.


## Set.isEmpty

`def (const self)`


Returns `true` if the set is empty; otherwise returns `false` .


## Set.new

`def (self, values = (), comparator = hashKeyCompareOperator)`


Creates a new instance of [[Set|container.set#Set]]. If `values` is given, the set will be
initialized with the given values. The `comparator` function can be
overloaded to change the value sorting behaviour of the set. By default,
the same behaviour than the `hash` keys is used.


## Set.remove

`def (self, value)`


Removes `value` from the set.

If `value` is not contained in the set, `false` is returned; otherwise
`true` is returned.


## Set.root

`null`

Root element node.

## Set.size

`def (const self)`


Returns the number of elements in the set.


## Set.toArray

`def (const self)`


Converts the set to an `array` .


## Set.values

`def (const self)`


Returns an `array` containing each elements of the set.


