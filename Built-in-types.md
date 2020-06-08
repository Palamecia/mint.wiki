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

This type represent a truth value. It can only take two vales : `false` and `true`. This type is typically used by the [[control structures|Control structures]].

Most of the [[arithmetic operators|Arithmetic operations]] are applicable to this type.

Unlike the `none` and `null` types, it is possible to create as many instances of `boolean` as there are variables using it. So `var is false` can not be used instead of `var == false` and will always evaluate to `false`.

Example :
```mint
foo = true
bar = true
foo := false // foo now give false, bar still give true
```

# number

This type represent a number. It can be created by any of the following literals syntax :
* Decimal integer : `7357`
* Hexadecimal integer : `0x1CBD`
* Octal integer : `0o16275`
* Binary integer : `0b1110010111101`
* Float : `735.7`

Most of the [[arithmetic operators|Arithmetic operations]] are applicable to this type. The `[]` operator is also applicable to this type and give the digit at the given index in the number.

Numbers are signed. The minimum and maximum value representable by a number depend on the system. To use unsigned numbers or numbers with fixed sizes see [[mint.inttypes]].

# string

This type represent a sequence of UTF-8 characters. It can be created by any sequence of characters between two `"` or `'` characters. The delimiter used only change the character that must be escaped in the string to avoid the string termination. Unlike some other languages, a new line can be inserted in a string without an escape sequence.

The following escape sequences can be used in a string :
| Escape sequence | Meaning |
|-----------------|---------|
| `\0` | Force the string termination |
| `\a` | Insert an alert character (UTF-8 code 0x07) |
| `\b` | Insert a backspace character (UTF-8 code 0x08) |
| `\e` | Insert an escape character (UTF-8 code 0x1B) |
| `\f` | Insert a page break character (UTF-8 code 0x0C) |
| `\n` | Insert a line feed character (UTF-8 code 0x0A) |
| `\r` | Insert a carriage return character (UTF-8 code 0x0D) |
| `\t` | Insert a horizontal tab character (UTF-8 code 0x09) |
| `\v` | Insert a vertical tab character (UTF-8 code 0x0B) |
| `\x[0-9A-Fa-f]+` | Insert the character correspond to the UTF-8 code (hexadecimal) |
| `\[0-9]+` | Insert the character correspond to the UTF-8 code (decimal) |
| `\\` | Insert a backslash character (UTF-8 code 0x5C) |
| `\"` | Insert a double quote character (UTF-8 code 0x22) |
| `\'` | Insert a single quote character (UTF-8 code 0x27) |

Example :
```mint
'This string contains "double quotes"'
"This string contains 'single quotes'"
"This string contains both 'single quotes' and \"double quotes\""
'This
string
contains
multiple
lines'
```

## string.!
`def !(self)`

Returns `true` if the string has no characters; otherwise returns `false`.

See [string.isEmpty](#string.isEmpty).

## string.!=
## string.!~
## string.%
## string.&&
## string.*
## string.+
## string.:=
## string.<
## string.<<
## string.<=
## string.==
## string.=~
## string.>
## string.>=
## string.[]
## string.[]=
## string.^
## string.clear
## string.contains
## string.each
## string.endsWith
## string.in
`def in(self)`

Return an [iterator](#iterator) on each character of the string.

`def in(self, other)`

Return `true` if `self` contains the sub-string `other`; otherwise returns `false`.

## string.indexOf
## string.isEmpty
`def isEmpty(self)`

Returns `true` if the string has no characters; otherwise returns `false`.

## string.lastIndexOf
## string.replace
## string.size
## string.split
## string.startsWith
## string.||

# regex

# array

# hash

# iterator

# package

# function

# library

# libobject
