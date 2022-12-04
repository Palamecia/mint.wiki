# Module `mint.int-types`

## Description

`load mint.int-types`

This module provides fixed size integer types.

## Classes

### int16

This class provides a signed integer representation encoded on 16 bits.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!](#int16-1) | Returns the result of the `!` operator applied to `self`.  |
| `const`  | [!=](#int16-2) | Returns the result of the `!=` operator applied to `self` and `other`.  |
| `const`  | [%](#int16-3) | Returns the result of the `%` operator applied to `self` and `other`.  |
| `const`  | [&](#int16-4) | Returns the result of the `&` operator applied to `self` and `other`.  |
| `const`  | [&&](#int16-5) | Returns the result of the `&&` operator applied to `self` and `other`.  |
| `const`  | [()](#int16-6) | Returns the result of the `()` operator applied to `self`.  |
| `const`  | [*](#int16-7) | Returns the result of the `*` operator applied to `self` and `other`.  |
| `const`  | [**](#int16-8) | Returns the result of the `**` operator applied to `self` and `other`.  |
| `const`  | [+](#int16-9) | Returns the result of the `+` operator applied to `self` and `other`.  |
| `const`  | [++](#int16-10) | Returns the result of the `++` operator applied to `self`.  |
| `const`  | [-](#int16-) | Returns the result of the `-` operator applied to `self` and `other`.  |
| `const`  | [--](#int16--) | Returns the result of the `--` operator applied to `self`.  |
| `const`  | [..](#int16-11) | Returns the result of the `..` operator applied to `self` and `other`.  |
| `const`  | [...](#int16-12) | Returns the result of the `...` operator applied to `self` and `other`.  |
| `const`  | [/](#int16-13) | Returns the result of the `/` operator applied to `self` and `other`.  |
| `const`  | [:=](#int16-14) | Returns the result of the `:=` operator applied to `self` and `other`.  |
| `const`  | [<](#int16-15) | Returns the result of the `<` operator applied to `self` and `other`.  |
| `const`  | [<<](#int16-16) | Returns the result of the `<<` operator applied to `self` and `other`.  |
| `const`  | [<=](#int16-17) | Returns the result of the `<=` operator applied to `self` and `other`.  |
| `const`  | [==](#int16-18) | Returns the result of the `==` operator applied to `self` and `other`.  |
| `const`  | [>](#int16-19) | Returns the result of the `>` operator applied to `self` and `other`.  |
| `const`  | [>=](#int16-20) | Returns the result of the `>=` operator applied to `self` and `other`.  |
| `const`  | [>>](#int16-21) | Returns the result of the `>>` operator applied to `self` and `other`.  |
| `const`  | [[]](#int16-22) | Returns the result of the `[]` operator applied to `self` with the given `index`.  |
| `const`  | [[]=](#int16-23) | Returns the result of the `[]=` operator applied to `self` with the given `index` t... |
| `const`  | [^](#int16-24) | Returns the result of the `^` operator applied to `self` and `other`.  |
| `const`  | [new](#int16new) | Creates a new integer initialized to `value`.  |
| `const`  | [toNumber](#int16toNumber) | Returns the value of the object as a number.  |
| `const`  | [toString](#int16toString) | Returns the value of the object as a string.  |
| `const`  | [&#124;](#int16-25) | Returns the result of the `&#124;` operator applied to `self` and `other`.  |
| `const`  | [&#124;&#124;](#int16-26) | Returns the result of the `&#124;&#124;` operator applied to `self` and `other`.  |
| `const`  | [~](#int16-27) | Returns the result of the `~` operator applied to `self`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#int16d_ptr) | Object data.  |
| `@` `const`  | [g_lib](#int16g_lib) | Global library handle.  |


### int32

This class provides a signed integer representation encoded on 32 bits.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!](#int32-1) | Returns the result of the `!` operator applied to `self`.  |
| `const`  | [!=](#int32-2) | Returns the result of the `!=` operator applied to `self` and `other`.  |
| `const`  | [%](#int32-3) | Returns the result of the `%` operator applied to `self` and `other`.  |
| `const`  | [&](#int32-4) | Returns the result of the `&` operator applied to `self` and `other`.  |
| `const`  | [&&](#int32-5) | Returns the result of the `&&` operator applied to `self` and `other`.  |
| `const`  | [()](#int32-6) | Returns the result of the `()` operator applied to `self`.  |
| `const`  | [*](#int32-7) | Returns the result of the `*` operator applied to `self` and `other`.  |
| `const`  | [**](#int32-8) | Returns the result of the `**` operator applied to `self` and `other`.  |
| `const`  | [+](#int32-9) | Returns the result of the `+` operator applied to `self` and `other`.  |
| `const`  | [++](#int32-10) | Returns the result of the `++` operator applied to `self`.  |
| `const`  | [-](#int32-) | Returns the result of the `-` operator applied to `self` and `other`.  |
| `const`  | [--](#int32--) | Returns the result of the `--` operator applied to `self`.  |
| `const`  | [..](#int32-11) | Returns the result of the `..` operator applied to `self` and `other`.  |
| `const`  | [...](#int32-12) | Returns the result of the `...` operator applied to `self` and `other`.  |
| `const`  | [/](#int32-13) | Returns the result of the `/` operator applied to `self` and `other`.  |
| `const`  | [:=](#int32-14) | Returns the result of the `:=` operator applied to `self` and `other`.  |
| `const`  | [<](#int32-15) | Returns the result of the `<` operator applied to `self` and `other`.  |
| `const`  | [<<](#int32-16) | Returns the result of the `<<` operator applied to `self` and `other`.  |
| `const`  | [<=](#int32-17) | Returns the result of the `<=` operator applied to `self` and `other`.  |
| `const`  | [==](#int32-18) | Returns the result of the `==` operator applied to `self` and `other`.  |
| `const`  | [>](#int32-19) | Returns the result of the `>` operator applied to `self` and `other`.  |
| `const`  | [>=](#int32-20) | Returns the result of the `>=` operator applied to `self` and `other`.  |
| `const`  | [>>](#int32-21) | Returns the result of the `>>` operator applied to `self` and `other`.  |
| `const`  | [[]](#int32-22) | Returns the result of the `[]` operator applied to `self` with the given `index`.  |
| `const`  | [[]=](#int32-23) | Returns the result of the `[]=` operator applied to `self` with the given `index` t... |
| `const`  | [^](#int32-24) | Returns the result of the `^` operator applied to `self` and `other`.  |
| `const`  | [new](#int32new) | Creates a new integer initialized to `value`.  |
| `const`  | [toNumber](#int32toNumber) | Returns the value of the object as a number.  |
| `const`  | [toString](#int32toString) | Returns the value of the object as a string.  |
| `const`  | [&#124;](#int32-25) | Returns the result of the `&#124;` operator applied to `self` and `other`.  |
| `const`  | [&#124;&#124;](#int32-26) | Returns the result of the `&#124;&#124;` operator applied to `self` and `other`.  |
| `const`  | [~](#int32-27) | Returns the result of the `~` operator applied to `self`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#int32d_ptr) | Object data.  |
| `@` `const`  | [g_lib](#int32g_lib) | Global library handle.  |


### int64

This class provides a signed integer representation encoded on 64 bits.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!](#int64-1) | Returns the result of the `!` operator applied to `self`.  |
| `const`  | [!=](#int64-2) | Returns the result of the `!=` operator applied to `self` and `other`.  |
| `const`  | [%](#int64-3) | Returns the result of the `%` operator applied to `self` and `other`.  |
| `const`  | [&](#int64-4) | Returns the result of the `&` operator applied to `self` and `other`.  |
| `const`  | [&&](#int64-5) | Returns the result of the `&&` operator applied to `self` and `other`.  |
| `const`  | [()](#int64-6) | Returns the result of the `()` operator applied to `self`.  |
| `const`  | [*](#int64-7) | Returns the result of the `*` operator applied to `self` and `other`.  |
| `const`  | [**](#int64-8) | Returns the result of the `**` operator applied to `self` and `other`.  |
| `const`  | [+](#int64-9) | Returns the result of the `+` operator applied to `self` and `other`.  |
| `const`  | [++](#int64-10) | Returns the result of the `++` operator applied to `self`.  |
| `const`  | [-](#int64-) | Returns the result of the `-` operator applied to `self` and `other`.  |
| `const`  | [--](#int64--) | Returns the result of the `--` operator applied to `self`.  |
| `const`  | [..](#int64-11) | Returns the result of the `..` operator applied to `self` and `other`.  |
| `const`  | [...](#int64-12) | Returns the result of the `...` operator applied to `self` and `other`.  |
| `const`  | [/](#int64-13) | Returns the result of the `/` operator applied to `self` and `other`.  |
| `const`  | [:=](#int64-14) | Returns the result of the `:=` operator applied to `self` and `other`.  |
| `const`  | [<](#int64-15) | Returns the result of the `<` operator applied to `self` and `other`.  |
| `const`  | [<<](#int64-16) | Returns the result of the `<<` operator applied to `self` and `other`.  |
| `const`  | [<=](#int64-17) | Returns the result of the `<=` operator applied to `self` and `other`.  |
| `const`  | [==](#int64-18) | Returns the result of the `==` operator applied to `self` and `other`.  |
| `const`  | [>](#int64-19) | Returns the result of the `>` operator applied to `self` and `other`.  |
| `const`  | [>=](#int64-20) | Returns the result of the `>=` operator applied to `self` and `other`.  |
| `const`  | [>>](#int64-21) | Returns the result of the `>>` operator applied to `self` and `other`.  |
| `const`  | [[]](#int64-22) | Returns the result of the `[]` operator applied to `self` with the given `index`.  |
| `const`  | [[]=](#int64-23) | Returns the result of the `[]=` operator applied to `self` with the given `index` t... |
| `const`  | [^](#int64-24) | Returns the result of the `^` operator applied to `self` and `other`.  |
| `const`  | [new](#int64new) | Creates a new integer initialized to `value`.  |
| `const`  | [toNumber](#int64toNumber) | Returns the value of the object as a number.  |
| `const`  | [toString](#int64toString) | Returns the value of the object as a string.  |
| `const`  | [&#124;](#int64-25) | Returns the result of the `&#124;` operator applied to `self` and `other`.  |
| `const`  | [&#124;&#124;](#int64-26) | Returns the result of the `&#124;&#124;` operator applied to `self` and `other`.  |
| `const`  | [~](#int64-27) | Returns the result of the `~` operator applied to `self`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#int64d_ptr) | Object data.  |
| `@` `const`  | [g_lib](#int64g_lib) | Global library handle.  |


### int8

This class provides a signed integer representation encoded on 8 bits.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!](#int8-1) | Returns the result of the `!` operator applied to `self`.  |
| `const`  | [!=](#int8-2) | Returns the result of the `!=` operator applied to `self` and `other`.  |
| `const`  | [%](#int8-3) | Returns the result of the `%` operator applied to `self` and `other`.  |
| `const`  | [&](#int8-4) | Returns the result of the `&` operator applied to `self` and `other`.  |
| `const`  | [&&](#int8-5) | Returns the result of the `&&` operator applied to `self` and `other`.  |
| `const`  | [()](#int8-6) | Returns the result of the `()` operator applied to `self`.  |
| `const`  | [*](#int8-7) | Returns the result of the `*` operator applied to `self` and `other`.  |
| `const`  | [**](#int8-8) | Returns the result of the `**` operator applied to `self` and `other`.  |
| `const`  | [+](#int8-9) | Returns the result of the `+` operator applied to `self` and `other`.  |
| `const`  | [++](#int8-10) | Returns the result of the `++` operator applied to `self`.  |
| `const`  | [-](#int8-) | Returns the result of the `-` operator applied to `self` and `other`.  |
| `const`  | [--](#int8--) | Returns the result of the `--` operator applied to `self`.  |
| `const`  | [..](#int8-11) | Returns the result of the `..` operator applied to `self` and `other`.  |
| `const`  | [...](#int8-12) | Returns the result of the `...` operator applied to `self` and `other`.  |
| `const`  | [/](#int8-13) | Returns the result of the `/` operator applied to `self` and `other`.  |
| `const`  | [:=](#int8-14) | Returns the result of the `:=` operator applied to `self` and `other`.  |
| `const`  | [<](#int8-15) | Returns the result of the `<` operator applied to `self` and `other`.  |
| `const`  | [<<](#int8-16) | Returns the result of the `<<` operator applied to `self` and `other`.  |
| `const`  | [<=](#int8-17) | Returns the result of the `<=` operator applied to `self` and `other`.  |
| `const`  | [==](#int8-18) | Returns the result of the `==` operator applied to `self` and `other`.  |
| `const`  | [>](#int8-19) | Returns the result of the `>` operator applied to `self` and `other`.  |
| `const`  | [>=](#int8-20) | Returns the result of the `>=` operator applied to `self` and `other`.  |
| `const`  | [>>](#int8-21) | Returns the result of the `>>` operator applied to `self` and `other`.  |
| `const`  | [[]](#int8-22) | Returns the result of the `[]` operator applied to `self` with the given `index`.  |
| `const`  | [[]=](#int8-23) | Returns the result of the `[]=` operator applied to `self` with the given `index` t... |
| `const`  | [^](#int8-24) | Returns the result of the `^` operator applied to `self` and `other`.  |
| `const`  | [new](#int8new) | Creates a new integer initialized to `value`.  |
| `const`  | [toNumber](#int8toNumber) | Returns the value of the object as a number.  |
| `const`  | [toString](#int8toString) | Returns the value of the object as a string.  |
| `const`  | [&#124;](#int8-25) | Returns the result of the `&#124;` operator applied to `self` and `other`.  |
| `const`  | [&#124;&#124;](#int8-26) | Returns the result of the `&#124;&#124;` operator applied to `self` and `other`.  |
| `const`  | [~](#int8-27) | Returns the result of the `~` operator applied to `self`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#int8d_ptr) | Object data.  |
| `@` `const`  | [g_lib](#int8g_lib) | Global library handle.  |


### uint16

This class provides an unsigned integer representation encoded on 16 bits.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!](#uint16-1) | Returns the result of the `!` operator applied to `self`.  |
| `const`  | [!=](#uint16-2) | Returns the result of the `!=` operator applied to `self` and `other`.  |
| `const`  | [%](#uint16-3) | Returns the result of the `%` operator applied to `self` and `other`.  |
| `const`  | [&](#uint16-4) | Returns the result of the `&` operator applied to `self` and `other`.  |
| `const`  | [&&](#uint16-5) | Returns the result of the `&&` operator applied to `self` and `other`.  |
| `const`  | [()](#uint16-6) | Returns the result of the `()` operator applied to `self`.  |
| `const`  | [*](#uint16-7) | Returns the result of the `*` operator applied to `self` and `other`.  |
| `const`  | [**](#uint16-8) | Returns the result of the `**` operator applied to `self` and `other`.  |
| `const`  | [+](#uint16-9) | Returns the result of the `+` operator applied to `self` and `other`.  |
| `const`  | [++](#uint16-10) | Returns the result of the `++` operator applied to `self`.  |
| `const`  | [-](#uint16-) | Returns the result of the `-` operator applied to `self` and `other`.  |
| `const`  | [--](#uint16--) | Returns the result of the `--` operator applied to `self`.  |
| `const`  | [..](#uint16-11) | Returns the result of the `..` operator applied to `self` and `other`.  |
| `const`  | [...](#uint16-12) | Returns the result of the `...` operator applied to `self` and `other`.  |
| `const`  | [/](#uint16-13) | Returns the result of the `/` operator applied to `self` and `other`.  |
| `const`  | [:=](#uint16-14) | Returns the result of the `:=` operator applied to `self` and `other`.  |
| `const`  | [<](#uint16-15) | Returns the result of the `<` operator applied to `self` and `other`.  |
| `const`  | [<<](#uint16-16) | Returns the result of the `<<` operator applied to `self` and `other`.  |
| `const`  | [<=](#uint16-17) | Returns the result of the `<=` operator applied to `self` and `other`.  |
| `const`  | [==](#uint16-18) | Returns the result of the `==` operator applied to `self` and `other`.  |
| `const`  | [>](#uint16-19) | Returns the result of the `>` operator applied to `self` and `other`.  |
| `const`  | [>=](#uint16-20) | Returns the result of the `>=` operator applied to `self` and `other`.  |
| `const`  | [>>](#uint16-21) | Returns the result of the `>>` operator applied to `self` and `other`.  |
| `const`  | [[]](#uint16-22) | Returns the result of the `[]` operator applied to `self` with the given `index`.  |
| `const`  | [[]=](#uint16-23) | Returns the result of the `[]=` operator applied to `self` with the given `index` t... |
| `const`  | [^](#uint16-24) | Returns the result of the `^` operator applied to `self` and `other`.  |
| `const`  | [new](#uint16new) | Creates a new integer initialized to `value`.  |
| `const`  | [toNumber](#uint16toNumber) | Returns the value of the object as a number.  |
| `const`  | [toString](#uint16toString) | Returns the value of the object as a string.  |
| `const`  | [&#124;](#uint16-25) | Returns the result of the `&#124;` operator applied to `self` and `other`.  |
| `const`  | [&#124;&#124;](#uint16-26) | Returns the result of the `&#124;&#124;` operator applied to `self` and `other`.  |
| `const`  | [~](#uint16-27) | Returns the result of the `~` operator applied to `self`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#uint16d_ptr) | Object data.  |
| `@` `const`  | [g_lib](#uint16g_lib) | Global library handle.  |


### uint32

This class provides an unsigned integer representation encoded on 32 bits.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!](#uint32-1) | Returns the result of the `!` operator applied to `self`.  |
| `const`  | [!=](#uint32-2) | Returns the result of the `!=` operator applied to `self` and `other`.  |
| `const`  | [%](#uint32-3) | Returns the result of the `%` operator applied to `self` and `other`.  |
| `const`  | [&](#uint32-4) | Returns the result of the `&` operator applied to `self` and `other`.  |
| `const`  | [&&](#uint32-5) | Returns the result of the `&&` operator applied to `self` and `other`.  |
| `const`  | [()](#uint32-6) | Returns the result of the `()` operator applied to `self`.  |
| `const`  | [*](#uint32-7) | Returns the result of the `*` operator applied to `self` and `other`.  |
| `const`  | [**](#uint32-8) | Returns the result of the `**` operator applied to `self` and `other`.  |
| `const`  | [+](#uint32-9) | Returns the result of the `+` operator applied to `self` and `other`.  |
| `const`  | [++](#uint32-10) | Returns the result of the `++` operator applied to `self`.  |
| `const`  | [-](#uint32-) | Returns the result of the `-` operator applied to `self` and `other`.  |
| `const`  | [--](#uint32--) | Returns the result of the `--` operator applied to `self`.  |
| `const`  | [..](#uint32-11) | Returns the result of the `..` operator applied to `self` and `other`.  |
| `const`  | [...](#uint32-12) | Returns the result of the `...` operator applied to `self` and `other`.  |
| `const`  | [/](#uint32-13) | Returns the result of the `/` operator applied to `self` and `other`.  |
| `const`  | [:=](#uint32-14) | Returns the result of the `:=` operator applied to `self` and `other`.  |
| `const`  | [<](#uint32-15) | Returns the result of the `<` operator applied to `self` and `other`.  |
| `const`  | [<<](#uint32-16) | Returns the result of the `<<` operator applied to `self` and `other`.  |
| `const`  | [<=](#uint32-17) | Returns the result of the `<=` operator applied to `self` and `other`.  |
| `const`  | [==](#uint32-18) | Returns the result of the `==` operator applied to `self` and `other`.  |
| `const`  | [>](#uint32-19) | Returns the result of the `>` operator applied to `self` and `other`.  |
| `const`  | [>=](#uint32-20) | Returns the result of the `>=` operator applied to `self` and `other`.  |
| `const`  | [>>](#uint32-21) | Returns the result of the `>>` operator applied to `self` and `other`.  |
| `const`  | [[]](#uint32-22) | Returns the result of the `[]` operator applied to `self` with the given `index`.  |
| `const`  | [[]=](#uint32-23) | Returns the result of the `[]=` operator applied to `self` with the given `index` t... |
| `const`  | [^](#uint32-24) | Returns the result of the `^` operator applied to `self` and `other`.  |
| `const`  | [new](#uint32new) | Creates a new integer initialized to `value`.  |
| `const`  | [toNumber](#uint32toNumber) | Returns the value of the object as a number.  |
| `const`  | [toString](#uint32toString) | Returns the value of the object as a string.  |
| `const`  | [&#124;](#uint32-25) | Returns the result of the `&#124;` operator applied to `self` and `other`.  |
| `const`  | [&#124;&#124;](#uint32-26) | Returns the result of the `&#124;&#124;` operator applied to `self` and `other`.  |
| `const`  | [~](#uint32-27) | Returns the result of the `~` operator applied to `self`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#uint32d_ptr) | Object data.  |
| `@` `const`  | [g_lib](#uint32g_lib) | Global library handle.  |


### uint64

This class provides an unsigned integer representation encoded on 64 bits.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!](#uint64-1) | Returns the result of the `!` operator applied to `self`.  |
| `const`  | [!=](#uint64-2) | Returns the result of the `!=` operator applied to `self` and `other`.  |
| `const`  | [%](#uint64-3) | Returns the result of the `%` operator applied to `self` and `other`.  |
| `const`  | [&](#uint64-4) | Returns the result of the `&` operator applied to `self` and `other`.  |
| `const`  | [&&](#uint64-5) | Returns the result of the `&&` operator applied to `self` and `other`.  |
| `const`  | [()](#uint64-6) | Returns the result of the `()` operator applied to `self`.  |
| `const`  | [*](#uint64-7) | Returns the result of the `*` operator applied to `self` and `other`.  |
| `const`  | [**](#uint64-8) | Returns the result of the `**` operator applied to `self` and `other`.  |
| `const`  | [+](#uint64-9) | Returns the result of the `+` operator applied to `self` and `other`.  |
| `const`  | [++](#uint64-10) | Returns the result of the `++` operator applied to `self`.  |
| `const`  | [-](#uint64-) | Returns the result of the `-` operator applied to `self` and `other`.  |
| `const`  | [--](#uint64--) | Returns the result of the `--` operator applied to `self`.  |
| `const`  | [..](#uint64-11) | Returns the result of the `..` operator applied to `self` and `other`.  |
| `const`  | [...](#uint64-12) | Returns the result of the `...` operator applied to `self` and `other`.  |
| `const`  | [/](#uint64-13) | Returns the result of the `/` operator applied to `self` and `other`.  |
| `const`  | [:=](#uint64-14) | Returns the result of the `:=` operator applied to `self` and `other`.  |
| `const`  | [<](#uint64-15) | Returns the result of the `<` operator applied to `self` and `other`.  |
| `const`  | [<<](#uint64-16) | Returns the result of the `<<` operator applied to `self` and `other`.  |
| `const`  | [<=](#uint64-17) | Returns the result of the `<=` operator applied to `self` and `other`.  |
| `const`  | [==](#uint64-18) | Returns the result of the `==` operator applied to `self` and `other`.  |
| `const`  | [>](#uint64-19) | Returns the result of the `>` operator applied to `self` and `other`.  |
| `const`  | [>=](#uint64-20) | Returns the result of the `>=` operator applied to `self` and `other`.  |
| `const`  | [>>](#uint64-21) | Returns the result of the `>>` operator applied to `self` and `other`.  |
| `const`  | [[]](#uint64-22) | Returns the result of the `[]` operator applied to `self` with the given `index`.  |
| `const`  | [[]=](#uint64-23) | Returns the result of the `[]=` operator applied to `self` with the given `index` t... |
| `const`  | [^](#uint64-24) | Returns the result of the `^` operator applied to `self` and `other`.  |
| `const`  | [new](#uint64new) | Creates a new integer initialized to `value`.  |
| `const`  | [toNumber](#uint64toNumber) | Returns the value of the object as a number.  |
| `const`  | [toString](#uint64toString) | Returns the value of the object as a string.  |
| `const`  | [&#124;](#uint64-25) | Returns the result of the `&#124;` operator applied to `self` and `other`.  |
| `const`  | [&#124;&#124;](#uint64-26) | Returns the result of the `&#124;&#124;` operator applied to `self` and `other`.  |
| `const`  | [~](#uint64-27) | Returns the result of the `~` operator applied to `self`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#uint64d_ptr) | Object data.  |
| `@` `const`  | [g_lib](#uint64g_lib) | Global library handle.  |


### uint8

This class provides an unsigned integer representation encoded on 8 bits.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!](#uint8-1) | Returns the result of the `!` operator applied to `self`.  |
| `const`  | [!=](#uint8-2) | Returns the result of the `!=` operator applied to `self` and `other`.  |
| `const`  | [%](#uint8-3) | Returns the result of the `%` operator applied to `self` and `other`.  |
| `const`  | [&](#uint8-4) | Returns the result of the `&` operator applied to `self` and `other`.  |
| `const`  | [&&](#uint8-5) | Returns the result of the `&&` operator applied to `self` and `other`.  |
| `const`  | [()](#uint8-6) | Returns the result of the `()` operator applied to `self`.  |
| `const`  | [*](#uint8-7) | Returns the result of the `*` operator applied to `self` and `other`.  |
| `const`  | [**](#uint8-8) | Returns the result of the `**` operator applied to `self` and `other`.  |
| `const`  | [+](#uint8-9) | Returns the result of the `+` operator applied to `self` and `other`.  |
| `const`  | [++](#uint8-10) | Returns the result of the `++` operator applied to `self`.  |
| `const`  | [-](#uint8-) | Returns the result of the `-` operator applied to `self` and `other`.  |
| `const`  | [--](#uint8--) | Returns the result of the `--` operator applied to `self`.  |
| `const`  | [..](#uint8-11) | Returns the result of the `..` operator applied to `self` and `other`.  |
| `const`  | [...](#uint8-12) | Returns the result of the `...` operator applied to `self` and `other`.  |
| `const`  | [/](#uint8-13) | Returns the result of the `/` operator applied to `self` and `other`.  |
| `const`  | [:=](#uint8-14) | Returns the result of the `:=` operator applied to `self` and `other`.  |
| `const`  | [<](#uint8-15) | Returns the result of the `<` operator applied to `self` and `other`.  |
| `const`  | [<<](#uint8-16) | Returns the result of the `<<` operator applied to `self` and `other`.  |
| `const`  | [<=](#uint8-17) | Returns the result of the `<=` operator applied to `self` and `other`.  |
| `const`  | [==](#uint8-18) | Returns the result of the `==` operator applied to `self` and `other`.  |
| `const`  | [>](#uint8-19) | Returns the result of the `>` operator applied to `self` and `other`.  |
| `const`  | [>=](#uint8-20) | Returns the result of the `>=` operator applied to `self` and `other`.  |
| `const`  | [>>](#uint8-21) | Returns the result of the `>>` operator applied to `self` and `other`.  |
| `const`  | [[]](#uint8-22) | Returns the result of the `[]` operator applied to `self` with the given `index`.  |
| `const`  | [[]=](#uint8-23) | Returns the result of the `[]=` operator applied to `self` with the given `index` t... |
| `const`  | [^](#uint8-24) | Returns the result of the `^` operator applied to `self` and `other`.  |
| `const`  | [new](#uint8new) | Creates a new integer initialized to `value`.  |
| `const`  | [toNumber](#uint8toNumber) | Returns the value of the object as a number.  |
| `const`  | [toString](#uint8toString) | Returns the value of the object as a string.  |
| `const`  | [&#124;](#uint8-25) | Returns the result of the `&#124;` operator applied to `self` and `other`.  |
| `const`  | [&#124;&#124;](#uint8-26) | Returns the result of the `&#124;&#124;` operator applied to `self` and `other`.  |
| `const`  | [~](#uint8-27) | Returns the result of the `~` operator applied to `self`.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#uint8d_ptr) | Object data.  |
| `@` `const`  | [g_lib](#uint8g_lib) | Global library handle.  |



## Functions

* [toInt16](#toInt16)
* [toInt32](#toInt32)
* [toInt64](#toInt64)
* [toInt8](#toInt8)
* [toUInt16](#toUInt16)
* [toUInt32](#toUInt32)
* [toUInt64](#toUInt64)
* [toUInt8](#toUInt8)

## Descriptions

### int16.!

`def (self)`

Returns the result of the `!` operator applied to `self`.

### int16.!=

`def (self, other)`

Returns the result of the `!=` operator applied to `self` and `other`.

### int16.%

`def (self, other)`

Returns the result of the `%` operator applied to `self` and `other`.

### int16.&

`def (self, other)`

Returns the result of the `&` operator applied to `self` and `other`.

### int16.&&

`def (self, other)`

Returns the result of the `&&` operator applied to `self` and `other`.

### int16.()

`def (self)`

Returns the result of the `()` operator applied to `self`.

### int16.*

`def (self, other)`

Returns the result of the `*` operator applied to `self` and `other`.

### int16.**

`def (self, other)`

Returns the result of the `**` operator applied to `self` and `other`.

### int16.+

`def (self, other)`

Returns the result of the `+` operator applied to `self` and `other`.

`def (self)`

Returns the result of the `+` operator applied to `self`.

### int16.++

`def (self)`

Returns the result of the `++` operator applied to `self`.

### int16.-

`def (self, other)`

Returns the result of the `-` operator applied to `self` and `other`.

`def (self)`

Returns the result of the `-` operator applied to `self`.

### int16.--

`def (self)`

Returns the result of the `--` operator applied to `self`.

### int16...

`def (self, other)`

Returns the result of the `..` operator applied to `self` and `other`.

### int16....

`def (self, other)`

Returns the result of the `...` operator applied to `self` and `other`.

### int16./

`def (self, other)`

Returns the result of the `/` operator applied to `self` and `other`.

### int16.:=

`def (self, other)`

Returns the result of the `:=` operator applied to `self` and `other`.

### int16.<

`def (self, other)`

Returns the result of the `<` operator applied to `self` and `other`.

### int16.<<

`def (self, other)`

Returns the result of the `<<` operator applied to `self` and `other`.

### int16.<=

`def (self, other)`

Returns the result of the `<=` operator applied to `self` and `other`.

### int16.==

`def (self, other)`

Returns the result of the `==` operator applied to `self` and `other`.

### int16.>

`def (self, other)`

Returns the result of the `>` operator applied to `self` and `other`.

### int16.>=

`def (self, other)`

Returns the result of the `>=` operator applied to `self` and `other`.

### int16.>>

`def (self, other)`

Returns the result of the `>>` operator applied to `self` and `other`.

### int16.[]

`def (self, index)`

Returns the result of the `[]` operator applied to `self` with the given
`index`.

### int16.[]=

`def (self, index, value)`

Returns the result of the `[]=` operator applied to `self` with the given
`index` to set the element to `value`.

### int16.^

`def (self, other)`

Returns the result of the `^` operator applied to `self` and `other`.

### int16.d_ptr

`null`

Object data.

### int16.g_lib

`lib ('libmint-mint')`

Global library handle.

### int16.new

`def (self, value = 0)`

Creates a new integer initialized to `value`.

### int16.toNumber

`def (const self)`

Returns the value of the object as a number.

### int16.toString

`def (const self)`

Returns the value of the object as a string.

### int16.|

`def (self, other)`

Returns the result of the `|` operator applied to `self` and `other`.

### int16.||

`def (self, other)`

Returns the result of the `||` operator applied to `self` and `other`.

### int16.~

`def (self)`

Returns the result of the `~` operator applied to `self`.

### int32.!

`def (self)`

Returns the result of the `!` operator applied to `self`.

### int32.!=

`def (self, other)`

Returns the result of the `!=` operator applied to `self` and `other`.

### int32.%

`def (self, other)`

Returns the result of the `%` operator applied to `self` and `other`.

### int32.&

`def (self, other)`

Returns the result of the `&` operator applied to `self` and `other`.

### int32.&&

`def (self, other)`

Returns the result of the `&&` operator applied to `self` and `other`.

### int32.()

`def (self)`

Returns the result of the `()` operator applied to `self`.

### int32.*

`def (self, other)`

Returns the result of the `*` operator applied to `self` and `other`.

### int32.**

`def (self, other)`

Returns the result of the `**` operator applied to `self` and `other`.

### int32.+

`def (self, other)`

Returns the result of the `+` operator applied to `self` and `other`.

`def (self)`

Returns the result of the `+` operator applied to `self`.

### int32.++

`def (self)`

Returns the result of the `++` operator applied to `self`.

### int32.-

`def (self, other)`

Returns the result of the `-` operator applied to `self` and `other`.

`def (self)`

Returns the result of the `-` operator applied to `self`.

### int32.--

`def (self)`

Returns the result of the `--` operator applied to `self`.

### int32...

`def (self, other)`

Returns the result of the `..` operator applied to `self` and `other`.

### int32....

`def (self, other)`

Returns the result of the `...` operator applied to `self` and `other`.

### int32./

`def (self, other)`

Returns the result of the `/` operator applied to `self` and `other`.

### int32.:=

`def (self, other)`

Returns the result of the `:=` operator applied to `self` and `other`.

### int32.<

`def (self, other)`

Returns the result of the `<` operator applied to `self` and `other`.

### int32.<<

`def (self, other)`

Returns the result of the `<<` operator applied to `self` and `other`.

### int32.<=

`def (self, other)`

Returns the result of the `<=` operator applied to `self` and `other`.

### int32.==

`def (self, other)`

Returns the result of the `==` operator applied to `self` and `other`.

### int32.>

`def (self, other)`

Returns the result of the `>` operator applied to `self` and `other`.

### int32.>=

`def (self, other)`

Returns the result of the `>=` operator applied to `self` and `other`.

### int32.>>

`def (self, other)`

Returns the result of the `>>` operator applied to `self` and `other`.

### int32.[]

`def (self, index)`

Returns the result of the `[]` operator applied to `self` with the given
`index`.

### int32.[]=

`def (self, index, value)`

Returns the result of the `[]=` operator applied to `self` with the given
`index` to set the element to `value`.

### int32.^

`def (self, other)`

Returns the result of the `^` operator applied to `self` and `other`.

### int32.d_ptr

`null`

Object data.

### int32.g_lib

`lib ('libmint-mint')`

Global library handle.

### int32.new

`def (self, value = 0)`

Creates a new integer initialized to `value`.

### int32.toNumber

`def (const self)`

Returns the value of the object as a number.

### int32.toString

`def (const self)`

Returns the value of the object as a string.

### int32.|

`def (self, other)`

Returns the result of the `|` operator applied to `self` and `other`.

### int32.||

`def (self, other)`

Returns the result of the `||` operator applied to `self` and `other`.

### int32.~

`def (self)`

Returns the result of the `~` operator applied to `self`.

### int64.!

`def (self)`

Returns the result of the `!` operator applied to `self`.

### int64.!=

`def (self, other)`

Returns the result of the `!=` operator applied to `self` and `other`.

### int64.%

`def (self, other)`

Returns the result of the `%` operator applied to `self` and `other`.

### int64.&

`def (self, other)`

Returns the result of the `&` operator applied to `self` and `other`.

### int64.&&

`def (self, other)`

Returns the result of the `&&` operator applied to `self` and `other`.

### int64.()

`def (self)`

Returns the result of the `()` operator applied to `self`.

### int64.*

`def (self, other)`

Returns the result of the `*` operator applied to `self` and `other`.

### int64.**

`def (self, other)`

Returns the result of the `**` operator applied to `self` and `other`.

### int64.+

`def (self, other)`

Returns the result of the `+` operator applied to `self` and `other`.

`def (self)`

Returns the result of the `+` operator applied to `self`.

### int64.++

`def (self)`

Returns the result of the `++` operator applied to `self`.

### int64.-

`def (self, other)`

Returns the result of the `-` operator applied to `self` and `other`.

`def (self)`

Returns the result of the `-` operator applied to `self`.

### int64.--

`def (self)`

Returns the result of the `--` operator applied to `self`.

### int64...

`def (self, other)`

Returns the result of the `..` operator applied to `self` and `other`.

### int64....

`def (self, other)`

Returns the result of the `...` operator applied to `self` and `other`.

### int64./

`def (self, other)`

Returns the result of the `/` operator applied to `self` and `other`.

### int64.:=

`def (self, other)`

Returns the result of the `:=` operator applied to `self` and `other`.

### int64.<

`def (self, other)`

Returns the result of the `<` operator applied to `self` and `other`.

### int64.<<

`def (self, other)`

Returns the result of the `<<` operator applied to `self` and `other`.

### int64.<=

`def (self, other)`

Returns the result of the `<=` operator applied to `self` and `other`.

### int64.==

`def (self, other)`

Returns the result of the `==` operator applied to `self` and `other`.

### int64.>

`def (self, other)`

Returns the result of the `>` operator applied to `self` and `other`.

### int64.>=

`def (self, other)`

Returns the result of the `>=` operator applied to `self` and `other`.

### int64.>>

`def (self, other)`

Returns the result of the `>>` operator applied to `self` and `other`.

### int64.[]

`def (self, index)`

Returns the result of the `[]` operator applied to `self` with the given
`index`.

### int64.[]=

`def (self, index, value)`

Returns the result of the `[]=` operator applied to `self` with the given
`index` to set the element to `value`.

### int64.^

`def (self, other)`

Returns the result of the `^` operator applied to `self` and `other`.

### int64.d_ptr

`null`

Object data.

### int64.g_lib

`lib ('libmint-mint')`

Global library handle.

### int64.new

`def (self, value = 0)`

Creates a new integer initialized to `value`.

### int64.toNumber

`def (const self)`

Returns the value of the object as a number.

### int64.toString

`def (const self)`

Returns the value of the object as a string.

### int64.|

`def (self, other)`

Returns the result of the `|` operator applied to `self` and `other`.

### int64.||

`def (self, other)`

Returns the result of the `||` operator applied to `self` and `other`.

### int64.~

`def (self)`

Returns the result of the `~` operator applied to `self`.

### int8.!

`def (self)`

Returns the result of the `!` operator applied to `self`.

### int8.!=

`def (self, other)`

Returns the result of the `!=` operator applied to `self` and `other`.

### int8.%

`def (self, other)`

Returns the result of the `%` operator applied to `self` and `other`.

### int8.&

`def (self, other)`

Returns the result of the `&` operator applied to `self` and `other`.

### int8.&&

`def (self, other)`

Returns the result of the `&&` operator applied to `self` and `other`.

### int8.()

`def (self)`

Returns the result of the `()` operator applied to `self`.

### int8.*

`def (self, other)`

Returns the result of the `*` operator applied to `self` and `other`.

### int8.**

`def (self, other)`

Returns the result of the `**` operator applied to `self` and `other`.

### int8.+

`def (self, other)`

Returns the result of the `+` operator applied to `self` and `other`.

`def (self)`

Returns the result of the `+` operator applied to `self`.

### int8.++

`def (self)`

Returns the result of the `++` operator applied to `self`.

### int8.-

`def (self, other)`

Returns the result of the `-` operator applied to `self` and `other`.

`def (self)`

Returns the result of the `-` operator applied to `self`.

### int8.--

`def (self)`

Returns the result of the `--` operator applied to `self`.

### int8...

`def (self, other)`

Returns the result of the `..` operator applied to `self` and `other`.

### int8....

`def (self, other)`

Returns the result of the `...` operator applied to `self` and `other`.

### int8./

`def (self, other)`

Returns the result of the `/` operator applied to `self` and `other`.

### int8.:=

`def (self, other)`

Returns the result of the `:=` operator applied to `self` and `other`.

### int8.<

`def (self, other)`

Returns the result of the `<` operator applied to `self` and `other`.

### int8.<<

`def (self, other)`

Returns the result of the `<<` operator applied to `self` and `other`.

### int8.<=

`def (self, other)`

Returns the result of the `<=` operator applied to `self` and `other`.

### int8.==

`def (self, other)`

Returns the result of the `==` operator applied to `self` and `other`.

### int8.>

`def (self, other)`

Returns the result of the `>` operator applied to `self` and `other`.

### int8.>=

`def (self, other)`

Returns the result of the `>=` operator applied to `self` and `other`.

### int8.>>

`def (self, other)`

Returns the result of the `>>` operator applied to `self` and `other`.

### int8.[]

`def (self, index)`

Returns the result of the `[]` operator applied to `self` with the given
`index`.

### int8.[]=

`def (self, index, value)`

Returns the result of the `[]=` operator applied to `self` with the given
`index` to set the element to `value`.

### int8.^

`def (self, other)`

Returns the result of the `^` operator applied to `self` and `other`.

### int8.d_ptr

`null`

Object data.

### int8.g_lib

`lib ('libmint-mint')`

Global library handle.

### int8.new

`def (self, value = 0)`

Creates a new integer initialized to `value`.

### int8.toNumber

`def (const self)`

Returns the value of the object as a number.

### int8.toString

`def (const self)`

Returns the value of the object as a string.

### int8.|

`def (self, other)`

Returns the result of the `|` operator applied to `self` and `other`.

### int8.||

`def (self, other)`

Returns the result of the `||` operator applied to `self` and `other`.

### int8.~

`def (self)`

Returns the result of the `~` operator applied to `self`.

### toInt16

`def (self)`

Converts `self` to [int16](mint.int-types#int16). If `value` is already a [int16](mint.int-types#int16), the object is returned; otherwise, if it provides a
`toInt16` method, the result of the method call is returned; otherwise, a new object is created.

### toInt32

`def (self)`

Converts `self` to [int32](mint.int-types#int32). If `value` is already a [int32](mint.int-types#int32), the object is returned; otherwise, if it provides a
`toInt32` method, the result of the method call is returned; otherwise, a new object is created.

### toInt64

`def (self)`

Converts `self` to [int64](mint.int-types#int64). If `value` is already a [int64](mint.int-types#int64), the object is returned; otherwise, if it provides a
`toInt64` method, the result of the method call is returned; otherwise, a new object is created.

### toInt8

`def (self)`

Converts `self` to [int8](mint.int-types#int8). If `value` is already a [int8](mint.int-types#int8), the object is returned; otherwise, if it provides a
`toInt8` method, the result of the method call is returned; otherwise, a new object is created.

### toUInt16

`def (self)`

Converts `self` to [uint16](mint.int-types#uint16). If `value` is already a [uint16](mint.int-types#uint16), the object is returned; otherwise, if it provides a
`toUInt16` method, the result of the method call is returned; otherwise, a new object is created.

### toUInt32

`def (self)`

Converts `self` to [uint32](mint.int-types#uint32). If `value` is already a [uint32](mint.int-types#uint32), the object is returned; otherwise, if it provides a
`toUInt32` method, the result of the method call is returned; otherwise, a new object is created.

### toUInt64

`def (self)`

Converts `self` to [uint64](mint.int-types#uint64). If `value` is already a [uint64](mint.int-types#uint64), the object is returned; otherwise, if it provides a
`toUInt64` method, the result of the method call is returned; otherwise, a new object is created.

### toUInt8

`def (self)`

Converts `self` to [uint8](mint.int-types#uint8). If `value` is already a [uint8](mint.int-types#uint8), the object is returned; otherwise, if it provides a
`toUInt8` method, the result of the method call is returned; otherwise, a new object is created.

### uint16.!

`def (self)`

Returns the result of the `!` operator applied to `self`.

### uint16.!=

`def (self, other)`

Returns the result of the `!=` operator applied to `self` and `other`.

### uint16.%

`def (self, other)`

Returns the result of the `%` operator applied to `self` and `other`.

### uint16.&

`def (self, other)`

Returns the result of the `&` operator applied to `self` and `other`.

### uint16.&&

`def (self, other)`

Returns the result of the `&&` operator applied to `self` and `other`.

### uint16.()

`def (self)`

Returns the result of the `()` operator applied to `self`.

### uint16.*

`def (self, other)`

Returns the result of the `*` operator applied to `self` and `other`.

### uint16.**

`def (self, other)`

Returns the result of the `**` operator applied to `self` and `other`.

### uint16.+

`def (self, other)`

Returns the result of the `+` operator applied to `self` and `other`.

`def (self)`

Returns the result of the `+` operator applied to `self`.

### uint16.++

`def (self)`

Returns the result of the `++` operator applied to `self`.

### uint16.-

`def (self, other)`

Returns the result of the `-` operator applied to `self` and `other`.

### uint16.--

`def (self)`

Returns the result of the `--` operator applied to `self`.

### uint16...

`def (self, other)`

Returns the result of the `..` operator applied to `self` and `other`.

### uint16....

`def (self, other)`

Returns the result of the `...` operator applied to `self` and `other`.

### uint16./

`def (self, other)`

Returns the result of the `/` operator applied to `self` and `other`.

### uint16.:=

`def (self, other)`

Returns the result of the `:=` operator applied to `self` and `other`.

### uint16.<

`def (self, other)`

Returns the result of the `<` operator applied to `self` and `other`.

### uint16.<<

`def (self, other)`

Returns the result of the `<<` operator applied to `self` and `other`.

### uint16.<=

`def (self, other)`

Returns the result of the `<=` operator applied to `self` and `other`.

### uint16.==

`def (self, other)`

Returns the result of the `==` operator applied to `self` and `other`.

### uint16.>

`def (self, other)`

Returns the result of the `>` operator applied to `self` and `other`.

### uint16.>=

`def (self, other)`

Returns the result of the `>=` operator applied to `self` and `other`.

### uint16.>>

`def (self, other)`

Returns the result of the `>>` operator applied to `self` and `other`.

### uint16.[]

`def (self, index)`

Returns the result of the `[]` operator applied to `self` with the given
`index`.

### uint16.[]=

`def (self, index, value)`

Returns the result of the `[]=` operator applied to `self` with the given
`index` to set the element to `value`.

### uint16.^

`def (self, other)`

Returns the result of the `^` operator applied to `self` and `other`.

### uint16.d_ptr

`null`

Object data.

### uint16.g_lib

`lib ('libmint-mint')`

Global library handle.

### uint16.new

`def (self, value = 0)`

Creates a new integer initialized to `value`.

### uint16.toNumber

`def (const self)`

Returns the value of the object as a number.

### uint16.toString

`def (const self)`

Returns the value of the object as a string.

### uint16.|

`def (self, other)`

Returns the result of the `|` operator applied to `self` and `other`.

### uint16.||

`def (self, other)`

Returns the result of the `||` operator applied to `self` and `other`.

### uint16.~

`def (self)`

Returns the result of the `~` operator applied to `self`.

### uint32.!

`def (self)`

Returns the result of the `!` operator applied to `self`.

### uint32.!=

`def (self, other)`

Returns the result of the `!=` operator applied to `self` and `other`.

### uint32.%

`def (self, other)`

Returns the result of the `%` operator applied to `self` and `other`.

### uint32.&

`def (self, other)`

Returns the result of the `&` operator applied to `self` and `other`.

### uint32.&&

`def (self, other)`

Returns the result of the `&&` operator applied to `self` and `other`.

### uint32.()

`def (self)`

Returns the result of the `()` operator applied to `self`.

### uint32.*

`def (self, other)`

Returns the result of the `*` operator applied to `self` and `other`.

### uint32.**

`def (self, other)`

Returns the result of the `**` operator applied to `self` and `other`.

### uint32.+

`def (self, other)`

Returns the result of the `+` operator applied to `self` and `other`.

`def (self)`

Returns the result of the `+` operator applied to `self`.

### uint32.++

`def (self)`

Returns the result of the `++` operator applied to `self`.

### uint32.-

`def (self, other)`

Returns the result of the `-` operator applied to `self` and `other`.

### uint32.--

`def (self)`

Returns the result of the `--` operator applied to `self`.

### uint32...

`def (self, other)`

Returns the result of the `..` operator applied to `self` and `other`.

### uint32....

`def (self, other)`

Returns the result of the `...` operator applied to `self` and `other`.

### uint32./

`def (self, other)`

Returns the result of the `/` operator applied to `self` and `other`.

### uint32.:=

`def (self, other)`

Returns the result of the `:=` operator applied to `self` and `other`.

### uint32.<

`def (self, other)`

Returns the result of the `<` operator applied to `self` and `other`.

### uint32.<<

`def (self, other)`

Returns the result of the `<<` operator applied to `self` and `other`.

### uint32.<=

`def (self, other)`

Returns the result of the `<=` operator applied to `self` and `other`.

### uint32.==

`def (self, other)`

Returns the result of the `==` operator applied to `self` and `other`.

### uint32.>

`def (self, other)`

Returns the result of the `>` operator applied to `self` and `other`.

### uint32.>=

`def (self, other)`

Returns the result of the `>=` operator applied to `self` and `other`.

### uint32.>>

`def (self, other)`

Returns the result of the `>>` operator applied to `self` and `other`.

### uint32.[]

`def (self, index)`

Returns the result of the `[]` operator applied to `self` with the given
`index`.

### uint32.[]=

`def (self, index, value)`

Returns the result of the `[]=` operator applied to `self` with the given
`index` to set the element to `value`.

### uint32.^

`def (self, other)`

Returns the result of the `^` operator applied to `self` and `other`.

### uint32.d_ptr

`null`

Object data.

### uint32.g_lib

`lib ('libmint-mint')`

Global library handle.

### uint32.new

`def (self, value = 0)`

Creates a new integer initialized to `value`.

### uint32.toNumber

`def (const self)`

Returns the value of the object as a number.

### uint32.toString

`def (const self)`

Returns the value of the object as a string.

### uint32.|

`def (self, other)`

Returns the result of the `|` operator applied to `self` and `other`.

### uint32.||

`def (self, other)`

Returns the result of the `||` operator applied to `self` and `other`.

### uint32.~

`def (self)`

Returns the result of the `~` operator applied to `self`.

### uint64.!

`def (self)`

Returns the result of the `!` operator applied to `self`.

### uint64.!=

`def (self, other)`

Returns the result of the `!=` operator applied to `self` and `other`.

### uint64.%

`def (self, other)`

Returns the result of the `%` operator applied to `self` and `other`.

### uint64.&

`def (self, other)`

Returns the result of the `&` operator applied to `self` and `other`.

### uint64.&&

`def (self, other)`

Returns the result of the `&&` operator applied to `self` and `other`.

### uint64.()

`def (self)`

Returns the result of the `()` operator applied to `self`.

### uint64.*

`def (self, other)`

Returns the result of the `*` operator applied to `self` and `other`.

### uint64.**

`def (self, other)`

Returns the result of the `**` operator applied to `self` and `other`.

### uint64.+

`def (self, other)`

Returns the result of the `+` operator applied to `self` and `other`.

`def (self)`

Returns the result of the `+` operator applied to `self`.

### uint64.++

`def (self)`

Returns the result of the `++` operator applied to `self`.

### uint64.-

`def (self, other)`

Returns the result of the `-` operator applied to `self` and `other`.

### uint64.--

`def (self)`

Returns the result of the `--` operator applied to `self`.

### uint64...

`def (self, other)`

Returns the result of the `..` operator applied to `self` and `other`.

### uint64....

`def (self, other)`

Returns the result of the `...` operator applied to `self` and `other`.

### uint64./

`def (self, other)`

Returns the result of the `/` operator applied to `self` and `other`.

### uint64.:=

`def (self, other)`

Returns the result of the `:=` operator applied to `self` and `other`.

### uint64.<

`def (self, other)`

Returns the result of the `<` operator applied to `self` and `other`.

### uint64.<<

`def (self, other)`

Returns the result of the `<<` operator applied to `self` and `other`.

### uint64.<=

`def (self, other)`

Returns the result of the `<=` operator applied to `self` and `other`.

### uint64.==

`def (self, other)`

Returns the result of the `==` operator applied to `self` and `other`.

### uint64.>

`def (self, other)`

Returns the result of the `>` operator applied to `self` and `other`.

### uint64.>=

`def (self, other)`

Returns the result of the `>=` operator applied to `self` and `other`.

### uint64.>>

`def (self, other)`

Returns the result of the `>>` operator applied to `self` and `other`.

### uint64.[]

`def (self, index)`

Returns the result of the `[]` operator applied to `self` with the given
`index`.

### uint64.[]=

`def (self, index, value)`

Returns the result of the `[]=` operator applied to `self` with the given
`index` to set the element to `value`.

### uint64.^

`def (self, other)`

Returns the result of the `^` operator applied to `self` and `other`.

### uint64.d_ptr

`null`

Object data.

### uint64.g_lib

`lib ('libmint-mint')`

Global library handle.

### uint64.new

`def (self, value = 0)`

Creates a new integer initialized to `value`.

### uint64.toNumber

`def (const self)`

Returns the value of the object as a number.

### uint64.toString

`def (const self)`

Returns the value of the object as a string.

### uint64.|

`def (self, other)`

Returns the result of the `|` operator applied to `self` and `other`.

### uint64.||

`def (self, other)`

Returns the result of the `||` operator applied to `self` and `other`.

### uint64.~

`def (self)`

Returns the result of the `~` operator applied to `self`.

### uint8.!

`def (self)`

Returns the result of the `!` operator applied to `self`.

### uint8.!=

`def (self, other)`

Returns the result of the `!=` operator applied to `self` and `other`.

### uint8.%

`def (self, other)`

Returns the result of the `%` operator applied to `self` and `other`.

### uint8.&

`def (self, other)`

Returns the result of the `&` operator applied to `self` and `other`.

### uint8.&&

`def (self, other)`

Returns the result of the `&&` operator applied to `self` and `other`.

### uint8.()

`def (self)`

Returns the result of the `()` operator applied to `self`.

### uint8.*

`def (self, other)`

Returns the result of the `*` operator applied to `self` and `other`.

### uint8.**

`def (self, other)`

Returns the result of the `**` operator applied to `self` and `other`.

### uint8.+

`def (self, other)`

Returns the result of the `+` operator applied to `self` and `other`.

`def (self)`

Returns the result of the `+` operator applied to `self`.

### uint8.++

`def (self)`

Returns the result of the `++` operator applied to `self`.

### uint8.-

`def (self, other)`

Returns the result of the `-` operator applied to `self` and `other`.

### uint8.--

`def (self)`

Returns the result of the `--` operator applied to `self`.

### uint8...

`def (self, other)`

Returns the result of the `..` operator applied to `self` and `other`.

### uint8....

`def (self, other)`

Returns the result of the `...` operator applied to `self` and `other`.

### uint8./

`def (self, other)`

Returns the result of the `/` operator applied to `self` and `other`.

### uint8.:=

`def (self, other)`

Returns the result of the `:=` operator applied to `self` and `other`.

### uint8.<

`def (self, other)`

Returns the result of the `<` operator applied to `self` and `other`.

### uint8.<<

`def (self, other)`

Returns the result of the `<<` operator applied to `self` and `other`.

### uint8.<=

`def (self, other)`

Returns the result of the `<=` operator applied to `self` and `other`.

### uint8.==

`def (self, other)`

Returns the result of the `==` operator applied to `self` and `other`.

### uint8.>

`def (self, other)`

Returns the result of the `>` operator applied to `self` and `other`.

### uint8.>=

`def (self, other)`

Returns the result of the `>=` operator applied to `self` and `other`.

### uint8.>>

`def (self, other)`

Returns the result of the `>>` operator applied to `self` and `other`.

### uint8.[]

`def (self, index)`

Returns the result of the `[]` operator applied to `self` with the given
`index`.

### uint8.[]=

`def (self, index, value)`

Returns the result of the `[]=` operator applied to `self` with the given
`index` to set the element to `value`.

### uint8.^

`def (self, other)`

Returns the result of the `^` operator applied to `self` and `other`.

### uint8.d_ptr

`null`

Object data.

### uint8.g_lib

`lib ('libmint-mint')`

Global library handle.

### uint8.new

`def (self, value = 0)`

Creates a new integer initialized to `value`.

### uint8.toNumber

`def (const self)`

Returns the value of the object as a number.

### uint8.toString

`def (const self)`

Returns the value of the object as a string.

### uint8.|

`def (self, other)`

Returns the result of the `|` operator applied to `self` and `other`.

### uint8.||

`def (self, other)`

Returns the result of the `||` operator applied to `self` and `other`.

### uint8.~

`def (self)`

Returns the result of the `~` operator applied to `self`.

