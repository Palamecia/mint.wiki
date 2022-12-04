# Module `container.set`

## Description

`load container.set`

This module provides the [Container.Set](container.set#ContainerSet) class which store unique objects
and provides fast lookup of a value.

## Packages

* [[Container|Package Container]]

## Classes

### Container.Set

This class create a set based on [Container.RedBlackTree](container.red-black-tree#ContainerRedBlackTree) which stores a liste
of unique values.

When iterating over a [Container.Set](container.set#ContainerSet), the elements are always sorted. A
`comparator` function must be provided to the class instances to be used to
sort values. The values inserted in the instances must provide the operator
used by the function.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [clear](#ContainerSetclear) | Removes all the elements of the set.  |
| `const`  | [each](#ContainerSeteach) | Apply the `func` function to each elements of the set.  |
| `const`  | [in](#ContainerSetin) | Returns an `iterator` on each element of the set.  |
| `const`  | [insert](#ContainerSetinsert) | Inserts `value` in the set. If `value` is already contained in the set, this meth... |
| `const`  | [isEmpty](#ContainerSetisEmpty) | Returns `true` if the set is empty; otherwise returns `false`.  |
| `const`  | [new](#ContainerSetnew) | Creates a new instance of `Container.Set.Container.Set`. If `values` is given, th... |
| `const`  | [remove](#ContainerSetremove) | Removes `value` from the set. If `value` is not contained in the set, `false` is re... |
| `const`  | [size](#ContainerSetsize) | Returns the number of elements in the set.  |
| `const`  | [toArray](#ContainerSettoArray) | Converts the set to an `array`.  |
| `const`  | [values](#ContainerSetvalues) | Returns an `array` containing each elements of the set.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [root](#ContainerSetroot) | Root element node.  |



## Descriptions

### Container.Set.clear

`def (self)`

Removes all the elements of the set.

### Container.Set.each

`def (const self, func)`

Apply the `func` function to each elements of the set.

### Container.Set.in

`def (const self)`

Returns an `iterator` on each element of the set.

`def (const self, const value)`

Returns `true` if the set contains the `value` value; otherwise returns
`false`.

### Container.Set.insert

`def (self, value)`

Inserts `value` in the set. If `value` is already contained in the set,
this method has no effect.

### Container.Set.isEmpty

`def (const self)`

Returns `true` if the set is empty; otherwise returns `false`.

### Container.Set.new

`def (self, values = (), comparator = hashKeyCompareOperator)`

Creates a new instance of [Container.Set](container.set#ContainerSet). If `values` is given, the set
will be initialized with the given values. The `comparator` function can
be overloaded to change the value sorting behaviour of the set. By default,
the same behaviour than the `hash` keys is used.

### Container.Set.remove

`def (self, value)`

Removes `value` from the set.

If `value` is not contained in the set, `false` is returned; otherwise
`true` is returned.

### Container.Set.root

`null`

Root element node.

### Container.Set.size

`def (const self)`

Returns the number of elements in the set.

### Container.Set.toArray

`def (const self)`

Converts the set to an `array`.

### Container.Set.values

`def (const self)`

Returns an `array` containing each elements of the set.

