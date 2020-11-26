# Module

`load serializer.jsonstream`



# Classes

## JsonStream



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [<<](#JsonStream-1) |  |
| `+`  | [InvalidDocument](#JsonStreamInvalidDocument) |  |
| `+` `@`  | [escapeString](#JsonStreamescapeString) |  |
| `+`  | [isEmpty](#JsonStreamisEmpty) |  |
| `+`  | [new](#JsonStreamnew) |  |
| `-`  | [parseNextElement](#JsonStreamparseNextElement) |  |
| `-`  | [parseNextObject](#JsonStreamparseNextObject) |  |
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
| `-`  | [error](#JsonStreamInvalidDocumenterror) |  |
| `+`  | [getColumn](#JsonStreamInvalidDocumentgetColumn) |  |
| `+`  | [getError](#JsonStreamInvalidDocumentgetError) |  |
| `+`  | [getRow](#JsonStreamInvalidDocumentgetRow) |  |
| `+`  | [new](#JsonStreamInvalidDocumentnew) |  |
| `-`  | [row](#JsonStreamInvalidDocumentrow) |  |
| `+`  | [show](#JsonStreamInvalidDocumentshow) |  |


# Descriptions

## JsonStream.<<

`def (self, data)`



## JsonStream.InvalidDocument.error

`''`



## JsonStream.InvalidDocument.getColumn

`def (self)`



## JsonStream.InvalidDocument.getError

`def (self)`



## JsonStream.InvalidDocument.getRow

`def (self)`



## JsonStream.InvalidDocument.new

`def (self, row, column, error)`



## JsonStream.InvalidDocument.row

`1`



## JsonStream.InvalidDocument.show

`def (self)`



## JsonStream.escapeString

`def (str)`



## JsonStream.isEmpty

`def (self)`



## JsonStream.new

`def (self, stream)`



## JsonStream.parseNextElement

`def (self)`



## JsonStream.parseNextObject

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



