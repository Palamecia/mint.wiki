# Module

`load mint.range`


This module provides a set of functions to perform operations on a range of
elements. The range of elements must implement the `in` operator.


# Functions

* [all_of](#all_of)
* [any_of](#any_of)
* [count](#count)
* [count_if](#count_if)
* [each](#each)
* [each_n](#each_n)
* [find](#find)
* [find_if](#find_if)
* [find_if_not](#find_if_not)
* [mismatch](#mismatch)
* [none_of](#none_of)

# Descriptions

## all_of

`def (range, predicate)`


Returns `true` if `predicate` returns `true` for all elements in `range` ; otherwie
returns `false` .


## any_of

`def (range, predicate)`


Returns `true` if `predicate` returns `true` for at least one element in `range` ;
otherwie returns `false` .


## count

`def (range, value)`


Returns number of elements in `range` that is equal to `value` . Both `range` elemnts
and `value` must implement the `==` operator.


## count_if

`def (range, predicate)`


Returns number of elements in `range` for which `predicate` returns `true` .


## each

`def (range, func)`


Calls `func` for each element in `range` .


## each_n

`def (range, n, func)`


Calls `func` for the `n` first elements in `range` .


## find

`def (range, value)`


Returns an iterator on the first element of `range` that match `value` . The
elements of `range` must implement the `==` operator.


## find_if

`def (range, func)`


Returns an iterator on the first element of `range` where `func` returns
`true` .


## find_if_not

`def (range, func)`


Returns an iterator on the first element of `range` where `func` returns
`false` .


## mismatch

`def (range, other)`


Returns an iterator containing two iterators on the first non-equal elements
of `range` and `other` . The elements in the two ranges must implement the `==`
operator.


`def (range, other, func)`


Returns an iterator containing two iterators on the first elements of `range`
and `other` where `func` returns `false` .


## none_of

`def (range, predicate)`


Returns `true` if `predicate` returns `true` for no elements in `range` ; otherwie
returns `false` .


