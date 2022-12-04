# Module `exception.container`

## Description

`load exception.container`

This module provides classes to store exception contexts raised by the
[container](container) module.

## Packages

* [[Exception|Package Exception]]

## Classes

### Exception.InvalidKey

This class provides the context of an exception on access to an element with
an invalid key. It provides the container and the key used.

#### Inherits

* [Exception.Exception](exception.exception#ExceptionException)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [getContainer](#ExceptionInvalidKeygetContainer) | Returns the container that raised the error or `none` if not specified.  |
| `const`  | [getKey](#ExceptionInvalidKeygetKey) | Returns the key associated to the exception.  |
| `const`  | [new](#ExceptionInvalidKeynew) | Creates a new context. The `key` parameter is the key used when the exception w... |
| `const`  | [toString](#ExceptionInvalidKeytoString) | Returns the exception informations as a string.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [container](#ExceptionInvalidKeycontainer) | Internal container.  |
| `final`  | [key](#ExceptionInvalidKeykey) | Internal key.  |


### Exception.NoItem

This class provides the context of an exception on modification to an non
existing element. It provides the container used and the action performed.

#### Inherits

* [Exception.Exception](exception.exception#ExceptionException)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [getContainer](#ExceptionNoItemgetContainer) | Returns the container that raised the error.  |
| `const`  | [getMethod](#ExceptionNoItemgetMethod) | Returns the method associated to the exception.  |
| `const`  | [new](#ExceptionNoItemnew) | Creates a new context. The `method` parameter is the method used when the excep... |
| `const`  | [toString](#ExceptionNoItemtoString) | Returns the exception informations as a string.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [function](#ExceptionNoItemfunction) | Internal function infos.  |


### Exception.OutOfRange

This class provides the context of an exception on access to an element out
of range. It provides the container and the index used.

#### Inherits

* [Exception.Exception](exception.exception#ExceptionException)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [getContainer](#ExceptionOutOfRangegetContainer) | Returns the container that raised the error or `none` if not specified.  |
| `const`  | [getIndex](#ExceptionOutOfRangegetIndex) | Returns the index associated to the exception.  |
| `const`  | [new](#ExceptionOutOfRangenew) | Creates a new context. The `index` parameter is the index used when the excepti... |
| `const`  | [toString](#ExceptionOutOfRangetoString) | Returns the exception informations as a string.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [container](#ExceptionOutOfRangecontainer) | Internal container.  |
| `final`  | [index](#ExceptionOutOfRangeindex) | Internal index.  |



## Descriptions

### Exception.InvalidKey.container

`none`

Internal container.

### Exception.InvalidKey.getContainer

`def (const self)`

Returns the container that raised the error or `none` if not specified.

### Exception.InvalidKey.getKey

`def (const self)`

Returns the key associated to the exception.

### Exception.InvalidKey.key

`none`

Internal key.

### Exception.InvalidKey.new

`def (self, key, container = none)`

Creates a new context. The `key` parameter is the key used when the
exception was raised. The `container` parameter is the container that
raised the error.

### Exception.InvalidKey.toString

`def (const self)`

Returns the exception informations as a string.

### Exception.NoItem.function

`none`

Internal function infos.

### Exception.NoItem.getContainer

`def (const self)`

Returns the container that raised the error.

### Exception.NoItem.getMethod

`def (const self)`

Returns the method associated to the exception.

### Exception.NoItem.new

`def (self, container, % method)`

Creates a new context. The `method` parameter is the method used when the
exception was raised. The `container` parameter is the container that
raised the error.

### Exception.NoItem.toString

`def (const self)`

Returns the exception informations as a string.

### Exception.OutOfRange.container

`none`

Internal container.

### Exception.OutOfRange.getContainer

`def (const self)`

Returns the container that raised the error or `none` if not specified.

### Exception.OutOfRange.getIndex

`def (const self)`

Returns the index associated to the exception.

### Exception.OutOfRange.index

`0`

Internal index.

### Exception.OutOfRange.new

`def (self, index, container = none)`

Creates a new context. The `index` parameter is the index used when the
exception was raised. The `container` parameter is the container that
raised the error.

### Exception.OutOfRange.toString

`def (const self)`

Returns the exception informations as a string.

