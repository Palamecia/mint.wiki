# Module

`load exception.container`


This module provides classes to store exception contexts raised by the
[[container]] module.


# Classes

## InvalidKey


This class provides the context of an exception on access to an element with
an invalid key. It provides the container and the key used.


### Inherits

* [[Exception|exception.exception#Exception]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [container](#InvalidKeycontainer) |  |
| `+`  | [getContainer](#InvalidKeygetContainer) | Returns the container associated to the exception.  |
| `+`  | [getKey](#InvalidKeygetKey) | Returns the key associated to the exception.  |
| `-`  | [key](#InvalidKeykey) |  |
| `+`  | [new](#InvalidKeynew) | Creates a new context. The `container` parameter must be the container used w... |
| `+`  | [show](#InvalidKeyshow) | Prints the exception informations on the error output.  |

## NoItem


This class provides the context of an exception on modification to an non
existing element. It provides the container used and the action performed.


### Inherits

* [[Exception|exception.exception#Exception]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [action](#NoItemaction) |  |
| `-`  | [container](#NoItemcontainer) |  |
| `+`  | [getAction](#NoItemgetAction) | Returns the action associated to the exception.  |
| `+`  | [getContainer](#NoItemgetContainer) | Returns the container associated to the exception.  |
| `+`  | [new](#NoItemnew) | Creates a new context. The `container` parameter must be the container used w... |
| `+`  | [show](#NoItemshow) | Prints the exception informations on the error output.  |

## OutOfRange


This class provides the context of an exception on access to an element out
of range. It provides the container and the index used.


### Inherits

* [[Exception|exception.exception#Exception]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [container](#OutOfRangecontainer) |  |
| `+`  | [getContainer](#OutOfRangegetContainer) | Returns the container associated to the exception.  |
| `+`  | [getIndex](#OutOfRangegetIndex) | Returns the index associated to the exception.  |
| `-`  | [index](#OutOfRangeindex) |  |
| `+`  | [new](#OutOfRangenew) | Creates a new context. The `container` parameter must be the container used w... |
| `+`  | [show](#OutOfRangeshow) | Prints the exception informations on the error output.  |


# Descriptions

## InvalidKey.container

`null`



## InvalidKey.getContainer

`def (self)`


Returns the container associated to the exception.


## InvalidKey.getKey

`def (self)`


Returns the key associated to the exception.


## InvalidKey.key

`none`



## InvalidKey.new

`def (self, container, key)`


Creates a new context. The `container` parameter must be the container
used when the exception was raised and `key` the used key.


## InvalidKey.show

`def (self)`


Prints the exception informations on the error output.


## NoItem.action

`''`



## NoItem.container

`null`



## NoItem.getAction

`def (self)`


Returns the action associated to the exception.


## NoItem.getContainer

`def (self)`


Returns the container associated to the exception.


## NoItem.new

`def (self, container, action)`


Creates a new context. The `container` parameter must be the container
used when the exception was raised and `action` the performed action.


## NoItem.show

`def (self)`


Prints the exception informations on the error output.


## OutOfRange.container

`null`



## OutOfRange.getContainer

`def (self)`


Returns the container associated to the exception.


## OutOfRange.getIndex

`def (self)`


Returns the index associated to the exception.


## OutOfRange.index

`0`



## OutOfRange.new

`def (self, container, index)`


Creates a new context. The `container` parameter must be the container
used when the exception was raised and `index` the used index.


## OutOfRange.show

`def (self)`


Prints the exception informations on the error output.


