# Module

`load serializer.jsonstream`



# Classes

## JsonStream



### Inherits

* [[DocumentStream|serializer.documentstream#DocumentStream]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [<<](#JsonStream-1) |  |
| `+` `class` | [InvalidDocument](#JsonStreamInvalidDocument) |  |
| `-` `class` | [Parser](#JsonStreamParser) |  |
| `+` `@`  | [escapeString](#JsonStreamescapeString) |  |
| `-`  | [indentationLevel](#JsonStreamindentationLevel) |  |
| `-`  | [indented](#JsonStreamindented) |  |
| `+`  | [isIndented](#JsonStreamisIndented) |  |
| `+`  | [read](#JsonStreamread) |  |
| `+`  | [setIndented](#JsonStreamsetIndented) |  |
| `-`  | [valueToJson](#JsonStreamvalueToJson) |  |
| `+`  | [write](#JsonStreamwrite) |  |
| `-`  | [writeJson](#JsonStreamwriteJson) |  |

## JsonStream.InvalidDocument



### Inherits

* [[Exception|exception.exception#Exception]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [column](#JsonStreamInvalidDocumentcolumn) |  |
| `-`  | [error](#JsonStreamInvalidDocumenterror) |  |
| `+`  | [getColumnNumber](#JsonStreamInvalidDocumentgetColumnNumber) |  |
| `+`  | [getError](#JsonStreamInvalidDocumentgetError) |  |
| `+`  | [getLineNumber](#JsonStreamInvalidDocumentgetLineNumber) |  |
| `-`  | [line](#JsonStreamInvalidDocumentline) |  |
| `+`  | [new](#JsonStreamInvalidDocumentnew) |  |
| `+`  | [show](#JsonStreamInvalidDocumentshow) |  |

## JsonStream.Parser



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [c](#JsonStreamParserc) |  |
| `-`  | [discardToken](#JsonStreamParserdiscardToken) |  |
| `-`  | [discarded](#JsonStreamParserdiscarded) |  |
| `+`  | [new](#JsonStreamParsernew) |  |
| `-`  | [nextChar](#JsonStreamParsernextChar) |  |
| `-`  | [nextToken](#JsonStreamParsernextToken) |  |
| `+`  | [parse](#JsonStreamParserparse) |  |
| `-`  | [parseNextArray](#JsonStreamParserparseNextArray) |  |
| `-`  | [parseNextElement](#JsonStreamParserparseNextElement) |  |
| `-`  | [parseNextObject](#JsonStreamParserparseNextObject) |  |
| `-`  | [parseNextString](#JsonStreamParserparseNextString) |  |
| `-`  | [parseNextValue](#JsonStreamParserparseNextValue) |  |
| `-`  | [stream](#JsonStreamParserstream) |  |


# Descriptions

## JsonStream.<<

`def (self, data)`



## JsonStream.InvalidDocument.column

`0`



## JsonStream.InvalidDocument.error

`''`



## JsonStream.InvalidDocument.getColumnNumber

`def (self)`



## JsonStream.InvalidDocument.getError

`def (self)`



## JsonStream.InvalidDocument.getLineNumber

`def (self)`



## JsonStream.InvalidDocument.line

`1`



## JsonStream.InvalidDocument.new

`def (self, line, column, error)`



## JsonStream.InvalidDocument.show

`def (self)`



## JsonStream.Parser.c

`none`



## JsonStream.Parser.discardToken

`def (self)`



## JsonStream.Parser.discarded

`false`



## JsonStream.Parser.new

`def (self, stream)`



## JsonStream.Parser.nextChar

`def (self)`



## JsonStream.Parser.nextToken

`def (self)`



## JsonStream.Parser.parse

`def (self)`



## JsonStream.Parser.parseNextArray

`def (self)`



## JsonStream.Parser.parseNextElement

`def (self)`



## JsonStream.Parser.parseNextObject

`def (self)`



## JsonStream.Parser.parseNextString

`def (self)`



## JsonStream.Parser.parseNextValue

`def (self, token)`



## JsonStream.Parser.stream

`null`



## JsonStream.escapeString

`def (str)`



## JsonStream.indentationLevel

`0`



## JsonStream.indented

`true`



## JsonStream.isIndented

`def (self)`



## JsonStream.read

`def (self)`



## JsonStream.setIndented

`def (self, indented)`



## JsonStream.valueToJson

`def (self, value)`



## JsonStream.write

`def (self, data)`



## JsonStream.writeJson

`def (self, value)`



