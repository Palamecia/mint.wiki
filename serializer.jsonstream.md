# Module

`load serializer.jsonstream`



# Classes

## JsonStream



| Modifiers | Member |
|-----------|--------|
|  | [<<](#JsonStream.<<) |
|  | [InvalidDocument](#JsonStream.InvalidDocument) |
|  | [escapeString](#JsonStream.escapeString) |
|  | [isEmpty](#JsonStream.isEmpty) |
|  | [new](#JsonStream.new) |
|  | [parseNextElement](#JsonStream.parseNextElement) |
|  | [parseNextObject](#JsonStream.parseNextObject) |
|  | [read](#JsonStream.read) |
|  | [setIndented](#JsonStream.setIndented) |
|  | [valueToJson](#JsonStream.valueToJson) |
|  | [write](#JsonStream.write) |
|  | [writeJson](#JsonStream.writeJson) |

## JsonStream.InvalidDocument



| Modifiers | Member |
|-----------|--------|
| `-`  | [error](#JsonStream.InvalidDocument.error) |
|  | [getColumn](#JsonStream.InvalidDocument.getColumn) |
|  | [getError](#JsonStream.InvalidDocument.getError) |
|  | [getRow](#JsonStream.InvalidDocument.getRow) |
|  | [new](#JsonStream.InvalidDocument.new) |
| `-`  | [row](#JsonStream.InvalidDocument.row) |
|  | [show](#JsonStream.InvalidDocument.show) |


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



