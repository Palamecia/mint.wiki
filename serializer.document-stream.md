# Module `serializer.document-stream`

## Description

`load serializer.document-stream`

This module provides the [Serializer.DocumentStream](serializer.document-stream#SerializerDocumentStream) class which add location
informations to read data from a text document.

## Packages

* [[Serializer|Package Serializer]]

## Classes

### Serializer.DocumentStream

This class creates a convenient interface for reading and writing data on a
text document. It provides informations such as current line and column
number.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [<<](#SerializerDocumentStream-1) | Writes the string `data` to the stream, and returns a reference to the stream. ... |
| `const`  | [>>](#SerializerDocumentStream-2) | Reads a word from the stream and stores it in `data`, then returns a reference ... |
| `class` | [InvalidDocument](#SerializerDocumentStreamInvalidDocument) | This class provides the context of an invalid content exception.  |
| `const`  | [getCodec](#SerializerDocumentStreamgetCodec) | Returns the codec that is current assigned to the stream. It correspond to th... |
| `const`  | [getColumnNumber](#SerializerDocumentStreamgetColumnNumber) | Returns the column number of the read cursor position.  |
| `const`  | [getLineNumber](#SerializerDocumentStreamgetLineNumber) | Returns the line number of the read cursor position.  |
| `const`  | [isEmpty](#SerializerDocumentStreamisEmpty) | Returns `true` if the stream has no more data to read; otherwise returns `false`.  |
| `const`  | [new](#SerializerDocumentStreamnew) | Creates a new stream for reading and writing data using `stream`.  |
| `const`  | [read](#SerializerDocumentStreamread) | Reads all remaining data from the stream, and returns it as a string.  |
| `const`  | [readChar](#SerializerDocumentStreamreadChar) | Reads the next character from the stream, and returns it as a string. Data is... |
| `const`  | [readLine](#SerializerDocumentStreamreadLine) | Reads the next line from the stream, and returns it as a string. Data is read... |
| `const`  | [readLines](#SerializerDocumentStreamreadLines) | Returns an iterator on each remaining lines of the stream.  |
| `const`  | [readWord](#SerializerDocumentStreamreadWord) | Reads a word from the stream, and returns it as a string. Words are separated... |
| `const`  | [setCodec](#SerializerDocumentStreamsetCodec) | Forwards the `codec` to the underlying object.  |
| `const`  | [toTextStream](#SerializerDocumentStreamtoTextStream) | Returns the internal instance of `Serializer.DocumentStream.Serializer.TextStream`... |
| `const`  | [write](#SerializerDocumentStreamwrite) | Writes the content of `data` to the stream. The `write` method of the underlying ... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [column](#SerializerDocumentStreamcolumn) | Internal column number.  |
| `final`  | [line](#SerializerDocumentStreamline) | Internal line number.  |
| `final`  | [stream](#SerializerDocumentStreamstream) | Internal underlying stream.  |


### Serializer.DocumentStream.InvalidDocument

This class provides the context of an invalid content exception.

#### Inherits

* [Exception.Exception](exception.exception#ExceptionException)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [getColumnNumber](#SerializerDocumentStreamInvalidDocumentgetColumnNumber) | Returns the error column number.  |
| `const`  | [getDocument](#SerializerDocumentStreamInvalidDocumentgetDocument) | Returns the document that raised the error.  |
| `const`  | [getError](#SerializerDocumentStreamInvalidDocumentgetError) | Returns the error message.  |
| `const`  | [getLineNumber](#SerializerDocumentStreamInvalidDocumentgetLineNumber) | Returns the error line number.  |
| `const`  | [new](#SerializerDocumentStreamInvalidDocumentnew) | Create a new instance of the exception for the given `document` at the current ... |
| `const`  | [toString](#SerializerDocumentStreamInvalidDocumenttoString) | Returns the exception informations as a string.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [column](#SerializerDocumentStreamInvalidDocumentcolumn) | Internal column number.  |
| `final`  | [document](#SerializerDocumentStreamInvalidDocumentdocument) | Internal document.  |
| `final`  | [error](#SerializerDocumentStreamInvalidDocumenterror) | Internal error message.  |
| `final`  | [line](#SerializerDocumentStreamInvalidDocumentline) | Internal line number.  |



## Descriptions

### Serializer.DocumentStream.<<

`def (self, data)`

Writes the string `data` to the stream, and returns a reference to the
stream. The string is first encoded using the assigned codec (the default
is UTF-8) before it is written to the stream.

### Serializer.DocumentStream.>>

`def (self, data)`

Reads a word from the stream and stores it in `data`, then returns a
reference to the stream. Words are separated by whitespace (i.e., all
characters for which [isSpace](mint.string#isSpace) returns `true`).

Leading whitespace are skipped.

### Serializer.DocumentStream.InvalidDocument.column

`0`

Internal column number.

### Serializer.DocumentStream.InvalidDocument.document

`null`

Internal document.

### Serializer.DocumentStream.InvalidDocument.error

`''`

Internal error message.

### Serializer.DocumentStream.InvalidDocument.getColumnNumber

`def (const self)`

Returns the error column number.

### Serializer.DocumentStream.InvalidDocument.getDocument

`def (const self)`

Returns the document that raised the error.

### Serializer.DocumentStream.InvalidDocument.getError

`def (const self)`

Returns the error message.

### Serializer.DocumentStream.InvalidDocument.getLineNumber

`def (const self)`

Returns the error line number.

### Serializer.DocumentStream.InvalidDocument.line

`1`

Internal line number.

### Serializer.DocumentStream.InvalidDocument.new

`def (self, document, error)`

Create a new instance of the exception for the given `document` at
the current position with an `error` message.

### Serializer.DocumentStream.InvalidDocument.toString

`def (const self)`

Returns the exception informations as a string.

### Serializer.DocumentStream.column

`0`

Internal column number.

### Serializer.DocumentStream.getCodec

`def (const self)`

Returns the codec that is current assigned to the stream. It correspond
to the codec of the underlying stream.

### Serializer.DocumentStream.getColumnNumber

`def (const self)`

Returns the column number of the read cursor position.

### Serializer.DocumentStream.getLineNumber

`def (const self)`

Returns the line number of the read cursor position.

### Serializer.DocumentStream.isEmpty

`def (const self)`

Returns `true` if the stream has no more data to read; otherwise returns
`false`.

### Serializer.DocumentStream.line

`1`

Internal line number.

### Serializer.DocumentStream.new

`def (self, stream)`

Creates a new stream for reading and writing data using `stream`.

### Serializer.DocumentStream.read

`def (self)`

Reads all remaining data from the stream, and returns it as a string.

### Serializer.DocumentStream.readChar

`def (self)`

Reads the next character from the stream, and returns it as a string.
Data is read until a valid character is read or if the end of stream
is detected.

### Serializer.DocumentStream.readLine

`def (self)`

Reads the next line from the stream, and returns it as a string.
Data is read until a `'\n'` character is read or if the end of
stream is detected.

### Serializer.DocumentStream.readLines

`def (self)`

Returns an iterator on each remaining lines of the stream.

### Serializer.DocumentStream.readWord

`def (self)`

Reads a word from the stream, and returns it as a string. Words are
separated by whitespace (i.e., all characters for which [isSpace](mint.string#isSpace)
returns `true`).

Leading whitespace are skipped.

### Serializer.DocumentStream.setCodec

`def (self, codec)`

Forwards the `codec` to the underlying object.

### Serializer.DocumentStream.stream

`null`

Internal underlying stream.

### Serializer.DocumentStream.toTextStream

`def (self)`

Returns the internal instance of [Serializer.TextStream](serializer.text-stream#SerializerTextStream) used for read and write
operations on the document.

### Serializer.DocumentStream.write

`def (self, data)`

Writes the content of `data` to the stream.

The `write` method of the underlying object is used to write the data.

