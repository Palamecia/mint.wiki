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
| `+`  | [!=](#Map-1) | Returns `true` if `other` is not equal to this dictionary; otherwise returns ... |
| `+`  | [+](#Map-2) | Returns a dictionary which is the result of concatenating `self` and `value` ... |
| `+`  | [==](#Map-3) | Returns `true` if `other` is equal to this dictionary; otherwise returns `fa`... |
| `-` `class` | [Item](#MapItem) |  |
| `+`  | [[]](#Map-4) | Returns the value associated to the specified `key` in the dictionary. If `k`... |
| `+`  | [[]=](#Map-5) | Replaces the value of the element associated to the specified `key` in the di... |
| `+`  | [clear](#Mapclear) | Removes all the elements of the dictionary.  |
| `+`  | [contains](#Mapcontains) | Returns `true` if the dictionary contains the `key` key element; otherwise re... |
| `+`  | [count](#Mapcount) | Returns the number of occurrences of the value `value` in the dictionary.  |
| `+`  | [data](#Mapdata) | Returns an `hash` containing each elements of the dictionary.  |
| `+`  | [each](#Mapeach) | Apply the `func` function to each elements of the dictionary. If `func` can t... |
| `+`  | [get](#Mapget) | Returns the value associated to the specified `key` in the dictionary. If `k`... |
| `+`  | [in](#Mapin) | Returns an `iterator` on each element of the dictionary. The elements are pro... |
| `+`  | [insert](#Mapinsert) | Inserts `value` in the dictionary associated with the specified `key` . If ``... |
| `+`  | [isEmpty](#MapisEmpty) | Returns `true` if the dictionary is empty; otherwise returns `false` .  |
| `+`  | [items](#Mapitems) | Returns an `array` containing each elements of the dictionary. The elements a... |
| `+`  | [keys](#Mapkeys) | Returns an `array` containing each keys of the dictionary.  |
| `+`  | [new](#Mapnew) | Creates a new instance of Map. If `values` is given, the dictionary will be i... |
| `+`  | [remove](#Mapremove) | Removes the element associated to the specified `key` in the dictionary. If ... |
| `-`  | [root](#Maproot) |  |
| `+`  | [set](#Mapset) | Replaces the value of the element associated to the specified `key` in the di... |
| `+`  | [size](#Mapsize) | Returns the number of elements in the dictionary.  |
| `+`  | [toArray](#MaptoArray) | Converts the dictionary to an `array` . Same as keys.  |
| `+`  | [toHash](#MaptoHash) | Converts the dictionary to an `hash` . Same as data.  |
| `+`  | [values](#Mapvalues) | Returns an `array` containing each values of the dictionary.  |

## Map.Item



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `class` | [Comparator](#MapItemComparator) |  |
| `+`  | [key](#MapItemkey) |  |
| `+`  | [new](#MapItemnew) |  |
| `+`  | [value](#MapItemvalue) |  |

## Map.Item.Comparator



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [()](#MapItemComparator-1) |  |
| `-`  | [comparator](#MapItemComparatorcomparator) |  |
| `+`  | [getComparator](#MapItemComparatorgetComparator) |  |
| `+`  | [new](#MapItemComparatornew) |  |


# Descriptions

## Map.!=

`def (self, other)`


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

`def (self, other)`


Returns `true` if `other` is equal to this dictionary; otherwise returns
`false` .

Two dictionaries are considered equal if they contain the same keys
associated to the same value.

This function requires the values to have an implementation of the `!=`
operator. The keys are compared using the `comparator` function.


## Map.Item.Comparator.()

`def (self, left, right)`



## Map.Item.Comparator.comparator

`null`



## Map.Item.Comparator.getComparator

`def (self)`



## Map.Item.Comparator.new

`def (self, comparator)`



## Map.Item.key

`none`



## Map.Item.new

`def (self, key, value = none)`



## Map.Item.value

`none`



## Map.[]

`def (self, key)`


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

`def (self, key)`


Returns `true` if the dictionary contains the `key` key element; otherwise
returns `false` .


## Map.count

`def (self, value)`


Returns the number of occurrences of the value `value` in the dictionary.


## Map.data

`def (self)`


Returns an `hash` containing each elements of the dictionary.


## Map.each

`def (self, func)`


Apply the `func` function to each elements of the dictionary.

If `func` can take two parameters, the key is passed as first parameter
and the value as second parameter; otherwise the key and value of the
element are passed using an `iterator` .


## Map.get

`def (self, key, default_value = none)`


Returns the value associated to the specified `key` in the dictionary.

If `key` is not contained in the dictionary, the value of `default_value`
is returned instead.


## Map.in

`def (self)`


Returns an `iterator` on each element of the dictionary. The elements are
provided by an `iterator` with the key as first element and the value as
second element.


`def (self, key)`


Returns `true` if the dictionary contains the `key` key element; otherwise
returns `false` .


## Map.insert

`def (self, key, value)`


Inserts `value` in the dictionary associated with the specified `key` .
If `key` is already contained in the dictionary, this method has no
effect.


## Map.isEmpty

`def (self)`


Returns `true` if the dictionary is empty; otherwise returns `false` .


## Map.items

`def (self)`


Returns an `array` containing each elements of the dictionary. The
elements are represented by an `iterator` on the key and the value.


## Map.keys

`def (self)`


Returns an `array` containing each keys of the dictionary.


## Map.new

`def (self, values = {}, comparator = hash_key_compare_operator)`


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



## Map.set

`def (self, key, value)`


Replaces the value of the element associated to the specified `key` in
the dictionary with the value provided by `value` .

If `key` is not contained in the dictionary, a new entry is created with
the givens `key` and `value` .


## Map.size

`def (self)`


Returns the number of elements in the dictionary.


## Map.toArray

`def (self)`


Converts the dictionary to an `array` .

Same as [keys](#Mapkeys).


## Map.toHash

`def (self)`


Converts the dictionary to an `hash` .

Same as [data](#Mapdata).


## Map.values

`def (self)`


Returns an `array` containing each values of the dictionary.


