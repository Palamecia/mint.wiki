# Module

`load mint.type`


This module provides functions to manage types.


# Functions

* [array](#array)
* [boolean](#boolean)
* [copy](#copy)
* [disable_copy](#disable_copy)
* [get_member_owner](#get_member_owner)
* [hash](#hash)
* [is_base_of](#is_base_of)
* [is_class](#is_class)
* [is_copyable](#is_copyable)
* [is_object](#is_object)
* [new](#new)
* [number](#number)
* [regex](#regex)
* [set_member_owner](#set_member_owner)
* [string](#string)
* [super](#super)

# Descriptions

## array

`def (value = [])`


Converts `value` to `array` . If `value` is already a `array` , it is
returned; otherwise, if it provides a `toArray` method, the result of the
method call is returned; otherwise, a built-in cast is performed.


## boolean

`def (value = false)`


Converts `value` to `boolean` . If `value` is already a `boolean` , it is
returned; otherwise, if it provides a `toBoolean` method, the result of the
method call is returned; otherwise, a built-in cast is performed.


## copy

`def (value)`


Copy the value of `value` . If `value` provides a `clone` method, the result
of the method call is returned; otherwise a built-in copy operation is
performed.


## disable_copy

`def (type)`


Disable the built-in copy operation for `type` . Returns `true` if the built-in
copy operation can be disabled; otherwise returns `false` . The `type`
parameter can either be a class or an object.


## get_member_owner

`def (type, member_name)`


Returns the owner class of the member named `member_name` in the class `type` .
If no owner class can be found, `none` is returned.


## hash

`def (value = {})`


Converts `value` to `hash` . If `value` is already a `hash` , it is
returned; otherwise, if it provides a `toHash` method, the result of the
method call is returned; otherwise, a built-in cast is performed.


## is_base_of

`def (base, type)`


Returns `true` if `base` is a base class of `type` ; otherwise returns `false` .


## is_class

`def (object)`


Returns `true` if `object` is a non instanciated class; otherwise returns `false` .


## is_copyable

`def (type)`


Returns `true` if the built-in copy operation can be applied to `type` ; otherwise
returns `false` . The `type` parameter can either be a class or an object.


## is_object

`def (object)`


Returns `true` if `object` is an instanciated object; otherwise returns `false` .


## new

`def (type, ...)`


Creates a new instance of `type` . The `type` parameter can either be a cast
function of this module, a class or a type name. Extra arguments are passed
to the cast function or constructor called.

Example :
```mint
other = new(typeof value)
```

> Note : if `type` is an object, the type of `type` is used instead.


## number

`def (value = 0)`


Converts `value` to `number` . If `value` is already a `number` , it is
returned; otherwise, if it provides a `toNumber` method, the result of the
method call is returned; otherwise, a built-in cast is performed.


## regex

`def (value = /.* /)`


Converts `value` to `regex` . If `value` is already a `regex` , it is
returned; otherwise, if it provides a `toRegex` method, the result of the
method call is returned; otherwise, a built-in cast is performed.


## set_member_owner

`def (type, member_name, owner)`


Set the owner class of the member named `member_name` in the class `type` to
`owner` . Returns `true` if the owner was successfuly changed; otherwise
returns `false` .


## string

`def (value = '')`


Converts `value` to `string` . If `value` is already a `string` , it is
returned; otherwise, if it provides a `toString` method, the result of the
method call is returned; otherwise, a built-in cast is performed.


## super

`def (type)`


Returns an array containing the base classes of `type` .


