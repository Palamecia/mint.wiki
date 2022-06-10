# Module

`load mint.function`


This module provides tools to extend functions capabilities.


# Classes

## Callback


This class provides a context to call a function or a method indirectly.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [()](#Callback-1) | Calls the callback with the given parameters and returns the callback's retur... |
| `-` `%`  | [func](#Callbackfunc) | Internal function. |
| `-` `@`  | [g_lib](#Callbackg_lib) | Global library handle. |
| `+` `const`  | [getFunction](#CallbackgetFunction) | Returns the callback's function or method.  |
| `+` `const`  | [getObject](#CallbackgetObject) | Returns the callback's object or `none` if the callback is not a callback on ... |
| `-`  | [memberInfos](#CallbackmemberInfos) | Internal member informations. |
| `+` `const`  | [new](#Callbacknew) | Creates a new callback on the `func` function.  |
| `-`  | [object](#Callbackobject) | Internal object. |
| `+` `const`  | [toString](#CallbacktoString) | Returns the callback's function or method name or a placeholder.  |

## Signal


This class provides an evenemential callback mechanisme. Multiple
callbacks can be connected to an instance using the [connect](#Signalconnect)
method. Each connected callback will then be called on a call to the
[()](#Signal-1) operator.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [()](#Signal-1) | Calls each callbacks connected to the signal. Parameters provided to this ope... |
| `+` `const`  | [connect](#Signalconnect) | Connects the signal to the given `func` function. The `func` function can eit... |
| `+` `const`  | [disconnect](#Signaldisconnect) | Disconnects the signal and the given `func` function. The function will no mo... |
| `+` `const`  | [new](#Signalnew) | Creates a new signal.  |
| `-`  | [slots](#Signalslots) | Internal connected slots list. |


# Descriptions

## Callback.()

`def (self, ...)`


Calls the callback with the given parameters and returns the callback's
return value.


## Callback.func

`none`

Internal function.

## Callback.g_lib

`lib ('libmint-mint')`

Global library handle.

## Callback.getFunction

`def (const self)`


Returns the callback's function or method.


## Callback.getObject

`def (const self)`


Returns the callback's object or `none` if the callback is not a callback
on an object member.


## Callback.memberInfos

`none`

Internal member informations.

## Callback.new

`def (self, % func)`


Creates a new callback on the `func` function.


`def (self, object, % member)`


Creates a new callback on the `member` member of the `object` object. The
member can either be a member function of `object` or a member name.

If `object` has no member `member` , `none` is returned.


## Callback.object

`none`

Internal object.

## Callback.toString

`def (const self)`


Returns the callback's function or method name or a placeholder.


## Signal.()

`def (self, ...)`


Calls each callbacks connected to the signal. Parameters provided to
this operator are also provided to the callbacks.


## Signal.connect

`def (self, func)`


Connects the signal to the given `func` function. The `func` function can
either be a `function` or an instane of [[Callback|mint.function#Callback]].

Returns `true` if the function was correctly connected to the signal;
otherwise returs `false` .


`def (self, object, % member)`


Connects the signal to an instance of [[Callback|mint.function#Callback]] using the `object`
instance and the `member` method.

Returns `true` if the callback was correctly connected to the signal;
otherwise returs `false` .


## Signal.disconnect

`def (self, object)`


Disconnects the signal and the given `func` function. The function
will no more be called by the signal.

Returns `true` if the function was correctly disconnected from the
signal; otherwise returs `false` .


`def (self, object, % member)`


Disconnects the signal and the callback using the `object` instance
and the `member` method. The callback will no more be called by the
signal.

Returns `true` if the callback was correctly disconnected from the
signal; otherwise returs `false` .


## Signal.new

`def (self)`


Creates a new signal.


## Signal.slots

`[]`

Internal connected slots list.

