# Module `mint.function`

## Description

`load mint.function`

This module provides tools to extend functions capabilities.

## Classes

### AsyncCallback

This class provides a callback wrapper for async methods and functions.
It behaves like [Callback](mint.function#Callback) but awaits the wrapped async callable when it is
invoked.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!=](#AsyncCallback-1) | Returns `true` if `other` is not equal to this callback.  |
|  | [()](#AsyncCallback-2) | Invokes the wrapped async function or method and awaits its result.  |
| `const`  | [==](#AsyncCallback-3) | Returns `true` if `other` is equal to this callback.  |
| `const`  | [getFunction](#AsyncCallbackgetFunction) | Returns the callback's function or method.  |
| `const`  | [getObject](#AsyncCallbackgetObject) | Returns the callback's object or `none` if the callback is not a callback on an... |
| `const`  | [new](#AsyncCallbacknew) | Creates a new async callback from the given `func` value. The `func` parameter ca... |
| `const`  | [toString](#AsyncCallbacktoString) | Returns the callback's function or method name or a placeholder.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `%`  | [function](#AsyncCallbackfunction) | Internal function.  |
| `@` `const`  | [g_lib](#AsyncCallbackg_lib) | Global library handle.  |
| `final`  | [memberInfo](#AsyncCallbackmemberInfo) | Internal member informations.  |
| `final`  | [object](#AsyncCallbackobject) | Internal object.  |


### Callback

This class provides a context to call a function or a method indirectly.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!=](#Callback-1) | Returns `true` if `other` is not equal to this callback; otherwise returns `false`. ... |
| `const`  | [()](#Callback-2) | Calls the callback with the given parameters and returns the callback's retur... |
| `const`  | [==](#Callback-3) | Returns `true` if `other` is equal to this callback; otherwise returns `false`. Two... |
| `const`  | [getFunction](#CallbackgetFunction) | Returns the callback's function or method.  |
| `const`  | [getObject](#CallbackgetObject) | Returns the callback's object or `none` if the callback is not a callback on an... |
| `const`  | [new](#Callbacknew) | Creates a new callback from the given `func` value. The `func` parameter can be: ... |
| `const`  | [toString](#CallbacktoString) | Returns the callback's function or method name or a placeholder.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `%`  | [function](#Callbackfunction) | Internal function.  |
| `@` `const`  | [g_lib](#Callbackg_lib) | Global library handle.  |
| `final`  | [memberInfo](#CallbackmemberInfo) | Internal member informations.  |
| `final`  | [object](#Callbackobject) | Internal object.  |


### Signal

This class provides an event-driven callback mechanism. Multiple
callbacks can be connected to an instance using the [connect](#Signalconnect)
method. Each connected callback will then be called on a call to the
[()](#Signal-1) operator.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [()](#Signal-1) | Calls each callbacks connected to the signal. Parameters provided to this ope... |
| `const`  | [connect](#Signalconnect) | Connects the signal to the given `func` function. The `func` function can either ... |
| `const`  | [disconnect](#Signaldisconnect) | Disconnects the signal and the given `object` function or object. If `object` is ... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [slots](#Signalslots) | Internal connected slots list.  |



## Functions

* [()](#)
* [partial](#partial)
* [partialMethod](#partialMethod)
* [reduce](#reduce)
* [toAsyncCallback](#toAsyncCallback)
* [toCallback](#toCallback)

## Descriptions

### ()

`def`

### AsyncCallback.!=

`def (const self, const other)`

Returns `true` if `other` is not equal to this callback.

### AsyncCallback.()

`def (const self, ...)`

Invokes the wrapped async function or method and awaits its result.

### AsyncCallback.==

`def (const self, const other)`

Returns `true` if `other` is equal to this callback.

### AsyncCallback.function

`none`

Internal function.

### AsyncCallback.g_lib

`lib ('libmint-mint')`

Global library handle.

### AsyncCallback.getFunction

`def (const self)`

Returns the callback's function or method.

### AsyncCallback.getObject

`def (const self)`

Returns the callback's object or `none` if the callback is not a callback
on an object member.

### AsyncCallback.memberInfo

`none`

Internal member informations.

### AsyncCallback.new

`def (self, % func)`

Creates a new async callback from the given `func` value.

The `func` parameter can be:
* a function, which is stored as the callback function.
* an object providing a `toFunction` method, in which case the result of this method call is stored as the
callback function.
* an invocable object, i.e. an object providing a `()` method, which is stored as the callback target.

The conversion method is checked before the invocability of the object itself.

Raises [Exception.TypeError](exception.exception#ExceptionTypeError) on error.

`def (self, object, % member)`

Creates a new async callback bound to the given object member.

Raises [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation) on error.

### AsyncCallback.object

`none`

Internal object.

### AsyncCallback.toString

`def (const self)`

Returns the callback's function or method name or a placeholder.

### Callback.!=

`def (const self, const other)`

Returns `true` if `other` is not equal to this callback; otherwise
returns `false`.

Two callbacks are considered equal if they calls the same function or
the same method on the same object.

### Callback.()

`def (const self, ...)`

Calls the callback with the given parameters and returns the callback's
return value.

### Callback.==

`def (const self, const other)`

Returns `true` if `other` is equal to this callback; otherwise returns
`false`.

Two callbacks are considered equal if they calls the same function or
the same method on the same object.

### Callback.function

`none`

Internal function.

### Callback.g_lib

`lib ('libmint-mint')`

Global library handle.

### Callback.getFunction

`def (const self)`

Returns the callback's function or method.

### Callback.getObject

`def (const self)`

Returns the callback's object or `none` if the callback is not a callback
on an object member.

### Callback.memberInfo

`none`

Internal member informations.

### Callback.new

`def (self, % func)`

Creates a new callback from the given `func` value.

The `func` parameter can be:
* a function, which is stored as the callback function.
* an object providing a `toFunction` method, in which case the result of this method call is stored as the
callback function.
* an invocable object, i.e. an object providing a `()` method, which is stored as the callback target.

The conversion method is checked before the invocability of the object itself.

Raises [Exception.TypeError](exception.exception#ExceptionTypeError) on error.

`def (self, object, % member)`

Creates a new callback on the `member` member of the `object` object. The member can either be a member function
of `object` or a member name.

Raises [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation) on error.

### Callback.object

`none`

Internal object.

### Callback.toString

`def (const self)`

Returns the callback's function or method name or a placeholder.

### Signal.()

`def (const self, ...)`

Calls each callbacks connected to the signal. Parameters provided to
this operator are also provided to the callbacks.

### Signal.connect

`def (self, func)`

Connects the signal to the given `func` function. The `func` function can
either be a `function` or an instance of [Callback](mint.function#Callback).

Returns `true` if the function was correctly connected to the signal;
otherwise returns `false`.

`def (self, object, % member)`

Connects the signal to an instance of [Callback](mint.function#Callback) using the `object`
instance and the `member` method.

Returns `true` if the callback was correctly connected to the signal;
otherwise returns `false`.

### Signal.disconnect

`def (self, % object)`

Disconnects the signal and the given `object` function or object. If
`object` is not a function, each connected callback that call a method
on this object is disconnected.

The functions will no more be called by the signal.

Returns `true` if the functions were correctly disconnected from the
signal; otherwise returns `false`.

`def (self, object, % member)`

Disconnects the signal and the callback using the `object` instance
and the `member` method. The callback will no more be called by the
signal.

Returns `true` if the callback was correctly disconnected from the
signal; otherwise returns `false`.

### Signal.slots

`[]`

Internal connected slots list.

### partial

`def (func, ...)`

Returns a new function equivalent to `func` but with the extra arguments
automatically passed as first arguments.

Example:
```mn
load mint.math
const powerOfTwo = partial(pow, 2)
powerOfTwo(3) // gives 8
```

### partialMethod

`def (func, ...)`

Returns a new method equivalent to `func` but with the extra arguments
automatically passed as first arguments. This function works like [
partial](
partial) but keep the calling object instance as first parameter.

Example:
```mn
load mint.range
const startsWithDot = partialMethod(startsWith, '.')
'.local'.startsWithDot(3) // gives true
```

### reduce

`def (func, ...)`

Returns the value of the `func` binary function applied cumulatively to each
extra arguments.

### toAsyncCallback

`def (self)`

Converts `self` to [AsyncCallback](mint.function#AsyncCallback). If `value` is already an [AsyncCallback](mint.function#AsyncCallback), the object is returned; otherwise, if
it provides a `toAsyncCallback` method, the result of the method call is returned; otherwise, a new object is
created.

### toCallback

`def (self)`

Converts `self` to [Callback](mint.function#Callback). If `value` is already a [Callback](mint.function#Callback), the object is returned; otherwise, if it provides
a `toCallback` method, the result of the method call is returned; otherwise, a new object is created.

