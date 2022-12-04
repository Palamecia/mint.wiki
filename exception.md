# Module `exception`

## Description

This module provides classes to store the context of exceptions. Classes of this
module are meant to be used with the `raise` statement.

The core class of this module is [Exception.Exception](exception.exception#ExceptionException) which provides the base
implementation of exceptions.

This module also provides classes for common exceptions context.

## Packages

* [[Exception|Package Exception]]

## Enums

* [Exception.SystemError.Errno](exception.system#ExceptionSystemErrorErrno)

## Classes

* [Exception.Cause](exception.exception#ExceptionCause)
* [Exception.Exception](exception.exception#ExceptionException)
* [Exception.InvalidByteSequence](exception.codec#ExceptionInvalidByteSequence)
* [Exception.InvalidKey](exception.container#ExceptionInvalidKey)
* [Exception.InvalidOperation](exception.exception#ExceptionInvalidOperation)
* [Exception.NoItem](exception.container#ExceptionNoItem)
* [Exception.OutOfRange](exception.container#ExceptionOutOfRange)
* [Exception.RuntimeError](exception.exception#ExceptionRuntimeError)
* [Exception.SocketError](exception.network#ExceptionSocketError)
* [Exception.SystemError](exception.system#ExceptionSystemError)
* [Exception.TypeError](exception.exception#ExceptionTypeError)
* [Exception.ValueError](exception.exception#ExceptionValueError)

## Functions

* [Exception.cause](exception.exception#Exceptioncause)
* [Exception.causes](exception.exception#Exceptioncauses)
* [Exception.stacktrace](exception.exception#Exceptionstacktrace)

