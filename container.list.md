# Module `container.list`

## Description

`load container.list`

This module provides the [Container.List](container.list#ContainerList) class which store objects sequentially
in memory.

## Packages

* [[Container|Package Container]]

## Classes

### Container.List

This class creates a list which stores a liste of values and provides an
indexes based access and always stores its items sequentially in memory.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!=](#ContainerList-1) | Returns `true` if `other` is not equal to this list; otherwise returns `false`. Two... |
| `const`  | [&](#ContainerList-2) | Returns a list corresponding to the intersection `self` and `value`.  |
| `const`  | [*](#ContainerList-3) | Returns a list with each elements of this list repeated `value` times.  |
| `const`  | [+](#ContainerList-4) | Returns a list which is the result of concatenating `self` and `value`.  |
| `const`  | [-](#ContainerList-) | Returns a list with each occurence of `value` removed.  |
| `const`  | [<<](#ContainerList-5) | Appends `value` to the list and returns `self`.  |
| `const`  | [==](#ContainerList-6) | Returns `true` if `other` is equal to this list; otherwise returns `false`. Two lis... |
| `const`  | [[]](#ContainerList-7) | Returns the elements at the specified `index` in the list. If `index` is negative... |
| `const`  | [[]=](#ContainerList-8) | Replace the elements at the specified `index` in the list with the elements of ``... |
| `const`  | [append](#ContainerListappend) | Inserts `value` at the end of the list.  |
| `const`  | [clear](#ContainerListclear) | Removes all the elements of the list.  |
| `const`  | [contains](#ContainerListcontains) | Returns `true` if the list contains `value`; otherwise returns `false`.  |
| `const`  | [count](#ContainerListcount) | Returns the number of occurrences of `value` in the list.  |
| `const`  | [data](#ContainerListdata) | Returns an `array` containing each elements of the list.  |
| `const`  | [each](#ContainerListeach) | Apply the `func` function to each elements of the list.  |
| `const`  | [first](#ContainerListfirst) | Returns the first element of the list. If the list is empty, an instance of `C`... |
| `const`  | [in](#ContainerListin) | Returns an `iterator` on the elements of the list.  |
| `const`  | [indexOf](#ContainerListindexOf) | Returns the index position of the first occurrence of `value` in the list, sear... |
| `const`  | [insert](#ContainerListinsert) | Inserts `value` in the list at the specified `index`.  If `index` is negative, the ... |
| `const`  | [isEmpty](#ContainerListisEmpty) | Returns `true` if the list is empty; otherwise returns `false`.  |
| `const`  | [last](#ContainerListlast) | Returns the last element of the list. If the list is empty, an instance of `Co`... |
| `const`  | [lastIndexOf](#ContainerListlastIndexOf) | Returns the index position of the last occurrence of `value` in the list, searc... |
| `const`  | [move](#ContainerListmove) | Moves the element at index position `from` to index position `to`.  |
| `const`  | [new](#ContainerListnew) | Creates a new instance of `Container.List.Container.List`. If `values` is given, the... |
| `const`  | [prepend](#ContainerListprepend) | Inserts `value` at the beginning of the list.  |
| `const`  | [remove](#ContainerListremove) | Removes the element at the given `index` in the list.  |
| `const`  | [removeAll](#ContainerListremoveAll) | Removes all the occurences of `value` in the list.  |
| `const`  | [removeOne](#ContainerListremoveOne) | Removes the first occurence of `value` in the list.  |
| `const`  | [replace](#ContainerListreplace) | Replace the elements at the specified `index` in the list with the elements of ``... |
| `const`  | [size](#ContainerListsize) | Returns the number of elements in the list.  |
| `const`  | [toArray](#ContainerListtoArray) | Converts the list to an `array`.  |
| `const`  | [toHash](#ContainerListtoHash) | Converts the list to an `hash`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [values](#ContainerListvalues) | Internal values representation.  |



## Descriptions

### Container.List.!=

`def (const self, const other)`

Returns `true` if `other` is not equal to this list; otherwise returns `false`.

Two lists are considered equal if they contain the same values in the same
order.

This function requires the values to have an implementation of the `!=`
operator.

### Container.List.&

`def (self, value)`

Returns a list corresponding to the intersection `self` and `value`.

### Container.List.*

`def (self, value)`

Returns a list with each elements of this list repeated `value` times.

### Container.List.+

`def (self, value)`

Returns a list which is the result of concatenating `self` and `value`.

### Container.List.-

`def (self, value)`

Returns a list with each occurence of `value` removed.

### Container.List.<<

`def (self, value)`

Appends `value` to the list and returns `self`.

### Container.List.==

`def (const self, const other)`

Returns `true` if `other` is equal to this list; otherwise returns `false`.

Two lists are considered equal if they contain the same values in the same
order.

This function requires the values to have an implementation of the `!=`
operator.

### Container.List.[]

`def (const self, index)`

Returns the elements at the specified `index` in the list. If `index` is
negative, the position is relative to the end of the list.

The `index` parameter can either be a `number` or an `iterator`. This
operator can then be used with a range to extract a sub-set of elements
between two positions.

### Container.List.[]=

`def (self, index, value)`

Replace the elements at the specified `index` in the list with the
elements of `value`. If `index` is negative, the position is relative
to the end of the list.

The `index` parameter can either be a `number` or an `iterator`. This
operator can then be used with a range to replace a sub-set of elements
between two positions.

### Container.List.append

`def (self, value)`

Inserts `value` at the end of the list.

### Container.List.clear

`def (self)`

Removes all the elements of the list.

### Container.List.contains

`def (const self, value)`

Returns `true` if the list contains `value`; otherwise returns `false`.

### Container.List.count

`def (const self, value)`

Returns the number of occurrences of `value` in the list.

### Container.List.data

`def (const self)`

Returns an `array` containing each elements of the list.

### Container.List.each

`def (const self, func)`

Apply the `func` function to each elements of the list.

### Container.List.first

`def (const self)`

Returns the first element of the list. If the list is empty, an instance
of [Exception.NoItem](exception.container#ExceptionNoItem) is raised.

### Container.List.in

`def (const self)`

Returns an `iterator` on the elements of the list.

`def (const self, const value)`

Returns `true` if the list contains `value`; otherwise returns `false`.

### Container.List.indexOf

`def (const self, value, from = 0)`

Returns the index position of the first occurrence of `value` in the list,
searching forward from index position `from`. Returns `none` if no element
matched.

### Container.List.insert

`def (self, index, value)`

Inserts `value` in the list at the specified `index`.  If `index` is
negative, the position is relative to the end of the list. If `index` is
not a valid index of the list (ie. `index` is not contained in the range
0.[size](#ContainerListsize)), an instance of [Exception.OutOfRange](exception.container#ExceptionOutOfRange) is raised.

### Container.List.isEmpty

`def (const self)`

Returns `true` if the list is empty; otherwise returns `false`.

### Container.List.last

`def (const self)`

Returns the last element of the list. If the list is empty, an instance
of [Exception.NoItem](exception.container#ExceptionNoItem) is raised.

### Container.List.lastIndexOf

`def (const self, value, from = none)`

Returns the index position of the last occurrence of `value` in the list,
searching backward from index position `from`. Returns `none` if no 
element matched.

### Container.List.move

`def (self, from, to)`

Moves the element at index position `from` to index position `to`.

### Container.List.new

`def (self, values = [])`

Creates a new instance of [Container.List](container.list#ContainerList). If `values` is given, the
list will be initialized with the given values.

### Container.List.prepend

`def (self, value)`

Inserts `value` at the beginning of the list.

### Container.List.remove

`def (self, index)`

Removes the element at the given `index` in the list.

### Container.List.removeAll

`def (self, value)`

Removes all the occurences of `value` in the list.

### Container.List.removeOne

`def (self, value)`

Removes the first occurence of `value` in the list.

### Container.List.replace

`def (self, index, value)`

Replace the elements at the specified `index` in the list with the
elements of `value`. If `index` is negative, the position is relative
to the end of the list. If `index` is not a valid index of the list (ie.
`index` is not contained in the range 0...[size](#ContainerListsize)), an instance of
[Exception.OutOfRange](exception.container#ExceptionOutOfRange) is raised.

### Container.List.size

`def (const self)`

Returns the number of elements in the list.

### Container.List.toArray

`def (const self)`

Converts the list to an `array`.

### Container.List.toHash

`def (const self)`

Converts the list to an `hash`.

### Container.List.values

`[]`

Internal values representation.

