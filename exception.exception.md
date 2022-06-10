# Module

`load exception.exception`


This module provides the [[Exception|exception.exception#Exception]] class which is a base class to create
exception contexts.


# Classes

## Exception


This class provides a base to create exception contexts. It provides an
helper method [[Exception.printError|exception.exception#ExceptionprintError]] wich print a formated error message
on the error output.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `#` `const`  | [printError](#ExceptionprintError) | Prints an `error` message on the error output. The generated message has a st... |
| `+` `const`  | [show](#Exceptionshow) | Prints the exception informations on the error output when the exception is n... |


# Descriptions

## Exception.printError

`def (self, error)`


Prints an `error` message on the error output. The generated message has
a standard error format.


## Exception.show

`def (self)`


Prints the exception informations on the error output when the exception
is not handled. This method can be overriden to print a custom message.


