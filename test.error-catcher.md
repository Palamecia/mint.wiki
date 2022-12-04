# Module `test.error-catcher`

## Description

`load test.error-catcher`

This module provides the [Test.ErrorCatcher](test.error-catcher#TestErrorCatcher) class which provides a context
to manage runtime error conversion to exception.

## Packages

* [[Test|Package Test]]

## Classes

### Test.ErrorCatcher

This class provides a context to manage runtime error conversion to
exception. All runtime errors reached with an instance of [Test.ErrorCatcher](test.error-catcher#TestErrorCatcher)
active will automatically be converted into [Test.RuntimeError](test.error-catcher#TestRuntimeError) and raised.

Test code can then catch the [Test.RuntimeError](test.error-catcher#TestRuntimeError) to perform tests.

**Example:**

```mn
try {
    let catcher = Test.ErrorCatcher()
    1 % 0
} catch error {
    self.expectEqual(typeof error, 'Test.RuntimeError')
    self.expectEqual(error.toString(), 'modulo by zero')
}
```

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [new](#TestErrorCatchernew) | Creates a new context.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#TestErrorCatcherd_ptr) | Internal context.  |
| `@` `const`  | [g_lib](#TestErrorCatcherg_lib) | Global library handle.  |


### Test.RuntimeError

This class provides the context of a runtime error caught by an instance
of [Test.ErrorCatcher](test.error-catcher#TestErrorCatcher).

#### Inherits

* [Exception.Exception](exception.exception#ExceptionException)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [new](#TestRuntimeErrornew) | Creates a new context. The `message` parameter provides the runtime error message. |
| `const`  | [toString](#TestRuntimeErrortoString) | Returns the runtime error message.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [message](#TestRuntimeErrormessage) | Internal error message.  |



## Descriptions

### Test.ErrorCatcher.d_ptr

`null`

Internal context.

### Test.ErrorCatcher.g_lib

`lib ('libmint-test')`

Global library handle.

### Test.ErrorCatcher.new

`def (self)`

Creates a new context.

### Test.RuntimeError.message

`none`

Internal error message.

### Test.RuntimeError.new

`def (self, message)`

Creates a new context. The `message` parameter provides the runtime
error message.

### Test.RuntimeError.toString

`def (const self)`

Returns the runtime error message.

