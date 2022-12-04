# Module `mint.range`

## Description

`load mint.range`

This module provides a set of functions to perform operations on a range of
elements. The range of elements must implement the `in` operator.

## Classes

### BidirectionalIterator

This class provides a wrapper around the built-in iterator API and adds methods
to move it in both directions.

#### Inherits

* [Iterator](mint.range#Iterator)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [:=](#BidirectionalIterator-1) | Walks over `other` and move the value of the elements to the variable at the sa... |
| `override` `const`  | [each](#BidirectionalIteratoreach) | Walk over `self` and apply the `func` function to each element.  |
| `override` `const`  | [in](#BidirectionalIteratorin) | Returns a built-in `iterator` on the elements of the iterator.  |
| `const`  | [isEmpty](#BidirectionalIteratorisEmpty) | Returns `true` if the iterator has no more element; otherwise returns `false`.  |
| `override` `const`  | [new](#BidirectionalIteratornew) | Creates a new instance iterating on the elements of `range`, as produced by its `in`... |
| `override` `const`  | [next](#BidirectionalIteratornext) | Returns the current element of the iterator and move the iteration context fo... |
| `const`  | [previous](#BidirectionalIteratorprevious) | Returns the current element of the iterator and move the iteration context ba... |
| `const`  | [rewind](#BidirectionalIteratorrewind) | Sets the position of the current element to the beginning of the iterator.  |
| `override` `const`  | [value](#BidirectionalIteratorvalue) | Returns the current element of the iterator.  |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [index](#BidirectionalIteratorindex) | Internal index to the current element.  |
| `final`  | [items](#BidirectionalIteratoritems) | Internal list of already reached elements.  |


### Iterator

This class provides a wrapper around the built-in iterator API.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [:=](#Iterator-1) | Walks over `other` and move the value of the elements to the variable at the sa... |
| `const`  | [each](#Iteratoreach) | Walk over `self` and apply the `func` function to each element.  |
| `const`  | [in](#Iteratorin) | Returns a built-in `iterator` on the elements of the iterator.  |
| `const`  | [isEmpty](#IteratorisEmpty) | Returns `true` if the iterator has no more element; otherwise returns `false`.  |
| `const`  | [new](#Iteratornew) | Creates a new instance iterating on the elements of `range`, as produced by its `in`... |
| `const`  | [next](#Iteratornext) | Returns the current element of the iterator and move the iteration context fo... |
| `const`  | [value](#Iteratorvalue) | Returns the current element of the iterator.  |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [iterator](#Iteratoriterator) | Internal iterator data.  |


### RandomAccessIterator

This class provides a wrapper around the built-in iterator API and adds methods
to directly access a contained element.

#### Inherits

* [BidirectionalIterator](mint.range#BidirectionalIterator)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [[]](#RandomAccessIterator-1) | Returns the element at the position `index`.  |
| `const`  | [seek](#RandomAccessIteratorseek) | Sets the position of the current element to `index`. If `index` is after the last... |
| `const`  | [tell](#RandomAccessIteratortell) | Returns the position of the current element.  |



## Functions

* [accumulate](#accumulate)
* [accumulateIf](#accumulateIf)
* [adjacentFind](#adjacentFind)
* [allOf](#allOf)
* [anyOf](#anyOf)
* [copy](#copy)
* [copyBackward](#copyBackward)
* [copyIf](#copyIf)
* [copyN](#copyN)
* [count](#count)
* [countIf](#countIf)
* [each](#each)
* [eachN](#eachN)
* [endsWith](#endsWith)
* [enumerate](#enumerate)
* [filter](#filter)
* [find](#find)
* [findEnd](#findEnd)
* [findFirstOf](#findFirstOf)
* [findIf](#findIf)
* [findIfNot](#findIfNot)
* [iterator](#iterator)
* [mismatch](#mismatch)
* [next](#next)
* [noneOf](#noneOf)
* [reverse](#reverse)
* [reversed](#reversed)
* [search](#search)
* [searchN](#searchN)
* [slice](#slice)
* [startsWith](#startsWith)
* [transform](#transform)
* [transformIf](#transformIf)
* [zip](#zip)

## Descriptions

### BidirectionalIterator.:=

`def (self, const other)`

Walks over `other` and move the value of the elements to the variable at
the same position in `self`. If `other` contains less variables than `self`,
extra variables of `self` remain unchanged. If `self` contains less variables
than `other`, the walk over `other` is interrupted where `self` has no more
element.

### BidirectionalIterator.each

`def (self, const func)`

Walk over `self` and apply the `func` function to each element.

### BidirectionalIterator.in

`def (self)`

Returns a built-in `iterator` on the elements of the iterator.

`def (self, const value)`

Returns `true` if the iterator contains `value`; otherwise returns `false`.

### BidirectionalIterator.index

`0`

Internal index to the current element.

### BidirectionalIterator.isEmpty

`def (const self)`

Returns `true` if the iterator has no more element; otherwise returns `false`.

### BidirectionalIterator.items

`[]`

Internal list of already reached elements.

### BidirectionalIterator.new

`def (self, range)`

Creates a new instance iterating on the elements of `range`, as produced by its `in` operator.

### BidirectionalIterator.next

`def (self)`

Returns the current element of the iterator and move the iteration context
forward.

### BidirectionalIterator.previous

`def (self)`

Returns the current element of the iterator and move the iteration context
backward.

### BidirectionalIterator.rewind

`def (self)`

Sets the position of the current element to the beginning of the iterator.

### BidirectionalIterator.value

`def (self)`

Returns the current element of the iterator.

### Iterator.:=

`def (self, const other)`

Walks over `other` and move the value of the elements to the variable at
the same position in `self`. If `other` contains less variables than `self`,
extra variables of `self` remain unchanged. If `self` contains less variables
than `other`, the walk over `other` is interrupted where `self` has no more
element.

### Iterator.each

`def (self, const func)`

Walk over `self` and apply the `func` function to each element.

### Iterator.in

`def (self)`

Returns a built-in `iterator` on the elements of the iterator.

`def (self, const value)`

Returns `true` if the iterator contains `value`; otherwise returns `false`.

### Iterator.isEmpty

`def (const self)`

Returns `true` if the iterator has no more element; otherwise returns `false`.

### Iterator.iterator

`null`

Internal iterator data.

### Iterator.new

`def (self, range)`

Creates a new instance iterating on the elements of `range`, as produced by its `in` operator.

### Iterator.next

`def (self)`

Returns the current element of the iterator and move the iteration context
forward.

### Iterator.value

`def (self)`

Returns the current element of the iterator.

### RandomAccessIterator.[]

`def (self, const index)`

Returns the element at the position `index`.

### RandomAccessIterator.seek

`def (self, index)`

Sets the position of the current element to `index`. If `index` is after
the last element, the iterator is moved to the end.

### RandomAccessIterator.tell

`def (const self)`

Returns the position of the current element.

### accumulate

`def (range, init)`

Returns the result of the `+` operator applied recursively to each values in
`range` where `predicate` returns `true` for the value with an initial value
of `init`.

`def (range, init, func)`

Returns the result of the `func` function applied recursively to each values
in `range` where `predicate` returns `true` for the value with an initial
value of `init`.

### accumulateIf

`def (range, init, predicate)`

Returns the result of the `+` operator applied recursively to each values in
`range` with an initial value of `init`.

`def (range, init, predicate, func)`

Returns the result of the `func` function applied recursively to each values
in `range` with an initial value of `init`.

### adjacentFind

`def (range)`

Returns an iterator on the first element of `range` that is equal to its next
element. The elements of `range` must implement the `==` operator.

`def (range, predicate)`

Returns an iterator on the first element of `range` where `predicate` returns
`true` when called with the element and its next element.

### allOf

`def (range, predicate)`

Returns `true` if `predicate` returns `true` for all elements in `range`;
otherwise returns `false`.

### anyOf

`def (range, predicate)`

Returns `true` if `predicate` returns `true` for at least one element in
`range`; otherwise returns `false`.

### copy

`def (range, other)`

Copy all elements in `other` to the corresponding element of `range`. Returns
an iterator on the next element of `range`.

### copyBackward

`def (range, other)`

Copy all elements in `other` to the corresponding element of `range` starting
from the end. Returns a reversed iterator on the next element of `range`.

### copyIf

`def (range, other, predicate)`

Copy all elements in `other` for which predicate returns `true` to the
corresponding element of `range`. Returns an iterator on the next element of
`range`.

### copyN

`def (range, n, other)`

Copy the `n` first elements in `other` to the corresponding element of `range`.
Returns an iterator on the next element of `range`.

### count

`def (range)`

Returns the number of elements in `range`.

`def (range, value)`

Returns the number of elements in `range` that is equal to `value`. Both
`range` elements and `value` must implement the `==` operator.

### countIf

`def (range, predicate)`

Returns the number of elements in `range` for which `predicate` returns
`true`.

### each

`def (range, func)`

Calls `func` for each element in `range`.

### eachN

`def (range, n, func)`

Calls `func` for the `n` first elements in `range`.

### endsWith

`def (range, other)`

Returns `true` if the last elements of `range` are equal to the elements of
`other`; otherwise returns `false`. The elements of `range` and `other` must
implement the `==` operator.

`def (range, other, predicate)`

Returns `true` if the last elements of `range` are equal to the elements of
`other`; otherwise returns `false`. The elements of `range` and `other` are
compared using `predicate`.

### enumerate

`def (range, from = 0)`

Returns an iterator containing iterators with a counter starting from `from`
before each element contained in `range`.

### filter

`def (range, predicate)`

Returns an iterator on each element in `range` where calling `predicate` with
the element as parameter returns `true`.

### find

`def (range, value)`

Returns an iterator on the first element of `range` that match `value`. The
elements of `range` must implement the `==` operator.

### findEnd

`def (range, other)`

Returns an iterator on the beginning of the last occurrence of `other` in
`range`. The elements of `range` and `other` must implement the `==`
operator.

`def (range, other, predicate)`

Returns an iterator on the beginning of the last occurrence of `other` in
`range`. The elements of `range` and `other` are compared using `predicate`.

### findFirstOf

`def (range, values)`

Returns an iterator on the first element of `range` that is equal to an element
of `values`. The elements of `range` and `values` must implement the `==`
operator.

`def (range, values, predicate)`

Returns an iterator on the first element of `range` where `predicate` returns
`true` for an element of `values`.

### findIf

`def (range, predicate)`

Returns an iterator on the first element of `range` where `predicate` returns
`true`.

### findIfNot

`def (range, predicate)`

Returns an iterator on the first element of `range` where `predicate` returns
`false`.

### iterator

`def ()`

Returns an empty iterator.

`def (...)`

Returns an iterator on each parameter passed to the function.

### mismatch

`def (range, other)`

Returns an iterator containing two iterators on the first non-equal elements
of `range` and `other`. The elements in the two ranges must implement the `==`
operator.

`def (range, other, predicate)`

Returns an iterator containing two iterators on the first elements of `range`
and `other` where `predicate` returns `false`.

### next

`def (range, step = 1)`

Returns an iterator starting to the `step`th next element in the object
provided by `range`.

### noneOf

`def (range, predicate)`

Returns `true` if `predicate` returns `true` for no elements in `range`;
otherwise returns `false`.

### reverse

`def (range)`

Reverses the order of the elements in `range` and returns `range`.

### reversed

`def (range)`

Returns an iterator on the elements of `range` in reversed order.

### search

`def (range, other)`

Returns an iterator on the beginning of the first occurrence of `other` in
`range`. The elements of `range` and `other` must implement the `==`
operator.

`def (range, other, predicate)`

Returns an iterator on the beginning of the first occurrence of `other` in
`range`. The elements of `range` and `other` are compared using `predicate`.

### searchN

`def (range, n, value)`

Returns an iterator on the beginning of the first occurrence of `n` consecutive
elements equals to `value` in `range`. The elements of `range` and `value`
must implement the `==` operator.

`def (range, n, value, predicate)`

Returns an iterator on the beginning of the first occurrence of `n` consecutive
elements equals to `value` in `range`. The elements of `range` and `value`
are compared using `predicate`.

### slice

`def (range, from, to = none, step = 1)`

Returns an iterator on each element contained in `range` starting from the
`from`th element and until the `to`th element. If `to` is not specified, the
object provided by the `range` parameter must provides a `size` method to get
the index of the last inserted value. If `step` is provided, elements are
skipped to provides only elements with an index that is a multiple of `step`.

### startsWith

`def (range, other)`

Returns `true` if the first elements of `range` are equal to the elements of
`other`; otherwise returns `false`. The elements of `range` and `other` must
implement the `==` operator.

`def (range, other, predicate)`

Returns `true` if the first elements of `range` are equal to the elements of
`other`; otherwise returns `false`. The elements of `range` and `other` are
compared using `predicate`.

### transform

`def (range, func)`

Returns an iterator containing each result of the `func` function applied to
the values contained in `range`.

### transformIf

`def (range, predicate, func)`

Returns an iterator containing each result of the `func` function applied to
the values contained in `range` where `predicate` returns `true` for the value.

### zip

`def (range, ...)`

Returns an iterator containing, iterators with, for each object passed as
parameter, the value contained at the same position.

