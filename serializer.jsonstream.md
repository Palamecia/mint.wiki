# Module

`load serializer.jsonstream`


This module provides the [[DataStream|serializer.datastream#DataStream]] class which allow to read and write JSON
documents.


# Classes

## JsonStream


This class class provides a way to read and write JSON documents.


### Inherits

* [[DocumentStream|serializer.documentstream#DocumentStream]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [<<](#JsonStream-1) | Writes the content of `data` to the stream using the write function, then ret... |
| `+` `const`  | [>>](#JsonStream-2) | Reads an object from the stream and stores it in `data` , then returns a refe... |
| `-` `class` | [Parser](#JsonStreamParser) | This class provides a parser to convert a JSON stream to built-in types. The ... |
| `+` `@` `const`  | [escapeString](#JsonStreamescapeString) | Returns the content of `str` with special characters escaped to be inserted i... |
| `-`  | [indentationLevel](#JsonStreamindentationLevel) | Internal current indentation level. |
| `-`  | [indented](#JsonStreamindented) | Internal indentation format state. |
| `+` `const`  | [isIndented](#JsonStreamisIndented) | Returns `true` if the stream indent the JSON when writing; otherwise returns ... |
| `+` `const`  | [read](#JsonStreamread) | Reads the content of the stream and return it as an hash. If the content of t... |
| `+` `const`  | [setIndented](#JsonStreamsetIndented) | Enables the indentation of the JSON writed to the stream. If `indented` is ``... |
| `-` `const`  | [valueToJson](#JsonStreamvalueToJson) | Converts the `value` element to JSON as follow : * hashes are converted to JS... |
| `+` `const`  | [write](#JsonStreamwrite) | Writes the content of `data` to the stream. The indentation mode set by setIn... |
| `-` `const`  | [writeJson](#JsonStreamwriteJson) | Writes the element `value` to the stream with the current indentation. The el... |

## JsonStream.Parser


This class provides a parser to convert a JSON stream to built-in types.

The elements are converted as follow :
* JSON objects are converted to hashes
* JSON arrays are converted to arrays
* JSON boolean values are converted to booleans
* JSON numeric values are converted to numbers
* JSON string values are converted to strings
* JSON null value is converted to `null`


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [c](#JsonStreamParserc) | Internal last read character. |
| `-` `const`  | [discardToken](#JsonStreamParserdiscardToken) | Discards the last token that was read. The same token will then be returned b... |
| `-`  | [discarded](#JsonStreamParserdiscarded) | Internal discarded state. |
| `+` `const`  | [new](#JsonStreamParsernew) | Creates a new parser on the stream given by `stream` .  |
| `-` `const`  | [nextChar](#JsonStreamParsernextChar) | Returns the next character of the stream.  |
| `-` `const`  | [nextToken](#JsonStreamParsernextToken) | Returns the next token of the stream. A token is a character that does not ma... |
| `+` `const`  | [parse](#JsonStreamParserparse) | Returns an instance of hash or array corresponding to the next JSON element i... |
| `-` `const`  | [parseNextArray](#JsonStreamParserparseNextArray) | Returns the value converted from the next array of the stream. An instance of... |
| `-` `const`  | [parseNextElement](#JsonStreamParserparseNextElement) | Returns the value converted from the next element of the stream. An instance ... |
| `-` `const`  | [parseNextObject](#JsonStreamParserparseNextObject) | Returns the value converted from the next object of the stream. An instance o... |
| `-` `const`  | [parseNextString](#JsonStreamParserparseNextString) | Returns the value converted from the next string of the stream. An instance o... |
| `-` `const`  | [parseNextValue](#JsonStreamParserparseNextValue) | Returns the value converted from the next value of the stream. An instance of... |
| `-`  | [stream](#JsonStreamParserstream) | Internal stream object. |


# Descriptions

## JsonStream.<<

`def (self, data)`


Writes the content of `data` to the stream using the [write](#JsonStreamwrite)
function, then returns a reference to the stream.


## JsonStream.>>

`def (self, data)`


Reads an object from the stream and stores it in `data` , then returns a
reference to the stream.


## JsonStream.Parser.c

`none`

Internal last read character.

## JsonStream.Parser.discardToken

`def (self)`


Discards the last token that was read. The same token will then be
returned by the next call to [nextToken](#JsonStreamParsernextToken).


## JsonStream.Parser.discarded

`false`

Internal discarded state.

## JsonStream.Parser.new

`def (self, stream)`


Creates a new parser on the stream given by `stream` .


## JsonStream.Parser.nextChar

`def (self)`


Returns the next character of the stream.


## JsonStream.Parser.nextToken

`def (self)`


Returns the next token of the stream. A token is a character that does
not match the `/\s/` regex.


## JsonStream.Parser.parse

`def (self)`


Returns an instance of hash or array corresponding to the next JSON
element in the stream.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## JsonStream.Parser.parseNextArray

`def (self)`


Returns the value converted from the next array of the stream.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## JsonStream.Parser.parseNextElement

`def (self)`


Returns the value converted from the next element of the stream.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## JsonStream.Parser.parseNextObject

`def (self)`


Returns the value converted from the next object of the stream.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## JsonStream.Parser.parseNextString

`def (self)`


Returns the value converted from the next string of the stream.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## JsonStream.Parser.parseNextValue

`def (self, token)`


Returns the value converted from the next value of the stream.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## JsonStream.Parser.stream

`null`

Internal stream object.

## JsonStream.escapeString

`def (str)`


Returns the content of `str` with special characters escaped to be
inserted in a JSON document.


## JsonStream.indentationLevel

`0`

Internal current indentation level.

## JsonStream.indented

`true`

Internal indentation format state.

## JsonStream.isIndented

`def (const self)`


Returns `true` if the stream indent the JSON when writing; otherwise
returns `false` .


## JsonStream.read

`def (self)`


Reads the content of the stream and return it as an hash. If the content
of the stream is not a valid JSON, an instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]]
is raised.


## JsonStream.setIndented

`def (self, indented)`


Enables the indentation of the JSON writed to the stream. If `indented`
is `true` , the JSON will be indented; otherwise the JSON will be
compact.

Indented example:
```json
{
    "array": [
        {
            "object": {
                "str": "value",
                "int": 32,
                "bool": false,
                "null": null
            }
        }
    ]
}
```

Compact example:
```json
{"array": [{"object": {"str": "value","int": 32,"bool": false,"null": null}}]}
```

> By default, the data is indented.


## JsonStream.valueToJson

`def (self, value)`


Converts the `value` element to JSON as follow :
* hashes are converted to JSON objects.
* arrays are converted to JSON arrays.
* numbers are converted to JSON numeric values.
* strings are converted to JSON string values using [escapeString](#JsonStreamescapeString).
* booleans are converted to JSON boolean values.
* `null` is converted to JSON null value.
* for other types, the conversion methods are tested in the following
order : `toBoolean` , `toNumber` , `	toString` . If no conversion method
is found, the data is cast to string.


## JsonStream.write

`def (self, data)`


Writes the content of `data` to the stream. The indentation mode set by
[setIndented](#JsonStreamsetIndented) is used to adapt the format. The content is converted
to JSON using the [valueToJson](#JsonStreamvalueToJson) function.


## JsonStream.writeJson

`def (self, value)`


Writes the element `value` to the stream with the current indentation.
The element is converted to JSON using [valueToJson](#JsonStreamvalueToJson).


