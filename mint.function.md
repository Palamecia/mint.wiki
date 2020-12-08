# Module

`load mint.function`


This module provides tools to extend functions capabilities.


# Classes

## Callback


This class provides a context to call a function or a method indirectly.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [()](#Callback-1) | Calls the callback with the given parameters and returns the callback's retur... |
| `-`  | [func](#Callbackfunc) |  |
| `+`  | [getFunction](#CallbackgetFunction) | Returns the callback's function or method.  |
| `+`  | [getObject](#CallbackgetObject) | Returns the callback's object or `none` if the callback is not a callback on ... |
| `-`  | [memberInfos](#CallbackmemberInfos) |  |
| `+`  | [new](#Callbacknew) | Creates a new callback on the `func` function.  |
| `-`  | [object](#Callbackobject) |  |


# Descriptions

## Callback.()

`def (self, ...)`


Calls the callback with the given parameters and returns the callback's
return value.


## Callback.func

`null`



## Callback.getFunction

`def (self)`


Returns the callback's function or method.


## Callback.getObject

`def (self)`


Returns the callback's object or `none` if the callback is not a callback
on an object member.


## Callback.memberInfos

`none`



## Callback.new

`def (self, func)`


Creates a new callback on the `func` function.


`def (self, object, member)`


Creates a new callback on the `member` member of the `object` object. The
member can either be a member function of `object` or a member name.

If `object` has no member `member` , `none` is returned.


## Callback.object

`none`



