# Module

`load exception.container`


This module provides classes to store exception contexts raised by the
[container](container) module.


# Classes

## InvalidKey


This class provides the context of an exception on access to an element with
an invalid key. It provides the container and the key used.


### Inherits

* [Exception](exception.exception#Exception)

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [container](#InvalidKeycontainer) | Internal container. |
| `+` `const`  | [getContainer](#InvalidKeygetContainer) | Returns the container that raised the error or `none` if not specified.  |
| `+` `const`  | [getKey](#InvalidKeygetKey) | Returns the key associated to the exception.  |
| `-`  | [key](#InvalidKeykey) | Internal key. |
| `+` `const`  | [new](#InvalidKeynew) | Creates a new context. The `key` parameter is the key used when the exception... |
| `+` `const`  | [show](#InvalidKeyshow) | Prints the exception informations on the error output.  |

## NoItem


This class provides the context of an exception on modification to an non
existing element. It provides the container used and the action performed.


### Inherits

* [Exception](exception.exception#Exception)

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [function](#NoItemfunction) | Internal function infos. |
| `+` `const`  | [getContainer](#NoItemgetContainer) | Returns the container that raised the error.  |
| `+` `const`  | [getMethod](#NoItemgetMethod) | Returns the method associated to the exception.  |
| `+` `const`  | [new](#NoItemnew) | Creates a new context. The `method` parameter is the method used when the exc... |
| `+` `const`  | [show](#NoItemshow) | Prints the exception informations on the error output.  |

## OutOfRange


This class provides the context of an exception on access to an element out
of range. It provides the container and the index used.


### Inherits

* [Exception](exception.exception#Exception)

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [container](#OutOfRangecontainer) | Internal container. |
| `+` `const`  | [getContainer](#OutOfRangegetContainer) | Returns the container that raised the error or `none` if not specified.  |
| `+` `const`  | [getIndex](#OutOfRangegetIndex) | Returns the index associated to the exception.  |
| `-`  | [index](#OutOfRangeindex) | Internal index. |
| `+` `const`  | [new](#OutOfRangenew) | Creates a new context. The `index` parameter is the index used when the excep... |
| `+` `const`  | [show](#OutOfRangeshow) | Prints the exception informations on the error output.  |


# Descriptions

## InvalidKey.container

`none`

Internal container.

## InvalidKey.getContainer

`def (const self)`


Returns the container that raised the error or `none` if not specified.


## InvalidKey.getKey

`def (const self)`


Returns the key associated to the exception.


## InvalidKey.key

`none`

Internal key.

## InvalidKey.new

`def (self, key, container = none)`


Creates a new context. The `key` parameter is the key used when the
exception was raised. The `container` parameter is the container that
raised the error.


## InvalidKey.show

`def (self)`


Prints the exception informations on the error output.


## NoItem.function

`none`

Internal function infos.

## NoItem.getContainer

`def (const self)`


Returns the container that raised the error.


## NoItem.getMethod

`def (const self)`


Returns the method associated to the exception.


## NoItem.new

`def (self, container, % method)`


Creates a new context. The `method` parameter is the method used when the
exception was raised. The `container` parameter is the container that
raised the error.


## NoItem.show

`def (self)`


Prints the exception informations on the error output.


## OutOfRange.container

`none`

Internal container.

## OutOfRange.getContainer

`def (const self)`


Returns the container that raised the error or `none` if not specified.


## OutOfRange.getIndex

`def (const self)`


Returns the index associated to the exception.


## OutOfRange.index

`0`

Internal index.

## OutOfRange.new

`def (self, index, container = none)`


Creates a new context. The `index` parameter is the index used when the
exception was raised. The `container` parameter is the container that
raised the error.


## OutOfRange.show

`def (self)`


Prints the exception informations on the error output.


