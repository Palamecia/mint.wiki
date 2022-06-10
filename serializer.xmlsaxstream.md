# Module

`load serializer.xmlsaxstream`


This module provides the [[XmlSaxStream|serializer.xmlsaxstream#XmlSaxStream]] class which allow to read and write XML
documents with a SAX algorithm.


# Enums

## XmlSaxStream.Parser.State


This enum describe the current state of the parser. The values of
this enum will be used to check how to handle the next character.


| Constant | Value | Description |
|----------|-------|-------------|
| [ReadAttributeName](#XmlSaxStreamParserStateReadAttributeName) | `15` | Reading a tag attribute name (`<... ...` ) |
| [ReadAttributeValue](#XmlSaxStreamParserStateReadAttributeValue) | `16` | Reading a tag attribute value (`<... ...="..."` ) |
| [ReadCDataOpen](#XmlSaxStreamParserStateReadCDataOpen) | `4` | Reading a CDATA open token (`<![CDATA[` ) |
| [ReadCDataValue](#XmlSaxStreamParserStateReadCDataValue) | `5` | Reading the content of a CDATA (`<![CDATA[...]]>` ) |
| [ReadCharacters](#XmlSaxStreamParserStateReadCharacters) | `3` | Reading character inside a markup (`<tag>...</tag>` ) |
| [ReadComment](#XmlSaxStreamParserStateReadComment) | `2` | Reading a comment (`<!-- ... -->` ) |
| [ReadDtdOpen](#XmlSaxStreamParserStateReadDtdOpen) | `6` | Reading a DTD open token (`<!DOCTYPE` ) |
| [ReadDtdValue](#XmlSaxStreamParserStateReadDtdValue) | `7` | Reading the content of a DTD (`<!DOCTYPE ... [ ... ]>` ) |
| [ReadNext](#XmlSaxStreamParserStateReadNext) | `0` | Waiting for a new element |
| [ReadOpen](#XmlSaxStreamParserStateReadOpen) | `1` | Reading an opening token (`<` ) |
| [ReadProcessingInstructionAttributeName](#XmlSaxStreamParserStateReadProcessingInstructionAttributeName) | `10` | Reading a processing instruction attribute name (`<?... ...` ) |
| [ReadProcessingInstructionAttributeValue](#XmlSaxStreamParserStateReadProcessingInstructionAttributeValue) | `11` | Reading a processing instruction attribute value (`<?... ...="..."` ) |
| [ReadProcessingInstructionTagEnd](#XmlSaxStreamParserStateReadProcessingInstructionTagEnd) | `8` | Reading a processing instruction close token (`?>` ) |
| [ReadProcessingInstructionTagName](#XmlSaxStreamParserStateReadProcessingInstructionTagName) | `9` | Reading a processing instruction tag name (`<?...` ) |
| [ReadTagEnd](#XmlSaxStreamParserStateReadTagEnd) | `12` | Reading a tag close token (`</...>` ) |
| [ReadTagEndEmpty](#XmlSaxStreamParserStateReadTagEndEmpty) | `13` | Reading an empty tag close token (`<.../>` ) |
| [ReadTagName](#XmlSaxStreamParserStateReadTagName) | `14` | Reading a tag name (`<...` ) |


# Classes

## XmlSaxHandle


This class provides an interface to handle [[XmlSaxStream|serializer.xmlsaxstream#XmlSaxStream]] events.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [onCData](#XmlSaxHandleonCData) | The reader calls this function when it has parsed a chunk of character data i... |
| `+`  | [onCharacters](#XmlSaxHandleonCharacters) | The reader calls this function when it has parsed a chunk of normal character... |
| `+`  | [onComment](#XmlSaxHandleonComment) | The reader calls this function when it has parsed a comment. The comment cont... |
| `+`  | [onDtd](#XmlSaxHandleonDtd) | The reader calls this function when it has parsed a chunk of character data i... |
| `+`  | [onEndDocument](#XmlSaxHandleonEndDocument) | The reader calls this function after it has finished parsing. It is called ju... |
| `+`  | [onEndElement](#XmlSaxHandleonEndElement) | The reader calls this function when it has parsed an end element tag with the... |
| `+`  | [onProcessingInstruction](#XmlSaxHandleonProcessingInstruction) | The reader calls this function when it has parsed a processing instruction. T... |
| `+`  | [onStartDocument](#XmlSaxHandleonStartDocument) | The reader calls this function when it starts parsing the document. The reade... |
| `+`  | [onStartElement](#XmlSaxHandleonStartElement) | The reader calls this function when it has parsed a start element tag. The ta... |

## XmlSaxStream


This class class provides a way to read and write XML documents using a SAX
algorithm.


### Inherits

* [[DocumentStream|serializer.documentstream#DocumentStream]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [<<](#XmlSaxStream-1) | Writes the content of `data` to the stream using the write function, then ret... |
| `-` `class` | [Parser](#XmlSaxStreamParser) | This class provides a parser to convert an XML stream to events sent to an in... |
| `-` `class` | [Writer](#XmlSaxStreamWriter) | This class provides a writer to convert events to formated XML into a stream.  |
| `+` `@` `const`  | [escapeString](#XmlSaxStreamescapeString) | Returns the content of `str` with special characters escaped to be inserted i... |
| `+` `const`  | [getHandle](#XmlSaxStreamgetHandle) | Returns the handle used to handle XML content.  |
| `-`  | [handle](#XmlSaxStreamhandle) | Internal read handle. |
| `+` `const`  | [isAutoClosing](#XmlSaxStreamisAutoClosing) | Returns `true` if the stream automaticaly close the markups when writing; oth... |
| `+` `const`  | [isIndented](#XmlSaxStreamisIndented) | Returns `true` if the stream indent the XML when writing; otherwise returns ... |
| `+` `const`  | [new](#XmlSaxStreamnew) | Creates a new stream for reading and writing data using `stream` .  |
| `+` `const`  | [read](#XmlSaxStreamread) | Reads the content of the stream. Returns `true` if all encountred events have... |
| `+` `const`  | [setAutoClosing](#XmlSaxStreamsetAutoClosing) | Enables the automatic closing of the markups writed to the stream. If `enabl`... |
| `+` `const`  | [setHandle](#XmlSaxStreamsetHandle) | Sets the handle used to handle XML content.  |
| `+` `const`  | [setIndented](#XmlSaxStreamsetIndented) | Enables the indentation of the XML writed to the stream. If `indented` is `t`... |
| `+` `const`  | [write](#XmlSaxStreamwrite) | Writes the XML described by `data` to the stream. The XML will be adapted to ... |
| `-`  | [writer](#XmlSaxStreamwriter) | Internal write handle. |

## XmlSaxStream.Parser


This class provides a parser to convert an XML stream to events sent to
an instance of [[XmlSaxHandle|serializer.xmlsaxstream#XmlSaxHandle]].


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `enum` | [State](#XmlSaxStreamParserState) | This enum describe the current state of the parser. The values of this enum w... |
| `-` `const`  | [eatWhiteSpace](#XmlSaxStreamParsereatWhiteSpace) | Returns the next non white space character.  |
| `-`  | [handle](#XmlSaxStreamParserhandle) | Internal handle object. |
| `+` `const`  | [new](#XmlSaxStreamParsernew) | Creates a new parser on the stream given by `stream` . The object given by ``... |
| `+` `const`  | [parse](#XmlSaxStreamParserparse) | Reads the XML document and parses it. Returns `true` if the parsing is comple... |
| `-` `const`  | [parseAttrValue](#XmlSaxStreamParserparseAttrValue) | Returns the content of the next attribute value of the stream. An instance of... |
| `-` `const`  | [parseEscapeSequence](#XmlSaxStreamParserparseEscapeSequence) | Returns the value corresponding to the next escape sequence of the stream. An... |
| `-`  | [stream](#XmlSaxStreamParserstream) | Internal stream object. |

## XmlSaxStream.Writer


This class provides a writer to convert events to formated XML into a
stream.


### Inherits

* [[XmlSaxHandle|serializer.xmlsaxstream#XmlSaxHandle]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-` `const`  | [attributesToString](#XmlSaxStreamWriterattributesToString) | Returns the string representation of the attribute list described by `attrib`... |
| `+`  | [autoClose](#XmlSaxStreamWriterautoClose) | Internal automatic closing state. |
| `-`  | [elements](#XmlSaxStreamWriterelements) | Internal element stack. |
| `-`  | [indentationLevel](#XmlSaxStreamWriterindentationLevel) | Internal current indentation level. |
| `+`  | [indented](#XmlSaxStreamWriterindented) | Internal indentation format state. |
| `+` `const`  | [new](#XmlSaxStreamWriternew) | Creates a new writer on the stream given by `stream` .  |
| `+` `const`  | [onCData](#XmlSaxStreamWriteronCData) | Writes a CDATA section to the output stream. Returns `true` to continue input... |
| `+` `const`  | [onCharacters](#XmlSaxStreamWriteronCharacters) | Writes a character section to the output stream. Returns `true` to continue i... |
| `+` `const`  | [onComment](#XmlSaxStreamWriteronComment) | Writes a comment section to the output stream. Returns `true` to continue inp... |
| `+` `const`  | [onDtd](#XmlSaxStreamWriteronDtd) | Writes a DTD section to the output stream. Returns `true` to continue input s... |
| `+` `const`  | [onEndDocument](#XmlSaxStreamWriteronEndDocument) | Ends the data writing to the output stream. If autoClose is enabled, any non ... |
| `+` `const`  | [onEndElement](#XmlSaxStreamWriteronEndElement) | Writes a closing element to the output stream. If the element tag name does n... |
| `+` `const`  | [onProcessingInstruction](#XmlSaxStreamWriteronProcessingInstruction) | Writes a processing instruction to the output stream. Returns `true` to conti... |
| `+` `const`  | [onStartDocument](#XmlSaxStreamWriteronStartDocument) | Begins the data writing to the output stream. Returns `true` to continue inpu... |
| `+` `const`  | [onStartElement](#XmlSaxStreamWriteronStartElement) | Writes an opening element to the output stream. Returns `true` to continue in... |
| `-`  | [openElement](#XmlSaxStreamWriteropenElement) | Internal element state. |
| `-`  | [stream](#XmlSaxStreamWriterstream) | Internal stream object. |


# Descriptions

## XmlSaxHandle.onCData

`def (self, content)`


The reader calls this function when it has parsed a chunk of character data
inside a CDATA section. The character data is given through the `content`
parameter.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.


## XmlSaxHandle.onCharacters

`def (self, content)`


The reader calls this function when it has parsed a chunk of normal character
data. The character data is given through the `content` parameter.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.


## XmlSaxHandle.onComment

`def (self, content)`


The reader calls this function when it has parsed a comment. The comment
content is given through the `content` parameter.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.


## XmlSaxHandle.onDtd

`def (self, content)`


The reader calls this function when it has parsed a chunk of character data
inside a DTD section. The character data is given through the `content`
parameter.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.


## XmlSaxHandle.onEndDocument

`def (self)`


The reader calls this function after it has finished parsing. It is
called just once, and is the last handler function called. It is
called after the reader has read all input.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.


## XmlSaxHandle.onEndElement

`def (self, name)`


The reader calls this function when it has parsed an end element tag with
the name `name` .

If this function returns `false` the reader stops parsing and report an
unfinished parsing.


## XmlSaxHandle.onProcessingInstruction

`def (self, name, attributes)`


The reader calls this function when it has parsed a processing instruction.
The target name is given through the `name` parameter and each attributes
of the data is inserted in an hash (name to value) and passed through the
`attributes` parameter.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.


## XmlSaxHandle.onStartDocument

`def (self)`


The reader calls this function when it starts parsing the document. The
reader calls this function just once.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.


## XmlSaxHandle.onStartElement

`def (self, name, attributes)`


The reader calls this function when it has parsed a start element tag.
The tag name is given through the `name` parameter and each attributes
of the tag is inserted in an hash (name to value) and passed through the
`attributes` parameter.

There is a corresponding [onEndElement](#XmlSaxHandleonEndElement) call when the corresponding
end element tag is read. The [onStartElement](#XmlSaxHandleonStartElement) and [onEndElement](#XmlSaxHandleonEndElement)
calls are always nested correctly. Empty element tags (e.g. `<.../>` )
cause a [onStartElement](#XmlSaxHandleonStartElement) call to be immediately followed by an
[onEndElement](#XmlSaxHandleonEndElement) call.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.


## XmlSaxStream.<<

`def (self, data)`


Writes the content of `data` to the stream using the [write](#XmlSaxStreamwrite)
function, then returns a reference to the stream.


## XmlSaxStream.Parser.State.ReadAttributeName

`15`

Reading a tag attribute name (`<... ...` )

## XmlSaxStream.Parser.State.ReadAttributeValue

`16`

Reading a tag attribute value (`<... ...="..."` )

## XmlSaxStream.Parser.State.ReadCDataOpen

`4`

Reading a CDATA open token (`<![CDATA[` )

## XmlSaxStream.Parser.State.ReadCDataValue

`5`

Reading the content of a CDATA (`<![CDATA[...]]>` )

## XmlSaxStream.Parser.State.ReadCharacters

`3`

Reading character inside a markup (`<tag>...</tag>` )

## XmlSaxStream.Parser.State.ReadComment

`2`

Reading a comment (`<!-- ... -->` )

## XmlSaxStream.Parser.State.ReadDtdOpen

`6`

Reading a DTD open token (`<!DOCTYPE` )

## XmlSaxStream.Parser.State.ReadDtdValue

`7`

Reading the content of a DTD (`<!DOCTYPE ... [ ... ]>` )

## XmlSaxStream.Parser.State.ReadNext

`0`

Waiting for a new element

## XmlSaxStream.Parser.State.ReadOpen

`1`

Reading an opening token (`<` )

## XmlSaxStream.Parser.State.ReadProcessingInstructionAttributeName

`10`

Reading a processing instruction attribute name (`<?... ...` )

## XmlSaxStream.Parser.State.ReadProcessingInstructionAttributeValue

`11`

Reading a processing instruction attribute value (`<?... ...="..."` )

## XmlSaxStream.Parser.State.ReadProcessingInstructionTagEnd

`8`

Reading a processing instruction close token (`?>` )

## XmlSaxStream.Parser.State.ReadProcessingInstructionTagName

`9`

Reading a processing instruction tag name (`<?...` )

## XmlSaxStream.Parser.State.ReadTagEnd

`12`

Reading a tag close token (`</...>` )

## XmlSaxStream.Parser.State.ReadTagEndEmpty

`13`

Reading an empty tag close token (`<.../>` )

## XmlSaxStream.Parser.State.ReadTagName

`14`

Reading a tag name (`<...` )

## XmlSaxStream.Parser.eatWhiteSpace

`def (self, c)`


Returns the next non white space character.


## XmlSaxStream.Parser.handle

`null`

Internal handle object.

## XmlSaxStream.Parser.new

`def (self, stream, handle)`


Creates a new parser on the stream given by `stream` . The object
given by `handle` is used to send the generated event. It must be an
object using the [[XmlSaxHandle|serializer.xmlsaxstream#XmlSaxHandle]] type or a derived type.


## XmlSaxStream.Parser.parse

`def (self)`


Reads the XML document and parses it. Returns `true` if the parsing
is completed successfully; otherwise returns `false` , indicating that
an event has not been correctly handled by the handler.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## XmlSaxStream.Parser.parseAttrValue

`def (self)`


Returns the content of the next attribute value of the stream.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## XmlSaxStream.Parser.parseEscapeSequence

`def (self)`


Returns the value corresponding to the next escape sequence of the
stream.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## XmlSaxStream.Parser.stream

`null`

Internal stream object.

## XmlSaxStream.Writer.attributesToString

`def (self, attributes)`


Returns the string representation of the attribute list described by
`attributes` .


## XmlSaxStream.Writer.autoClose

`false`

Internal automatic closing state.

## XmlSaxStream.Writer.elements

`[]`

Internal element stack.

## XmlSaxStream.Writer.indentationLevel

`0`

Internal current indentation level.

## XmlSaxStream.Writer.indented

`false`

Internal indentation format state.

## XmlSaxStream.Writer.new

`def (self, stream)`


Creates a new writer on the stream given by `stream` .


## XmlSaxStream.Writer.onCData

`def (self, content)`


Writes a CDATA section to the output stream. Returns `true`
to continue input stream parsing.


## XmlSaxStream.Writer.onCharacters

`def (self, content)`


Writes a character section to the output stream. Returns `true`
to continue input stream parsing.


## XmlSaxStream.Writer.onComment

`def (self, content)`


Writes a comment section to the output stream. Returns `true`
to continue input stream parsing.


## XmlSaxStream.Writer.onDtd

`def (self, content)`


Writes a DTD section to the output stream. Returns `true`
to continue input stream parsing.


## XmlSaxStream.Writer.onEndDocument

`def (self)`


Ends the data writing to the output stream. If [autoClose](#XmlSaxStreamWriterautoClose) is
enabled, any non closed markups will be closed; otherwise all
remaining open markups are left unchanged. Returns `true` to continue
input stream parsing.


## XmlSaxStream.Writer.onEndElement

`def (self, name)`


Writes a closing element to the output stream. If the element tag
name does not match the previously opened element, the function
returns `false` to interput the parsing; otherwise returns `true` .


## XmlSaxStream.Writer.onProcessingInstruction

`def (self, name, attributes)`


Writes a processing instruction to the output stream. Returns `true`
to continue input stream parsing.


## XmlSaxStream.Writer.onStartDocument

`def (self)`


Begins the data writing to the output stream. Returns `true` to
continue input stream parsing.


## XmlSaxStream.Writer.onStartElement

`def (self, name, attributes)`


Writes an opening element to the output stream. Returns `true` to
continue input stream parsing.


## XmlSaxStream.Writer.openElement

`false`

Internal element state.

## XmlSaxStream.Writer.stream

`null`

Internal stream object.

## XmlSaxStream.escapeString

`def (str)`


Returns the content of `str` with special characters escaped to be
inserted in an XML document.


## XmlSaxStream.getHandle

`def (const self)`


Returns the handle used to handle XML content.


## XmlSaxStream.handle

`none`

Internal read handle.

## XmlSaxStream.isAutoClosing

`def (const self)`


Returns `true` if the stream automaticaly close the markups when writing;
otherwise returns `false` .


## XmlSaxStream.isIndented

`def (const self)`


Returns `true` if the stream indent the XML when writing; otherwise
returns `false` .


## XmlSaxStream.new

`def (self, stream)`


Creates a new stream for reading and writing data using `stream` .


## XmlSaxStream.read

`def (self)`


Reads the content of the stream. Returns `true` if all encountred events
have been correctly handled by the handler; otherwise returns `false` .
If the content of the stream is not a valid XML, an instance of
[[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised.


## XmlSaxStream.setAutoClosing

`def (self, enabled)`


Enables the automatic closing of the markups writed to the stream. If
`enabled` is `true` , the markups will be automaticaly closed; otherwise
the unclosed markups will be keeped to be slosed later.

Closed markups example:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<document attr="value">
    <tag attr="value"/>
</document>
```

Unclosed markups example:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<document attr="value">
    <tag attr="value"/>
```

> By default, the markups are not closed.


## XmlSaxStream.setHandle

`def (self, handle)`


Sets the handle used to handle XML content.


## XmlSaxStream.setIndented

`def (self, enabled)`


Enables the indentation of the XML writed to the stream. If `indented`
is `true` , the XML will be indented; otherwise the XML will be compact.

Indented example:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<document attr="value">
    <tag attr="value"/>
</document>
```

Compact example:
```xml
<?xml version="1.0" encoding="UTF-8"?><document attr="value"><tag attr="value"/></document>
```

> By default, the data is not indented.


## XmlSaxStream.write

`def (self, data)`


Writes the XML described by `data` to the stream. The XML will be adapted
to match the configuration sets by [setIndented](#XmlSaxStreamsetIndented) and
[setAutoClosing](#XmlSaxStreamsetAutoClosing). Returns `true` if all the data have been correctly
writed; otherwise returns `false` . If the content of the `data` is not a
valid XML, an instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised.


## XmlSaxStream.writer

`null`

Internal write handle.

