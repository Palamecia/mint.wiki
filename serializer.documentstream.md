# Module

`load serializer.documentstream`


This module provides the [[DocumentStream|serializer.documentstream#DocumentStream]] class which add location informations
to read data from a text document.


# Classes

## DocumentStream


This class creates a conveniant interface for reading and writing data on a
text document. It provides informations such as current line and column
number.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [<<](#DocumentStream-1) | Writes the string `data` to the stream, and returns a reference to the stream... |
| `+` `const`  | [>>](#DocumentStream-2) | Reads a word from the stream and stores it in `data` , then returns a referen... |
| `+` `class` | [InvalidDocument](#DocumentStreamInvalidDocument) | This class provides the context of an invalid content exception.  |
| `-`  | [column](#DocumentStreamcolumn) | Internal column number. |
| `+` `const`  | [getCodec](#DocumentStreamgetCodec) | Returns the codec that is current assigned to the stream. It correspond to th... |
| `+` `const`  | [getColumnNumber](#DocumentStreamgetColumnNumber) | Returns the column number of the read cursor position.  |
| `+` `const`  | [getLineNumber](#DocumentStreamgetLineNumber) | Returns the line number of the read cursor position.  |
| `+` `const`  | [isEmpty](#DocumentStreamisEmpty) | Returns `true` if the stream has no more data to read; otherwise returns `fa`... |
| `-`  | [line](#DocumentStreamline) | Internal line number. |
| `+` `const`  | [new](#DocumentStreamnew) | Creates a new stream for reading and writing data using `stream` .  |
| `+` `const`  | [read](#DocumentStreamread) | Reads all remaining data from the stream, and returns it as a string.  |
| `+` `const`  | [readChar](#DocumentStreamreadChar) | Reads the next character from the stream, and returns it as a string. Data is... |
| `+` `const`  | [readLine](#DocumentStreamreadLine) | Reads the next line from the stream, and returns it as a string. Data is read... |
| `+` `const`  | [readLines](#DocumentStreamreadLines) | Returns an iterator on each remaining lines of the stream.  |
| `+` `const`  | [readWord](#DocumentStreamreadWord) | Reads a word from the stream, and returns it as a string. Words are separated... |
| `+` `const`  | [setCodec](#DocumentStreamsetCodec) | Forwards the `codec` to the underling object.  |
| `-`  | [stream](#DocumentStreamstream) | Internal underling stream. |
| `+` `const`  | [write](#DocumentStreamwrite) | Writes the content of `data` to the stream. The `write` method of the underli... |

## DocumentStream.InvalidDocument


This class provides the context of an invalid content exception.


### Inherits

* [[Exception|exception.exception#Exception]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [column](#DocumentStreamInvalidDocumentcolumn) | Internal column number. |
| `-`  | [document](#DocumentStreamInvalidDocumentdocument) | Internal document. |
| `-`  | [error](#DocumentStreamInvalidDocumenterror) | Internal error message. |
| `+` `const`  | [getColumnNumber](#DocumentStreamInvalidDocumentgetColumnNumber) | Returns the error column number.  |
| `+` `const`  | [getDocument](#DocumentStreamInvalidDocumentgetDocument) | Returns the document that raised the error.  |
| `+` `const`  | [getError](#DocumentStreamInvalidDocumentgetError) | Returns the error message.  |
| `+` `const`  | [getLineNumber](#DocumentStreamInvalidDocumentgetLineNumber) | Returns the error line number.  |
| `-`  | [line](#DocumentStreamInvalidDocumentline) | Internal line number. |
| `+` `const`  | [new](#DocumentStreamInvalidDocumentnew) | Create a new instance of the exception for the given `document` at the curren... |
| `+` `const`  | [show](#DocumentStreamInvalidDocumentshow) | Show the exception context.  |


# Descriptions

## DocumentStream.<<

`def (self, data)`


Writes the string `data` to the stream, and returns a reference to the
stream. The string is first encoded using the assigned codec (the default
is UTF-8) before it is written to the stream.


## DocumentStream.>>

`def (self, data)`


Reads a word from the stream and stores it in `data` , then returns a
reference to the stream. Words are separated by whitespace (i.e., all
characters for which [[isSpace|mint.string#isSpace]] returns `true` ).

Leading whitespace are skipped.


## DocumentStream.InvalidDocument.column

`0`

Internal column number.

## DocumentStream.InvalidDocument.document

`null`

Internal document.

## DocumentStream.InvalidDocument.error

`''`

Internal error message.

## DocumentStream.InvalidDocument.getColumnNumber

`def (const self)`


Returns the error column number.


## DocumentStream.InvalidDocument.getDocument

`def (const self)`


Returns the document that raised the error.


## DocumentStream.InvalidDocument.getError

`def (const self)`


Returns the error message.


## DocumentStream.InvalidDocument.getLineNumber

`def (const self)`


Returns the error line number.


## DocumentStream.InvalidDocument.line

`1`

Internal line number.

## DocumentStream.InvalidDocument.new

`def (self, document, error)`


Create a new instance of the exception for the given `document` at
the current position with an `error` message.


## DocumentStream.InvalidDocument.show

`def (self)`


Show the exception context.


## DocumentStream.column

`0`

Internal column number.

## DocumentStream.getCodec

`def (const self)`


Returns the codec that is current assigned to the stream. It correspond
to the codec of the underling stream.


## DocumentStream.getColumnNumber

`def (const self)`


Returns the column number of the read cursor position.


## DocumentStream.getLineNumber

`def (const self)`


Returns the line number of the read cursor position.


## DocumentStream.isEmpty

`def (const self)`


Returns `true` if the stream has no more data to read; otherwise returns
`false` .


## DocumentStream.line

`1`

Internal line number.

## DocumentStream.new

`def (self, stream)`


Creates a new stream for reading and writing data using `stream` .


## DocumentStream.read

`def (self)`


Reads all remaining data from the stream, and returns it as a string.


## DocumentStream.readChar

`def (self)`


Reads the next character from the stream, and returns it as a string.
Data is read until a valid character is read or if the end of stream
is detected.


## DocumentStream.readLine

`def (self)`


Reads the next line from the stream, and returns it as a string.
Data is read until a `'\n'` character is read or if the end of
stream is detected.


## DocumentStream.readLines

`def (self)`


Returns an iterator on each remaining lines of the stream.


## DocumentStream.readWord

`def (self)`


Reads a word from the stream, and returns it as a string. Words are
separated by whitespace (i.e., all characters for which [[isSpace|mint.string#isSpace]]
returns `true` ).

Leading whitespace are skipped.


## DocumentStream.setCodec

`def (self, codec)`


Forwards the `codec` to the underling object.


## DocumentStream.stream

`null`

Internal underling stream.

## DocumentStream.write

`def (self, data)`


Writes the content of `data` to the stream.

The `write` method of the underling object is used to write the data.


