# Introduction

Mint support 13 built-in types :
* 2 special types :
   * [`none`](#none)
   * [`null`](#null)
* 4 scalar types :
   * [`boolean`](#boolean)
   * [`number`](#number)
   * [`string`](#string)
   * [`regex`](#regex)
* 3 compound types :
   * [`array`](#array)
   * [`hash`](#hash)
   * [`iterator`](#iterator)
* 2 block types :
   * [`package`](#package)
   * [`function`](#function)
* 2 binding types :
   * [`library`](#library)
   * [`libobject`](#libobject)

Mint also support user defined types corresponding to the meta-types `class` and `object`.

# none

This is the type of a variable that is not defined yet. As long as a variable use this type, it can still be initialized. The `none` type cause the `defined` operator to give `false`.

A variable using `none` can not be used in an operation. It can however be used to represent an optional value not provided.

There is only one instance of `none`, so `var is none` always evaluate to `true` if `var` is not defined.

# null

This type represent a variable without a value. It can be used instead of a user type that can not be initialized yet.

If a variable using `null` is used in an operation, it will `raise` itself.

There is only one instance of `null`, so `var is null` always evaluate to `true` if `var` was initialized to `null`.

# boolean

# number

# string

# regex

# array

# hash

# iterator

# package

# function

# library

# libobject
