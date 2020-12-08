# Module

`load serializer.xmlsaxstream`



# Enums

## XmlSaxStream.Parser.State



| Constant | Value | Description |
|----------|-------|-------------|
| [read_attr_name](#XmlSaxStreamParserStateread_attr_name) | `15` |  |
| [read_attr_value](#XmlSaxStreamParserStateread_attr_value) | `16` |  |
| [read_cdata_open](#XmlSaxStreamParserStateread_cdata_open) | `4` |  |
| [read_cdata_value](#XmlSaxStreamParserStateread_cdata_value) | `5` |  |
| [read_characters](#XmlSaxStreamParserStateread_characters) | `3` |  |
| [read_comment](#XmlSaxStreamParserStateread_comment) | `2` |  |
| [read_dtd_open](#XmlSaxStreamParserStateread_dtd_open) | `6` |  |
| [read_dtd_value](#XmlSaxStreamParserStateread_dtd_value) | `7` |  |
| [read_next](#XmlSaxStreamParserStateread_next) | `0` |  |
| [read_open](#XmlSaxStreamParserStateread_open) | `1` |  |
| [read_p_i_attr_name](#XmlSaxStreamParserStateread_p_i_attr_name) | `10` |  |
| [read_p_i_attr_value](#XmlSaxStreamParserStateread_p_i_attr_value) | `11` |  |
| [read_p_i_tag_end](#XmlSaxStreamParserStateread_p_i_tag_end) | `8` |  |
| [read_p_i_tag_name](#XmlSaxStreamParserStateread_p_i_tag_name) | `9` |  |
| [read_tag_end](#XmlSaxStreamParserStateread_tag_end) | `12` |  |
| [read_tag_end_2](#XmlSaxStreamParserStateread_tag_end_2) | `13` |  |
| [read_tag_name](#XmlSaxStreamParserStateread_tag_name) | `14` |  |


# Classes

## XmlSaxHandle



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [cdata](#XmlSaxHandlecdata) |  |
| `+`  | [characters](#XmlSaxHandlecharacters) |  |
| `+`  | [comment](#XmlSaxHandlecomment) |  |
| `+`  | [dtd](#XmlSaxHandledtd) |  |
| `+`  | [endDocument](#XmlSaxHandleendDocument) |  |
| `+`  | [endElement](#XmlSaxHandleendElement) |  |
| `+`  | [processingInstruction](#XmlSaxHandleprocessingInstruction) |  |
| `+`  | [startDocument](#XmlSaxHandlestartDocument) |  |
| `+`  | [startElement](#XmlSaxHandlestartElement) |  |

## XmlSaxStream



### Inherits

* [[DocumentStream|serializer.documentstream#DocumentStream]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [<<](#XmlSaxStream-1) |  |
| `+` `class` | [InvalidDocument](#XmlSaxStreamInvalidDocument) |  |
| `-` `class` | [Parser](#XmlSaxStreamParser) |  |
| `-` `class` | [Writer](#XmlSaxStreamWriter) |  |
| `+` `@`  | [escapeString](#XmlSaxStreamescapeString) |  |
| `+`  | [getHandle](#XmlSaxStreamgetHandle) |  |
| `-`  | [handle](#XmlSaxStreamhandle) |  |
| `+`  | [isAutoClosing](#XmlSaxStreamisAutoClosing) |  |
| `+`  | [isIndented](#XmlSaxStreamisIndented) |  |
| `+`  | [new](#XmlSaxStreamnew) |  |
| `+`  | [read](#XmlSaxStreamread) |  |
| `+`  | [setAutoClosing](#XmlSaxStreamsetAutoClosing) |  |
| `+`  | [setHandle](#XmlSaxStreamsetHandle) |  |
| `+`  | [setIndented](#XmlSaxStreamsetIndented) |  |
| `+`  | [write](#XmlSaxStreamwrite) |  |
| `-`  | [writer](#XmlSaxStreamwriter) |  |

## XmlSaxStream.InvalidDocument



### Inherits

* [[Exception|exception.exception#Exception]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [column](#XmlSaxStreamInvalidDocumentcolumn) |  |
| `-`  | [error](#XmlSaxStreamInvalidDocumenterror) |  |
| `+`  | [getColumnNumber](#XmlSaxStreamInvalidDocumentgetColumnNumber) |  |
| `+`  | [getError](#XmlSaxStreamInvalidDocumentgetError) |  |
| `+`  | [getLineNumber](#XmlSaxStreamInvalidDocumentgetLineNumber) |  |
| `-`  | [line](#XmlSaxStreamInvalidDocumentline) |  |
| `+`  | [new](#XmlSaxStreamInvalidDocumentnew) |  |
| `+`  | [show](#XmlSaxStreamInvalidDocumentshow) |  |

## XmlSaxStream.Parser



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `enum` | [State](#XmlSaxStreamParserState) |  |
| `-`  | [eatWhiteSpace](#XmlSaxStreamParsereatWhiteSpace) |  |
| `-`  | [handle](#XmlSaxStreamParserhandle) |  |
| `+`  | [new](#XmlSaxStreamParsernew) |  |
| `+`  | [parse](#XmlSaxStreamParserparse) |  |
| `-`  | [parseAttrValue](#XmlSaxStreamParserparseAttrValue) |  |
| `-`  | [parseEscapeSequence](#XmlSaxStreamParserparseEscapeSequence) |  |
| `-`  | [stream](#XmlSaxStreamParserstream) |  |

## XmlSaxStream.Writer



### Inherits

* [[XmlSaxHandle|serializer.xmlsaxstream#XmlSaxHandle]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [attributesToString](#XmlSaxStreamWriterattributesToString) |  |
| `+`  | [autoClose](#XmlSaxStreamWriterautoClose) |  |
| `+`  | [cdata](#XmlSaxStreamWritercdata) |  |
| `+`  | [characters](#XmlSaxStreamWritercharacters) |  |
| `+`  | [comment](#XmlSaxStreamWritercomment) |  |
| `+`  | [dtd](#XmlSaxStreamWriterdtd) |  |
| `-`  | [elements](#XmlSaxStreamWriterelements) |  |
| `+`  | [endDocument](#XmlSaxStreamWriterendDocument) |  |
| `+`  | [endElement](#XmlSaxStreamWriterendElement) |  |
| `-`  | [indentationLevel](#XmlSaxStreamWriterindentationLevel) |  |
| `+`  | [indented](#XmlSaxStreamWriterindented) |  |
| `+`  | [new](#XmlSaxStreamWriternew) |  |
| `-`  | [openElement](#XmlSaxStreamWriteropenElement) |  |
| `+`  | [processingInstruction](#XmlSaxStreamWriterprocessingInstruction) |  |
| `+`  | [startDocument](#XmlSaxStreamWriterstartDocument) |  |
| `+`  | [startElement](#XmlSaxStreamWriterstartElement) |  |
| `-`  | [stream](#XmlSaxStreamWriterstream) |  |


# Descriptions

## XmlSaxHandle.cdata

`def (self, content)`



## XmlSaxHandle.characters

`def (self, content)`



## XmlSaxHandle.comment

`def (self, content)`



## XmlSaxHandle.dtd

`def (self, content)`



## XmlSaxHandle.endDocument

`def (self)`



## XmlSaxHandle.endElement

`def (self, name)`



## XmlSaxHandle.processingInstruction

`def (self, name, attributes)`



## XmlSaxHandle.startDocument

`def (self)`



## XmlSaxHandle.startElement

`def (self, name, attributes)`



## XmlSaxStream.<<

`def (self, data)`



## XmlSaxStream.InvalidDocument.column

`0`



## XmlSaxStream.InvalidDocument.error

`''`



## XmlSaxStream.InvalidDocument.getColumnNumber

`def (self)`



## XmlSaxStream.InvalidDocument.getError

`def (self)`



## XmlSaxStream.InvalidDocument.getLineNumber

`def (self)`



## XmlSaxStream.InvalidDocument.line

`1`



## XmlSaxStream.InvalidDocument.new

`def (self, line, column, error)`



## XmlSaxStream.InvalidDocument.show

`def (self)`



## XmlSaxStream.Parser.State.read_attr_name

`15`



## XmlSaxStream.Parser.State.read_attr_value

`16`



## XmlSaxStream.Parser.State.read_cdata_open

`4`



## XmlSaxStream.Parser.State.read_cdata_value

`5`



## XmlSaxStream.Parser.State.read_characters

`3`



## XmlSaxStream.Parser.State.read_comment

`2`



## XmlSaxStream.Parser.State.read_dtd_open

`6`



## XmlSaxStream.Parser.State.read_dtd_value

`7`



## XmlSaxStream.Parser.State.read_next

`0`



## XmlSaxStream.Parser.State.read_open

`1`



## XmlSaxStream.Parser.State.read_p_i_attr_name

`10`



## XmlSaxStream.Parser.State.read_p_i_attr_value

`11`



## XmlSaxStream.Parser.State.read_p_i_tag_end

`8`



## XmlSaxStream.Parser.State.read_p_i_tag_name

`9`



## XmlSaxStream.Parser.State.read_tag_end

`12`



## XmlSaxStream.Parser.State.read_tag_end_2

`13`



## XmlSaxStream.Parser.State.read_tag_name

`14`



## XmlSaxStream.Parser.eatWhiteSpace

`def (self, c)`



## XmlSaxStream.Parser.handle

`null`



## XmlSaxStream.Parser.new

`def (self, stream, handle)`



## XmlSaxStream.Parser.parse

`def (self)`



## XmlSaxStream.Parser.parseAttrValue

`def (self)`



## XmlSaxStream.Parser.parseEscapeSequence

`def (self)`



## XmlSaxStream.Parser.stream

`null`



## XmlSaxStream.Writer.attributesToString

`def (self, attributes)`



## XmlSaxStream.Writer.autoClose

`false`



## XmlSaxStream.Writer.cdata

`def (self, content)`



## XmlSaxStream.Writer.characters

`def (self, content)`



## XmlSaxStream.Writer.comment

`def (self, content)`



## XmlSaxStream.Writer.dtd

`def (self, content)`



## XmlSaxStream.Writer.elements

`[]`



## XmlSaxStream.Writer.endDocument

`def (self)`



## XmlSaxStream.Writer.endElement

`def (self, name)`



## XmlSaxStream.Writer.indentationLevel

`0`



## XmlSaxStream.Writer.indented

`false`



## XmlSaxStream.Writer.new

`def (self, stream)`



## XmlSaxStream.Writer.openElement

`false`



## XmlSaxStream.Writer.processingInstruction

`def (self, name, attributes)`



## XmlSaxStream.Writer.startDocument

`def (self)`



## XmlSaxStream.Writer.startElement

`def (self, name, attributes)`



## XmlSaxStream.Writer.stream

`null`



## XmlSaxStream.escapeString

`def (str)`



## XmlSaxStream.getHandle

`def (self)`



## XmlSaxStream.handle

`none`



## XmlSaxStream.isAutoClosing

`def (self)`



## XmlSaxStream.isIndented

`def (self)`



## XmlSaxStream.new

`def (self, stream)`



## XmlSaxStream.read

`def (self)`



## XmlSaxStream.setAutoClosing

`def (self, enabled)`



## XmlSaxStream.setHandle

`def (self, handle)`



## XmlSaxStream.setIndented

`def (self, enabled)`



## XmlSaxStream.write

`def (self, data)`



## XmlSaxStream.writer

`null`



