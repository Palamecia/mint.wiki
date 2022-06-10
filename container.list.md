# Module

`load container.list`


This module provides the [[List|container.list#List]] class which store objects sequentially in
memory.


# Classes

## List


This class creates a list which stores a liste of values and provides an
indexes based access and always stores its items sequentially in memory.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [!=](#List-1) | Returns `true` if `other` is not equal to this list; otherwise returns `fals`... |
| `+` `const`  | [&](#List-2) | Returns a list corresponding to the intersection `self` and `value` .  |
| `+` `const`  | [*](#List-3) | Returns a list with each elements of this list repeated `value` times.  |
| `+` `const`  | [+](#List-4) | Returns a list which is the result of concatenating `self` and `value` .  |
| `+` `const`  | [-](#List-) | Returns a list with each occurence of `value` removed.  |
| `+` `const`  | [<<](#List-5) | Appends `value` to the list and returns `self` .  |
| `+` `const`  | [==](#List-6) | Returns `true` if `other` is equal to this list; otherwise returns `false` . ... |
| `+` `const`  | [[]](#List-7) | Returns the elements at the specified `index` in the list. If `index` is nega... |
| `+` `const`  | [[]=](#List-8) | Replace the elements at the specified `index` in the list with the elements o... |
| `+` `const`  | [append](#Listappend) | Inserts `value` at the end of the list.  |
| `+` `const`  | [clear](#Listclear) | Removes all the elements of the list.  |
| `+` `const`  | [contains](#Listcontains) | Returns `true` if the list contains `value` ; otherwise returns `false` .  |
| `+` `const`  | [count](#Listcount) | Returns the number of occurrences of `value` in the list.  |
| `+` `const`  | [data](#Listdata) | Returns an `array` containing each elements of the list.  |
| `+` `const`  | [each](#Listeach) | Apply the `func` function to each elements of the list.  |
| `+` `const`  | [first](#Listfirst) | Returns the first element of the list. If the list is empty, an instance of N... |
| `+` `const`  | [in](#Listin) | Returns an `iterator` on the elements of the list.  |
| `+` `const`  | [indexOf](#ListindexOf) | Returns the index position of the first occurrence of `value` in the list, se... |
| `+` `const`  | [insert](#Listinsert) | Inserts `value` in the list at the specified `index` . If `index` is negative... |
| `+` `const`  | [isEmpty](#ListisEmpty) | Returns `true` if the list is empty; otherwise returns `false` .  |
| `+` `const`  | [last](#Listlast) | Returns the last element of the list. If the list is empty, an instance of No... |
| `+` `const`  | [lastIndexOf](#ListlastIndexOf) | Returns the index position of the last occurrence of `value` in the list, sea... |
| `+` `const`  | [move](#Listmove) | Moves the element at index position `from` to index position `to` .  |
| `+` `const`  | [new](#Listnew) | Creates a new instance of List. If `values` is given, the list will be initia... |
| `+` `const`  | [prepend](#Listprepend) | Inserts `value` at the beginning of the list.  |
| `+` `const`  | [remove](#Listremove) | Removes the element at the given `index` in the list.  |
| `+` `const`  | [removeAll](#ListremoveAll) | Removes all the occurences of `value` in the list.  |
| `+` `const`  | [removeOne](#ListremoveOne) | Removes the first occurence of `value` in the list.  |
| `+` `const`  | [replace](#Listreplace) | Replace the elements at the specified `index` in the list with the elements o... |
| `+` `const`  | [size](#Listsize) | Returns the number of elements in the list.  |
| `+` `const`  | [toArray](#ListtoArray) | Converts the list to an `array` .  |
| `+` `const`  | [toHash](#ListtoHash) | Converts the list to an `hash` .  |
| `-`  | [values](#Listvalues) | Internal values representation. |


# Descriptions

## List.!=

`def (const self, const other)`


Returns `true` if `other` is not equal to this list; otherwise returns `false` .

Two lists are considered equal if they contain the same values in the same
order.

This function requires the values to have an implementation of the `!=`
operator.


## List.&

`def (self, value)`


Returns a list corresponding to the intersection `self` and `value` .


## List.*

`def (self, value)`


Returns a list with each elements of this list repeated `value` times.


## List.+

`def (self, value)`


Returns a list which is the result of concatenating `self` and `value` .


## List.-

`def (self, value)`


Returns a list with each occurence of `value` removed.


## List.<<

`def (self, value)`


Appends `value` to the list and returns `self` .


## List.==

`def (const self, const other)`


Returns `true` if `other` is equal to this list; otherwise returns `false` .

Two lists are considered equal if they contain the same values in the same
order.

This function requires the values to have an implementation of the `!=`
operator.


## List.[]

`def (const self, index)`


Returns the elements at the specified `index` in the list. If `index` is
negative, the position is relative to the end of the list.

The `index` parameter can either be a `number` or an `iterator` . This
operator can then be used with a range to extract a sub-set of elements
between two positions.


## List.[]=

`def (self, index, value)`


Replace the elements at the specified `index` in the list with the
elements of `value` . If `index` is negative, the position is relative
to the end of the list.

The `index` parameter can either be a `number` or an `iterator` . This
operator can then be used with a range to replace a sub-set of elements
between two positions.


## List.append

`def (self, value)`


Inserts `value` at the end of the list.


## List.clear

`def (self)`


Removes all the elements of the list.


## List.contains

`def (const self, value)`


Returns `true` if the list contains `value` ; otherwise returns `false` .


## List.count

`def (const self, value)`


Returns the number of occurrences of `value` in the list.


## List.data

`def (const self)`


Returns an `array` containing each elements of the list.


## List.each

`def (const self, func)`


Apply the `func` function to each elements of the list.


## List.first

`def (const self)`


Returns the first element of the list. If the list is empty, an instance
of [[NoItem|exception.container#NoItem]] is raised.


## List.in

`def (const self)`


Returns an `iterator` on the elements of the list.


`def (const self, const value)`


Returns `true` if the list contains `value` ; otherwise returns `false` .


## List.indexOf

`def (const self, value, from = 0)`


Returns the index position of the first occurrence of `value` in the list,
searching forward from index position `from` . Returns `none` if no element
matched.


## List.insert

`def (self, index, value)`


Inserts `value` in the list at the specified `index` . If `index` is
negative, the position is relative to the end of the list. If `index` is
not a valid index of the list (ie. `index` is not contained in the range
0...[size](#Listsize)), an instance of [[OutOfRange|exception.container#OutOfRange]] is raised.


## List.isEmpty

`def (const self)`


Returns `true` if the list is empty; otherwise returns `false` .


## List.last

`def (const self)`


Returns the last element of the list. If the list is empty, an instance
of [[NoItem|exception.container#NoItem]] is raised.


## List.lastIndexOf

`def (const self, value, from = none)`


Returns the index position of the last occurrence of `value` in the list,
searching backward from index position `from` . Returns `none` if no
element matched.


## List.move

`def (self, from, to)`


Moves the element at index position `from` to index position `to` .


## List.new

`def (self, values = [])`


Creates a new instance of [[List|container.list#List]]. If `values` is given, the list will be
initialized with the given values.


## List.prepend

`def (self, value)`


Inserts `value` at the beginning of the list.


## List.remove

`def (self, index)`


Removes the element at the given `index` in the list.


## List.removeAll

`def (self, value)`


Removes all the occurences of `value` in the list.


## List.removeOne

`def (self, value)`


Removes the first occurence of `value` in the list.


## List.replace

`def (self, index, value)`


Replace the elements at the specified `index` in the list with the
elements of `value` . If `index` is negative, the position is relative
to the end of the list. If `index` is not a valid index of the list (ie.
`index` is not contained in the range 0...[size](#Listsize)), an instance of
[[OutOfRange|exception.container#OutOfRange]] is raised.


## List.size

`def (const self)`


Returns the number of elements in the list.


## List.toArray

`def (const self)`


Converts the list to an `array` .


## List.toHash

`def (const self)`


Converts the list to an `hash` .


## List.values

`[]`

Internal values representation.

