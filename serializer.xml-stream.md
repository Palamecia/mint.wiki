# Module `serializer.xml-stream`

## Description

`load serializer.xml-stream`

This module provides the [Serializer.XmlStream](serializer.xml-stream#SerializerXmlStream) class which allow to read and
write XML documents.

## Packages

* [[Serializer|Package Serializer]]

## Enums

### Serializer.XmlStream.ReadElementTextBehavior

This enum describe the behavior of the [readElementText](readElementText) method when
a child element is encountered.

| Constant | Value | Description |
|----------|-------|-------------|
| [ErrorOnUnexpectedElement](#SerializerXmlStreamReadElementTextBehaviorErrorOnUnexpectedElement) | `0` | The children elements makes the stream raises an instance of `Serializer.XmlSt`... |
| [IncludeChildElements](#SerializerXmlStreamReadElementTextBehaviorIncludeChildElements) | `1` | The children elements are included in the element text.  |
| [SkipChildElements](#SerializerXmlStreamReadElementTextBehaviorSkipChildElements) | `2` | The children elements are ignored.  |
### Serializer.XmlStream.Reader.State

This enum describe the current state of the parser. The values of
this enum will be used to check how to handle the next character.

| Constant | Value | Description |
|----------|-------|-------------|
| [ReadAttributeName](#SerializerXmlStreamReaderStateReadAttributeName) | `15` | Reading a tag attribute name (`<... ...`)  |
| [ReadAttributeValue](#SerializerXmlStreamReaderStateReadAttributeValue) | `16` | Reading a tag attribute value (`<... ...="..."`)  |
| [ReadCDataOpen](#SerializerXmlStreamReaderStateReadCDataOpen) | `4` | Reading a CDATA open token (`<![CDATA[`)  |
| [ReadCDataValue](#SerializerXmlStreamReaderStateReadCDataValue) | `5` | Reading the content of a CDATA (`<![CDATA[...]]>`)  |
| [ReadCharacters](#SerializerXmlStreamReaderStateReadCharacters) | `3` | Reading character inside a markup (`<tag>...</tag>`)  |
| [ReadComment](#SerializerXmlStreamReaderStateReadComment) | `2` | Reading a comment (`<!-- ... -->`)  |
| [ReadDtdOpen](#SerializerXmlStreamReaderStateReadDtdOpen) | `6` | Reading a DTD open token (`<!DOCTYPE`)  |
| [ReadDtdValue](#SerializerXmlStreamReaderStateReadDtdValue) | `7` | Reading the content of a DTD (`<!DOCTYPE ... [ ... ]>`)  |
| [ReadNext](#SerializerXmlStreamReaderStateReadNext) | `0` | Waiting for a new element  |
| [ReadOpen](#SerializerXmlStreamReaderStateReadOpen) | `1` | Reading an opening token (`<`)  |
| [ReadProcessingInstructionAttributeName](#SerializerXmlStreamReaderStateReadProcessingInstructionAttributeName) | `10` | Reading a processing instruction attribute name (`<?... ...`)  |
| [ReadProcessingInstructionAttributeValue](#SerializerXmlStreamReaderStateReadProcessingInstructionAttributeValue) | `11` | Reading a processing instruction attribute value (`<?... ...="..."`)  |
| [ReadProcessingInstructionTagEnd](#SerializerXmlStreamReaderStateReadProcessingInstructionTagEnd) | `8` | Reading a processing instruction close token (`?>`)  |
| [ReadProcessingInstructionTagName](#SerializerXmlStreamReaderStateReadProcessingInstructionTagName) | `9` | Reading a processing instruction tag name (`<?...`)  |
| [ReadTagEnd](#SerializerXmlStreamReaderStateReadTagEnd) | `12` | Reading a tag close token (`</...>`)  |
| [ReadTagEndEmpty](#SerializerXmlStreamReaderStateReadTagEndEmpty) | `13` | Reading an empty tag close token (`<.../>`)  |
| [ReadTagName](#SerializerXmlStreamReaderStateReadTagName) | `14` | Reading a tag name (`<...`)  |
### Serializer.XmlStream.TokenType

| Constant | Value | Description |
|----------|-------|-------------|
| [CDATA](#SerializerXmlStreamTokenTypeCDATA) | `8` |  |
| [Characters](#SerializerXmlStreamTokenTypeCharacters) | `6` |  |
| [Comment](#SerializerXmlStreamTokenTypeComment) | `7` |  |
| [DTD](#SerializerXmlStreamTokenTypeDTD) | `9` |  |
| [EndDocument](#SerializerXmlStreamTokenTypeEndDocument) | `3` |  |
| [EndElement](#SerializerXmlStreamTokenTypeEndElement) | `5` |  |
| [Invalid](#SerializerXmlStreamTokenTypeInvalid) | `0` |  |
| [ProcessingInstruction](#SerializerXmlStreamTokenTypeProcessingInstruction) | `1` |  |
| [StartDocument](#SerializerXmlStreamTokenTypeStartDocument) | `2` |  |
| [StartElement](#SerializerXmlStreamTokenTypeStartElement) | `4` |  |

## Classes

### Serializer.XmlAttribute

This class is the representation of an XML attribute.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!=](#SerializerXmlAttribute-1) | Returns `false` if `other` is the same attribute than `self`; otherwise returns `true`.  |
| `const`  | [==](#SerializerXmlAttribute-2) | Returns `true` if `other` is the same attribute than `self`; otherwise returns `false`.  |
| `const`  | [getLocalName](#SerializerXmlAttributegetLocalName) | Returns the local name of the attribute.  |
| `const`  | [getNamespaceUri](#SerializerXmlAttributegetNamespaceUri) | Returns the namespace URI of the attribute.  |
| `const`  | [getPrefix](#SerializerXmlAttributegetPrefix) | Returns the prefix (namespace) of the attribute.  |
| `const`  | [getQualifiedName](#SerializerXmlAttributegetQualifiedName) | Returns the qualified name of the attribute (prefix + name).  |
| `const`  | [getValue](#SerializerXmlAttributegetValue) | Returns the value of the attribute.  |
| `const`  | [new](#SerializerXmlAttributenew) | Creates a new empty attribute.  |
| `const`  | [setValue](#SerializerXmlAttributesetValue) | Sets the value of the attribute to `value`.  |
| `const`  | [toString](#SerializerXmlAttributetoString) | Returns the string representation of the attribute.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [localName](#SerializerXmlAttributelocalName) | Internal attribute name.  |
| `final`  | [namespaceUri](#SerializerXmlAttributenamespaceUri) | Internal attribute namespace URI.  |
| `final`  | [qualifiedName](#SerializerXmlAttributequalifiedName) | Internal attribute qualified name.  |
| `final`  | [value](#SerializerXmlAttributevalue) | Internal attribute value.  |


### Serializer.XmlAttributes

This class is the representation of an element's XML attributes.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!=](#SerializerXmlAttributes-1) | Returns `true` if `other` is not equal to this list of attributes; otherwise retu... |
| `const`  | [:=](#SerializerXmlAttributes-2) | Copies the attributes contained in `other` into `self` then returns `self`.  |
| `const`  | [<<](#SerializerXmlAttributes-3) | Inserts `attr` at the end of the list.  |
| `const`  | [==](#SerializerXmlAttributes-4) | Returns `true` if `other` is equal to this list of attributes; otherwise returns ``... |
| `const`  | [[]](#SerializerXmlAttributes-5) | Returns the attribute at the given `index`.  |
| `const`  | [[]=](#SerializerXmlAttributes-6) | Sets the value of the first attribute with the given `qualifiedName` to `value`. ... |
| `const`  | [clear](#SerializerXmlAttributesclear) | Removes all the attributes of the list.  |
| `const`  | [contains](#SerializerXmlAttributescontains) | Returns `true` if the list contains an attribute with the given `qualifiedName`; ... |
| `const`  | [containsNS](#SerializerXmlAttributescontainsNS) | Returns `true` if the list contains an attribute with the givens `namespaceUri` and ``... |
| `const`  | [get](#SerializerXmlAttributesget) | Returns the first attribute with the given `qualifiedName`.  |
| `const`  | [getNS](#SerializerXmlAttributesgetNS) | Returns the first attribute with the givens `namespaceUri` and `localName`.  |
| `const`  | [in](#SerializerXmlAttributesin) | Returns `true` if the list contains an attribute with the given `qualifiedName`; ... |
| `const`  | [indexOf](#SerializerXmlAttributesindexOf) | Returns the index position of the first attribute with the given `qualifiedName`... |
| `const`  | [indexOfNS](#SerializerXmlAttributesindexOfNS) | Returns the index position of the first attribute with the givens `namespaceUri`... |
| `const`  | [insert](#SerializerXmlAttributesinsert) | Creates a new attribute with the given `qualifiedName` and `value` at the given `i`... |
| `const`  | [insertNS](#SerializerXmlAttributesinsertNS) | Creates a new attribute with the given `namespaceUri`, `qualifiedName` and `value` ... |
| `const`  | [isEmpty](#SerializerXmlAttributesisEmpty) | Returns `true` if the list is empty; otherwise returns `false`.  |
| `const`  | [remove](#SerializerXmlAttributesremove) | Removes the first attribute with the given `qualifiedName`.  |
| `const`  | [removeNS](#SerializerXmlAttributesremoveNS) | Removes the first attribute with the givens `namespaceUri` and `localName`.  |
| `const`  | [size](#SerializerXmlAttributessize) | Returns the number of attributes in the list.  |
| `const`  | [toString](#SerializerXmlAttributestoString) | Returns the string representation of the attribute list.  |
| `const`  | [value](#SerializerXmlAttributesvalue) | Returns the value of the first attribute with the given `qualifiedName`. Returns ``... |
| `const`  | [valueNS](#SerializerXmlAttributesvalueNS) | Returns the value of the first attribute with the givens `namespaceUri` and `loc`... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [attributes](#SerializerXmlAttributesattributes) | Internal attributes.  |


### Serializer.XmlStream

This class class provides a way to read and write XML documents.

#### Inherits

* [Serializer.DocumentStream](serializer.document-stream#SerializerDocumentStream)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [<<](#SerializerXmlStream-1) | Writes the content of `data` to the stream using the `Serializer.XmlStream.write` ... |
| `enum` | [ReadElementTextBehavior](#SerializerXmlStreamReadElementTextBehavior) | This enum describe the behavior of the `Serializer.XmlStream.ReadElementTextBe`... |
| `enum` | [TokenType](#SerializerXmlStreamTokenType) |  |
| `@` `const`  | [escapeString](#SerializerXmlStreamescapeString) | Returns the content of `str` with special characters escaped to be inserted in ... |
| `const`  | [getAttributes](#SerializerXmlStreamgetAttributes) | Returns current element's attributs as instances of `Serializer.XmlStream.Seri`... |
| `const`  | [getDocumentEncoding](#SerializerXmlStreamgetDocumentEncoding) | Returns the name of the encoding used by the document.  |
| `const`  | [getDocumentVersion](#SerializerXmlStreamgetDocumentVersion) | Returns the version of the XML standard used by the document.  |
| `const`  | [getLocalName](#SerializerXmlStreamgetLocalName) | Returns the name of the current element.  |
| `const`  | [getNamespaceUri](#SerializerXmlStreamgetNamespaceUri) | Returns the namespace URI of the current element.  |
| `const`  | [getPrefix](#SerializerXmlStreamgetPrefix) | Returns the prefix (namespace) of the current element.  |
| `const`  | [getProcessingInstructionData](#SerializerXmlStreamgetProcessingInstructionData) | Returns the current processing instruction's data as instances of `Serializer.`... |
| `const`  | [getProcessingInstructionTarget](#SerializerXmlStreamgetProcessingInstructionTarget) | Returns the current processing instructions's target.  |
| `const`  | [getQualifiedName](#SerializerXmlStreamgetQualifiedName) | Returns the qualified name of the current element (prefix + name).  |
| `const`  | [getText](#SerializerXmlStreamgetText) | Returns the current texte.  |
| `const`  | [getTokenString](#SerializerXmlStreamgetTokenString) | Returns the last read token's text as a string.  |
| `const`  | [getTokenType](#SerializerXmlStreamgetTokenType) | Returns the last read token's type as a value of `Serializer.XmlStream.Seriali`... |
| `const`  | [isAutoClosing](#SerializerXmlStreamisAutoClosing) | Returns `true` if the stream automatically close the markups when writing; othe... |
| `const`  | [isCDATA](#SerializerXmlStreamisCDATA) | Returns `true`if the last read token's type is `Serializer.XmlStream.Serializer.`... |
| `const`  | [isCharacters](#SerializerXmlStreamisCharacters) | Returns `true`if the last read token's type is `Serializer.XmlStream.Serializer.`... |
| `const`  | [isComment](#SerializerXmlStreamisComment) | Returns `true`if the last read token's type is `Serializer.XmlStream.Serializer.`... |
| `const`  | [isDTD](#SerializerXmlStreamisDTD) | Returns `true`if the last read token's type is `Serializer.XmlStream.Serializer.`... |
| `const`  | [isEndDocument](#SerializerXmlStreamisEndDocument) | Returns `true`if the last read token's type is `Serializer.XmlStream.Serializer.`... |
| `const`  | [isEndElement](#SerializerXmlStreamisEndElement) | Returns `true`if the last read token's type is `Serializer.XmlStream.Serializer.`... |
| `const`  | [isIndented](#SerializerXmlStreamisIndented) | Returns `true` if the stream indent the XML when writing; otherwise returns `false`. |
| `const`  | [isProcessingInstruction](#SerializerXmlStreamisProcessingInstruction) | Returns `true`if the last read token's type is `Serializer.XmlStream.Serializer.`... |
| `const`  | [isStandaloneDocument](#SerializerXmlStreamisStandaloneDocument) | Returns `true` if the standalone attribute of the document is set; otherwise re... |
| `const`  | [isStartDocument](#SerializerXmlStreamisStartDocument) | Returns `true`if the last read token's type is `Serializer.XmlStream.Serializer.`... |
| `const`  | [isStartElement](#SerializerXmlStreamisStartElement) | Returns `true`if the last read token's type is `Serializer.XmlStream.Serializer.`... |
| `const`  | [new](#SerializerXmlStreamnew) | Creates a new stream for reading and writing data using `stream`.  |
| `override` `const`  | [read](#SerializerXmlStreamread) | Reads the next token of the stream and returns its type. The stream context i... |
| `const`  | [readElementText](#SerializerXmlStreamreadElementText) | Returns the whole text contained in the current element. The `behavior` must be... |
| `const`  | [readStartElement](#SerializerXmlStreamreadStartElement) | Reads the stream until the next `Serializer.XmlStream.Serializer.XmlStream.Tok`... |
| `const`  | [setAutoClosing](#SerializerXmlStreamsetAutoClosing) | Enables the automatic closing of the markups written to the stream. If `enabled`... |
| `const`  | [setIndented](#SerializerXmlStreamsetIndented) | Enables the indentation of the XML written to the stream. If `indented` is `true`... |
| `const`  | [skipCurrentElement](#SerializerXmlStreamskipCurrentElement) | Reads the stream until the end of the current element.  |
| `@` `const`  | [toLocalName](#SerializerXmlStreamtoLocalName) | Returns the local name corresponding to the given `qualifiedName`.  |
| `const`  | [write](#SerializerXmlStreamwrite) | Writes the XML described by `data` to the stream. The XML will be adapted to ma... |
| `const`  | [writeCData](#SerializerXmlStreamwriteCData) | Writes a CDATA section to the output stream. Returns `true` on success; otherwi... |
| `const`  | [writeCharacters](#SerializerXmlStreamwriteCharacters) | Writes a character section to the output stream. Returns `true` on success; oth... |
| `const`  | [writeComment](#SerializerXmlStreamwriteComment) | Writes a comment section to the output stream. Returns `true` on success; other... |
| `const`  | [writeDtd](#SerializerXmlStreamwriteDtd) | Writes a DTD section to the output stream. Returns `true` on success; otherwise... |
| `const`  | [writeEmptyElement](#SerializerXmlStreamwriteEmptyElement) | Writes an opening element to the output stream. Returns `true` on success; othe... |
| `const`  | [writeEmptyElementNS](#SerializerXmlStreamwriteEmptyElementNS) | Writes an opening element to the output stream. Returns `true` on success; othe... |
| `const`  | [writeEndDocument](#SerializerXmlStreamwriteEndDocument) | Ends the data writing to the output stream. Returns `true` on success; otherwis... |
| `const`  | [writeEndElement](#SerializerXmlStreamwriteEndElement) | Writes a closing element to the output stream. If the element tag name does n... |
| `const`  | [writeEndElementNS](#SerializerXmlStreamwriteEndElementNS) | Writes a closing element to the output stream. If the element tag name does n... |
| `const`  | [writeProcessingInstruction](#SerializerXmlStreamwriteProcessingInstruction) | Writes a processing instruction to the output stream. Returns `true` on success... |
| `const`  | [writeStartDocument](#SerializerXmlStreamwriteStartDocument) | Begins the data writing to the output stream. Returns `true` on success; otherw... |
| `const`  | [writeStartElement](#SerializerXmlStreamwriteStartElement) | Writes an opening element to the output stream. Returns `true` on success; othe... |
| `const`  | [writeStartElementNS](#SerializerXmlStreamwriteStartElementNS) | Writes an opening element to the output stream. Returns `true` on success; othe... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `class` | [Reader](#SerializerXmlStreamReader) | This class provides a parser to convert an XML stream to tokens.  |
| `class` | [Writer](#SerializerXmlStreamWriter) | This class provides a writer to convert events to formatted XML into a stream.  |
| `final`  | [reader](#SerializerXmlStreamreader) | Internal reader context.  |
| `final`  | [writer](#SerializerXmlStreamwriter) | Internal writer context.  |


### Serializer.XmlStream.Reader

This class provides a parser to convert an XML stream to tokens.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `class` | [Attribute](#SerializerXmlStreamReaderAttribute) | This class describe an attribute.  |
| `class` | [NamespaceDeclaration](#SerializerXmlStreamReaderNamespaceDeclaration) | This class describe a namespace declaration.  |
| `enum` | [State](#SerializerXmlStreamReaderState) | This enum describe the current state of the parser. The values of this enum w... |
| `class` | [Tag](#SerializerXmlStreamReaderTag) | This class describe an element tag.  |
| `final`  | [attributes](#SerializerXmlStreamReaderattributes) |  |
| `final`  | [encoding](#SerializerXmlStreamReaderencoding) |  |
| `final`  | [hasCheckedStartDocument](#SerializerXmlStreamReaderhasCheckedStartDocument) |  |
| `final`  | [namespaceUri](#SerializerXmlStreamReadernamespaceUri) |  |
| `const`  | [new](#SerializerXmlStreamReadernew) | Creates a new parser on the stream given by `stream`.  |
| `const`  | [parse](#SerializerXmlStreamReaderparse) | Reads the XML document and parses it until the next token. Returns `true` if th... |
| `final`  | [qualifiedName](#SerializerXmlStreamReaderqualifiedName) |  |
| `final`  | [standalone](#SerializerXmlStreamReaderstandalone) |  |
| `final`  | [state](#SerializerXmlStreamReaderstate) |  |
| `final`  | [text](#SerializerXmlStreamReadertext) |  |
| `final`  | [tokenString](#SerializerXmlStreamReadertokenString) |  |
| `final`  | [type](#SerializerXmlStreamReadertype) |  |
| `final`  | [version](#SerializerXmlStreamReaderversion) |  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `const`  | [eatWhiteSpace](#SerializerXmlStreamReadereatWhiteSpace) | Returns the next non white space character.  |
| `final`  | [elements](#SerializerXmlStreamReaderelements) |  |
| `final` `const`  | [handleEndElement](#SerializerXmlStreamReaderhandleEndElement) | Handles a end element token.  |
| `final` `const`  | [handleStartElement](#SerializerXmlStreamReaderhandleStartElement) | Handles a start element token.  |
| `final` `const`  | [handleXmlAttribute](#SerializerXmlStreamReaderhandleXmlAttribute) | Handles an XML attribute.  |
| `final`  | [internalAttributes](#SerializerXmlStreamReaderinternalAttributes) |  |
| `final` `const`  | [namespaceForPrefix](#SerializerXmlStreamReadernamespaceForPrefix) | Returns the namespace URI for the given `prefix`.  |
| `final`  | [namespaces](#SerializerXmlStreamReadernamespaces) |  |
| `final` `const`  | [parseAttributeValue](#SerializerXmlStreamReaderparseAttributeValue) | Returns the content of the next attribute value of the stream. An instance of ``... |
| `final` `const`  | [parseEscapeSequence](#SerializerXmlStreamReaderparseEscapeSequence) | Returns the value corresponding to the next escape sequence of the stream. An... |
| `final` `const`  | [resolveNamespaces](#SerializerXmlStreamReaderresolveNamespaces) | Resolve all namespaces for the current element  |
| `final`  | [stream](#SerializerXmlStreamReaderstream) | Internal stream object.  |


### Serializer.XmlStream.Reader.Attribute

This class describe an attribute.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [prefix](#SerializerXmlStreamReaderAttributeprefix) |  |
| `final`  | [qualifiedName](#SerializerXmlStreamReaderAttributequalifiedName) |  |
| `final`  | [value](#SerializerXmlStreamReaderAttributevalue) |  |


### Serializer.XmlStream.Reader.NamespaceDeclaration

This class describe a namespace declaration.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [prefix](#SerializerXmlStreamReaderNamespaceDeclarationprefix) |  |
| `final`  | [uri](#SerializerXmlStreamReaderNamespaceDeclarationuri) |  |


### Serializer.XmlStream.Reader.Tag

This class describe an element tag.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [namespaceIndex](#SerializerXmlStreamReaderTagnamespaceIndex) |  |
| `final`  | [namespaceUri](#SerializerXmlStreamReaderTagnamespaceUri) |  |
| `final`  | [qualifiedName](#SerializerXmlStreamReaderTagqualifiedName) |  |


### Serializer.XmlStream.Writer

This class provides a writer to convert events to formatted XML into a
stream.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [autoClose](#SerializerXmlStreamWriterautoClose) | Internal automatic closing state.  |
| `final`  | [indented](#SerializerXmlStreamWriterindented) | Internal indentation format state.  |
| `const`  | [new](#SerializerXmlStreamWriternew) | Creates a new writer on the stream given by `stream`.  |
| `const`  | [onCData](#SerializerXmlStreamWriteronCData) | Writes a CDATA section to the output stream. Returns `true` to continue input s... |
| `const`  | [onCharacters](#SerializerXmlStreamWriteronCharacters) | Writes a character section to the output stream. Returns `true` to continue inp... |
| `const`  | [onComment](#SerializerXmlStreamWriteronComment) | Writes a comment section to the output stream. Returns `true` to continue input... |
| `const`  | [onDtd](#SerializerXmlStreamWriteronDtd) | Writes a DTD section to the output stream. Returns `true` to continue input str... |
| `const`  | [onEndDocument](#SerializerXmlStreamWriteronEndDocument) | Ends the data writing to the output stream. Returns `true` to continue input st... |
| `const`  | [onEndElement](#SerializerXmlStreamWriteronEndElement) | Writes a closing element to the output stream. If the element tag name does n... |
| `const`  | [onProcessingInstruction](#SerializerXmlStreamWriteronProcessingInstruction) | Writes a processing instruction to the output stream. Returns `true` to continu... |
| `const`  | [onStartDocument](#SerializerXmlStreamWriteronStartDocument) | Begins the data writing to the output stream. Returns `true` to continue input ... |
| `const`  | [onStartElement](#SerializerXmlStreamWriteronStartElement) | Writes an opening element to the output stream. Returns `true` to continue inpu... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [elements](#SerializerXmlStreamWriterelements) | Internal element stack.  |
| `final`  | [indentationLevel](#SerializerXmlStreamWriterindentationLevel) | Internal current indentation level.  |
| `final`  | [openElement](#SerializerXmlStreamWriteropenElement) | Internal element state.  |
| `final`  | [stream](#SerializerXmlStreamWriterstream) | Internal stream object.  |



## Descriptions

### Serializer.XmlAttribute.!=

`def (const self, const other)`

Returns `false` if `other` is the same attribute than `self`; otherwise
returns `true`.

### Serializer.XmlAttribute.==

`def (const self, const other)`

Returns `true` if `other` is the same attribute than `self`; otherwise
returns `false`.

### Serializer.XmlAttribute.getLocalName

`def (const self)`

Returns the local name of the attribute.

### Serializer.XmlAttribute.getNamespaceUri

`def (const self)`

Returns the namespace URI of the attribute.

### Serializer.XmlAttribute.getPrefix

`def (const self)`

Returns the prefix (namespace) of the attribute.

### Serializer.XmlAttribute.getQualifiedName

`def (const self)`

Returns the qualified name of the attribute (prefix + name).

### Serializer.XmlAttribute.getValue

`def (const self)`

Returns the value of the attribute.

### Serializer.XmlAttribute.localName

`''`

Internal attribute name.

### Serializer.XmlAttribute.namespaceUri

`''`

Internal attribute namespace URI.

### Serializer.XmlAttribute.new

`def (self)`

Creates a new empty attribute.

`def (self, qualifiedName, value)`

Creates a new attribute with the given `qualifiedName` and `value`.

`def (self, namespaceUri, qualifiedName, value)`

Creates a new attribute with the given `namespaceUri`, `qualifiedName`
and `value`.

### Serializer.XmlAttribute.qualifiedName

`''`

Internal attribute qualified name.

### Serializer.XmlAttribute.setValue

`def (self, const value)`

Sets the value of the attribute to `value`.

### Serializer.XmlAttribute.toString

`def (const self)`

Returns the string representation of the attribute.

### Serializer.XmlAttribute.value

`''`

Internal attribute value.

### Serializer.XmlAttributes.!=

`def (const self, const other)`

Returns `true` if `other` is not equal to this list of attributes; otherwise
returns `false`.

Two lists are considered equal if they contain the same attributes in the
same order.

### Serializer.XmlAttributes.:=

`def (self, other)`

Copies the attributes contained in `other` into `self` then returns
`self`.

### Serializer.XmlAttributes.<<

`def (self, attr)`

Inserts `attr` at the end of the list.

### Serializer.XmlAttributes.==

`def (const self, const other)`

Returns `true` if `other` is equal to this list of attributes; otherwise
returns `false`.

Two lists are considered equal if they contain the same attributes in the
same order.

### Serializer.XmlAttributes.[]

`def (const self, const index)`

Returns the attribute at the given `index`.

### Serializer.XmlAttributes.[]=

`def (self, const qualifiedName, const value)`

Sets the value of the first attribute with the given `qualifiedName` to
`value`. If no element matched, a new attribute is created at the end of
the list.

### Serializer.XmlAttributes.attributes

`[]`

Internal attributes.

### Serializer.XmlAttributes.clear

`def (self)`

Removes all the attributes of the list.

### Serializer.XmlAttributes.contains

`def (const self, const qualifiedName)`

Returns `true` if the list contains an attribute with the given
`qualifiedName`; otherwise returns `false`.

### Serializer.XmlAttributes.containsNS

`def (const self, const namespaceUri, const localName)`

Returns `true` if the list contains an attribute with the givens
`namespaceUri` and `localName`; otherwise returns `false`.

### Serializer.XmlAttributes.get

`def (const self, const qualifiedName)`

Returns the first attribute with the given `qualifiedName`.

### Serializer.XmlAttributes.getNS

`def (const self, const namespaceUri, const localName)`

Returns the first attribute with the givens `namespaceUri` and
`localName`.

### Serializer.XmlAttributes.in

`def (const self, const qualifiedName)`

Returns `true` if the list contains an attribute with the given
`qualifiedName`; otherwise returns `false`.

`def (const self)`

Returns an `iterator` on each attribute of the list.

### Serializer.XmlAttributes.indexOf

`def (const self, const qualifiedName)`

Returns the index position of the first attribute with the given
`qualifiedName`. Returns `none` if no element matched.

### Serializer.XmlAttributes.indexOfNS

`def (const self, const namespaceUri, const localName)`

Returns the index position of the first attribute with the givens
`namespaceUri` and `localName`. Returns `none` if no element matched.

### Serializer.XmlAttributes.insert

`def (self, index, qualifiedName, value)`

Creates a new attribute with the given `qualifiedName` and `value` at
the given `index`.

### Serializer.XmlAttributes.insertNS

`def (self, index, namespaceUri, qualifiedName, value)`

Creates a new attribute with the given `namespaceUri`, `qualifiedName`
and `value` at the given `index`.

### Serializer.XmlAttributes.isEmpty

`def (const self)`

Returns `true` if the list is empty; otherwise returns `false`.

### Serializer.XmlAttributes.remove

`def (self, const qualifiedName)`

Removes the first attribute with the given `qualifiedName`.

### Serializer.XmlAttributes.removeNS

`def (self, const namespaceUri, const localName)`

Removes the first attribute with the givens `namespaceUri` and
`localName`.

### Serializer.XmlAttributes.size

`def (const self)`

Returns the number of attributes in the list.

### Serializer.XmlAttributes.toString

`def (const self)`

Returns the string representation of the attribute list.

### Serializer.XmlAttributes.value

`def (const self, const qualifiedName)`

Returns the value of the first attribute with the given `qualifiedName`.
Returns `none` if no element matched.

### Serializer.XmlAttributes.valueNS

`def (const self, const namespaceUri, const localName)`

Returns the value of the first attribute with the givens `namespaceUri`
and `localName`. Returns `none` if no element matched.

### Serializer.XmlStream.<<

`def (self, data)`

Writes the content of `data` to the stream using the [write](#SerializerXmlStreamwrite)
function, then returns a reference to the stream.

### Serializer.XmlStream.ReadElementTextBehavior.ErrorOnUnexpectedElement

`0`

The children elements makes the stream raises an instance of
[Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument).

### Serializer.XmlStream.ReadElementTextBehavior.IncludeChildElements

`1`

The children elements are included in the element text.

### Serializer.XmlStream.ReadElementTextBehavior.SkipChildElements

`2`

The children elements are ignored.

### Serializer.XmlStream.Reader.Attribute.prefix

`''`

### Serializer.XmlStream.Reader.Attribute.qualifiedName

`''`

### Serializer.XmlStream.Reader.Attribute.value

`''`

### Serializer.XmlStream.Reader.NamespaceDeclaration.prefix

`''`

### Serializer.XmlStream.Reader.NamespaceDeclaration.uri

`''`

### Serializer.XmlStream.Reader.State.ReadAttributeName

`15`

Reading a tag attribute name (`<... ...`)

### Serializer.XmlStream.Reader.State.ReadAttributeValue

`16`

Reading a tag attribute value (`<... ...="..."`)

### Serializer.XmlStream.Reader.State.ReadCDataOpen

`4`

Reading a CDATA open token (`<![CDATA[`)

### Serializer.XmlStream.Reader.State.ReadCDataValue

`5`

Reading the content of a CDATA (`<![CDATA[...]]>`)

### Serializer.XmlStream.Reader.State.ReadCharacters

`3`

Reading character inside a markup (`<tag>...</tag>`)

### Serializer.XmlStream.Reader.State.ReadComment

`2`

Reading a comment (`<!-- ... -->`)

### Serializer.XmlStream.Reader.State.ReadDtdOpen

`6`

Reading a DTD open token (`<!DOCTYPE`)

### Serializer.XmlStream.Reader.State.ReadDtdValue

`7`

Reading the content of a DTD (`<!DOCTYPE ... [ ... ]>`)

### Serializer.XmlStream.Reader.State.ReadNext

`0`

Waiting for a new element

### Serializer.XmlStream.Reader.State.ReadOpen

`1`

Reading an opening token (`<`)

### Serializer.XmlStream.Reader.State.ReadProcessingInstructionAttributeName

`10`

Reading a processing instruction attribute name (`<?... ...`)

### Serializer.XmlStream.Reader.State.ReadProcessingInstructionAttributeValue

`11`

Reading a processing instruction attribute value (`<?... ...="..."`)

### Serializer.XmlStream.Reader.State.ReadProcessingInstructionTagEnd

`8`

Reading a processing instruction close token (`?>`)

### Serializer.XmlStream.Reader.State.ReadProcessingInstructionTagName

`9`

Reading a processing instruction tag name (`<?...`)

### Serializer.XmlStream.Reader.State.ReadTagEnd

`12`

Reading a tag close token (`</...>`)

### Serializer.XmlStream.Reader.State.ReadTagEndEmpty

`13`

Reading an empty tag close token (`<.../>`)

### Serializer.XmlStream.Reader.State.ReadTagName

`14`

Reading a tag name (`<...`)

### Serializer.XmlStream.Reader.Tag.namespaceIndex

`none`

### Serializer.XmlStream.Reader.Tag.namespaceUri

`''`

### Serializer.XmlStream.Reader.Tag.qualifiedName

`''`

### Serializer.XmlStream.Reader.attributes

`null`

### Serializer.XmlStream.Reader.eatWhiteSpace

`def (self, c)`

Returns the next non white space character.

### Serializer.XmlStream.Reader.elements

`[]`

### Serializer.XmlStream.Reader.encoding

`'UTF-8'`

### Serializer.XmlStream.Reader.handleEndElement

`def (self, isEmptyTag)`

Handles a end element token.

### Serializer.XmlStream.Reader.handleStartElement

`def (self)`

Handles a start element token.

### Serializer.XmlStream.Reader.handleXmlAttribute

`def (self, qualifiedName, value)`

Handles an XML attribute.

### Serializer.XmlStream.Reader.hasCheckedStartDocument

`false`

### Serializer.XmlStream.Reader.internalAttributes

`[]`

### Serializer.XmlStream.Reader.namespaceForPrefix

`def (self, prefix)`

Returns the namespace URI for the given `prefix`.

### Serializer.XmlStream.Reader.namespaceUri

`''`

### Serializer.XmlStream.Reader.namespaces

`[]`

### Serializer.XmlStream.Reader.new

`def (self, stream)`

Creates a new parser on the stream given by `stream`.

### Serializer.XmlStream.Reader.parse

`def (self)`

Reads the XML document and parses it until the next token. Returns `true`
if the parsing is completed successfully; otherwise returns `false`,
indicating that an event has not been correctly handled by the handler.

An instance of [Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument) is raised
on error.

### Serializer.XmlStream.Reader.parseAttributeValue

`def (self)`

Returns the content of the next attribute value of the stream.

An instance of [Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument) is raised
on error.

### Serializer.XmlStream.Reader.parseEscapeSequence

`def (self, c)`

Returns the value corresponding to the next escape sequence of the
stream.

An instance of [Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument) is raised
on error.

### Serializer.XmlStream.Reader.qualifiedName

`''`

### Serializer.XmlStream.Reader.resolveNamespaces

`def (self)`

Resolve all namespaces for the current element

### Serializer.XmlStream.Reader.standalone

`false`

### Serializer.XmlStream.Reader.state

`null`

### Serializer.XmlStream.Reader.stream

`null`

Internal stream object.

### Serializer.XmlStream.Reader.text

`''`

### Serializer.XmlStream.Reader.tokenString

`''`

### Serializer.XmlStream.Reader.type

`null`

### Serializer.XmlStream.Reader.version

`'1.0'`

### Serializer.XmlStream.TokenType.CDATA

`8`

### Serializer.XmlStream.TokenType.Characters

`6`

### Serializer.XmlStream.TokenType.Comment

`7`

### Serializer.XmlStream.TokenType.DTD

`9`

### Serializer.XmlStream.TokenType.EndDocument

`3`

### Serializer.XmlStream.TokenType.EndElement

`5`

### Serializer.XmlStream.TokenType.Invalid

`0`

### Serializer.XmlStream.TokenType.ProcessingInstruction

`1`

### Serializer.XmlStream.TokenType.StartDocument

`2`

### Serializer.XmlStream.TokenType.StartElement

`4`

### Serializer.XmlStream.Writer.autoClose

`false`

Internal automatic closing state.

### Serializer.XmlStream.Writer.elements

`[]`

Internal element stack.

### Serializer.XmlStream.Writer.indentationLevel

`0`

Internal current indentation level.

### Serializer.XmlStream.Writer.indented

`false`

Internal indentation format state.

### Serializer.XmlStream.Writer.new

`def (self, stream)`

Creates a new writer on the stream given by `stream`.

### Serializer.XmlStream.Writer.onCData

`def (self, content)`

Writes a CDATA section to the output stream. Returns `true`
to continue input stream parsing.

### Serializer.XmlStream.Writer.onCharacters

`def (self, content)`

Writes a character section to the output stream. Returns `true`
to continue input stream parsing.

### Serializer.XmlStream.Writer.onComment

`def (self, content)`

Writes a comment section to the output stream. Returns `true`
to continue input stream parsing.

### Serializer.XmlStream.Writer.onDtd

`def (self, content)`

Writes a DTD section to the output stream. Returns `true`
to continue input stream parsing.

### Serializer.XmlStream.Writer.onEndDocument

`def (self)`

Ends the data writing to the output stream. Returns `true` to continue
input stream parsing.

### Serializer.XmlStream.Writer.onEndElement

`def (self, namespaceUri, localName, qualifiedName)`

Writes a closing element to the output stream. If the element tag
name does not match the previously opened element, the function
returns `false` to interrupt the parsing; otherwise returns `true`.

`def (self)`

Writes a closing element to the output stream matching the last opened
element.  If no element is open, the function returns `false` to
interrupt the parsing; otherwise returns `true`.

### Serializer.XmlStream.Writer.onProcessingInstruction

`def (self, localName, attributes)`

Writes a processing instruction to the output stream. Returns `true`
to continue input stream parsing.

### Serializer.XmlStream.Writer.onStartDocument

`def (self)`

Begins the data writing to the output stream. Returns `true` to
continue input stream parsing.

### Serializer.XmlStream.Writer.onStartElement

`def (self, namespaceUri, localName, qualifiedName, attributes)`

Writes an opening element to the output stream. Returns `true` to
continue input stream parsing.

### Serializer.XmlStream.Writer.openElement

`false`

Internal element state.

### Serializer.XmlStream.Writer.stream

`null`

Internal stream object.

### Serializer.XmlStream.escapeString

`def (str)`

Returns the content of `str` with special characters escaped to be
inserted in an XML document.

### Serializer.XmlStream.getAttributes

`def (const self)`

Returns current element's attributs as instances of [Serializer.XmlAttributes](serializer.xml-stream#SerializerXmlAttributes).

### Serializer.XmlStream.getDocumentEncoding

`def (const self)`

Returns the name of the encoding used by the document.

### Serializer.XmlStream.getDocumentVersion

`def (const self)`

Returns the version of the XML standard used by the document.

### Serializer.XmlStream.getLocalName

`def (const self)`

Returns the name of the current element.

### Serializer.XmlStream.getNamespaceUri

`def (const self)`

Returns the namespace URI of the current element.

### Serializer.XmlStream.getPrefix

`def (const self)`

Returns the prefix (namespace) of the current element.

### Serializer.XmlStream.getProcessingInstructionData

`def (const self)`

Returns the current processing instruction's data as instances of [Serializer.XmlAttributes](serializer.xml-stream#SerializerXmlAttributes).

### Serializer.XmlStream.getProcessingInstructionTarget

`def (const self)`

Returns the current processing instructions's target.

### Serializer.XmlStream.getQualifiedName

`def (const self)`

Returns the qualified name of the current element (prefix + name).

### Serializer.XmlStream.getText

`def (const self)`

Returns the current texte.

### Serializer.XmlStream.getTokenString

`def (const self)`

Returns the last read token's text as a string.

### Serializer.XmlStream.getTokenType

`def (const self)`

Returns the last read token's type as a value of [Serializer.XmlSaxStream.TokenType](Serializer.XmlSaxStream.TokenType).

### Serializer.XmlStream.isAutoClosing

`def (const self)`

Returns `true` if the stream automatically close the markups when writing;
otherwise returns `false`.

### Serializer.XmlStream.isCDATA

`def (const self)`

Returns `true`if the last read token's type is
[Serializer.XmlStream.TokenType.CDATA](serializer.xml-stream#SerializerXmlStreamTokenTypeCDATA); otherwise returns `false`.

### Serializer.XmlStream.isCharacters

`def (const self)`

Returns `true`if the last read token's type is
[Serializer.XmlStream.TokenType.Characters](serializer.xml-stream#SerializerXmlStreamTokenTypeCharacters); otherwise returns `false`.

### Serializer.XmlStream.isComment

`def (const self)`

Returns `true`if the last read token's type is
[Serializer.XmlStream.TokenType.Comment](serializer.xml-stream#SerializerXmlStreamTokenTypeComment); otherwise returns `false`.

### Serializer.XmlStream.isDTD

`def (const self)`

Returns `true`if the last read token's type is
[Serializer.XmlStream.TokenType.DTD](serializer.xml-stream#SerializerXmlStreamTokenTypeDTD); otherwise returns `false`.

### Serializer.XmlStream.isEndDocument

`def (const self)`

Returns `true`if the last read token's type is
[Serializer.XmlStream.TokenType.EndDocument](serializer.xml-stream#SerializerXmlStreamTokenTypeEndDocument); otherwise returns `false`.

### Serializer.XmlStream.isEndElement

`def (const self)`

Returns `true`if the last read token's type is
[Serializer.XmlStream.TokenType.EndElement](serializer.xml-stream#SerializerXmlStreamTokenTypeEndElement); otherwise returns `false`.

### Serializer.XmlStream.isIndented

`def (const self)`

Returns `true` if the stream indent the XML when writing; otherwise
returns `false`.

### Serializer.XmlStream.isProcessingInstruction

`def (const self)`

Returns `true`if the last read token's type is
[Serializer.XmlStream.TokenType.ProcessingInstruction](serializer.xml-stream#SerializerXmlStreamTokenTypeProcessingInstruction); otherwise returns
`false`.

### Serializer.XmlStream.isStandaloneDocument

`def (const self)`

Returns `true` if the standalone attribute of the document is set;
otherwise returns `false`.

### Serializer.XmlStream.isStartDocument

`def (const self)`

Returns `true`if the last read token's type is
[Serializer.XmlStream.TokenType.StartDocument](serializer.xml-stream#SerializerXmlStreamTokenTypeStartDocument); otherwise returns `false`.

### Serializer.XmlStream.isStartElement

`def (const self)`

Returns `true`if the last read token's type is
[Serializer.XmlStream.TokenType.StartElement](serializer.xml-stream#SerializerXmlStreamTokenTypeStartElement); otherwise returns `false`.

### Serializer.XmlStream.new

`def (self, stream)`

Creates a new stream for reading and writing data using `stream`.

### Serializer.XmlStream.read

`def (self)`

Reads the next token of the stream and returns its type. The stream
context is the updated with the token informations.

### Serializer.XmlStream.readElementText

`def (self, behavior = Serializer.XmlStream.ReadElementTextBehavior.ErrorOnUnexpectedElement)`

Returns the whole text contained in the current element. The `behavior`
must be a value from [ReadElementTextBehavior](#SerializerXmlStreamReadElementTextBehavior) that describe the
behavior of this method when a child element is encountered. If the stream
is not on an [Serializer.XmlStream.TokenType.StartElement](serializer.xml-stream#SerializerXmlStreamTokenTypeStartElement) token, `none` is
returned.

### Serializer.XmlStream.readStartElement

`def (self)`

Reads the stream until the next [Serializer.XmlStream.TokenType.StartElement](serializer.xml-stream#SerializerXmlStreamTokenTypeStartElement)
token. Returns `true` if a token was found; otherwise returns `false`.

### Serializer.XmlStream.reader

`null`

Internal reader context.

### Serializer.XmlStream.setAutoClosing

`def (self, enabled)`

Enables the automatic closing of the markups written to the stream. If
`enabled` is `true`, the markups will be automatically closed; otherwise
the unclosed markups will be kept to be closed later.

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

### Serializer.XmlStream.setIndented

`def (self, enabled)`

Enables the indentation of the XML written to the stream. If `indented`
is `true`, the XML will be indented; otherwise the XML will be compact.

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

### Serializer.XmlStream.skipCurrentElement

`def (self)`

Reads the stream until the end of the current element.

### Serializer.XmlStream.toLocalName

`def (qualifiedName)`

Returns the local name corresponding to the given `qualifiedName`.

### Serializer.XmlStream.write

`def (self, data)`

Writes the XML described by `data` to the stream. The XML will be adapted
to match the configuration sets by [setIndented](#SerializerXmlStreamsetIndented) and
[setAutoClosing](#SerializerXmlStreamsetAutoClosing). Returns `true` if all the data have been correctly
written; otherwise returns `false`.  If the content of the `data` is not a
valid XML, an instance of [Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument) is
raised.

### Serializer.XmlStream.writeCData

`def (self, content)`

Writes a CDATA section to the output stream. Returns `true` on
success; otherwise returns `false`.

### Serializer.XmlStream.writeCharacters

`def (self, content)`

Writes a character section to the output stream. Returns `true` on
success; otherwise returns `false`.

### Serializer.XmlStream.writeComment

`def (self, content)`

Writes a comment section to the output stream. Returns `true` on
success; otherwise returns `false`.

### Serializer.XmlStream.writeDtd

`def (self, content)`

Writes a DTD section to the output stream. Returns `true` on
success; otherwise returns `false`.

### Serializer.XmlStream.writeEmptyElement

`def (self, qualifiedName, attributes = Serializer.XmlAttributes ())`

Writes an opening element to the output stream. Returns `true` on
success; otherwise returns `false`.

### Serializer.XmlStream.writeEmptyElementNS

`def (self, namespaceUri, localName, qualifiedName, attributes = Serializer.XmlAttributes ())`

Writes an opening element to the output stream. Returns `true` on
success; otherwise returns `false`.

### Serializer.XmlStream.writeEndDocument

`def (self)`

Ends the data writing to the output stream. Returns `true` on
success; otherwise returns `false`.

### Serializer.XmlStream.writeEndElement

`def (self, qualifiedName)`

Writes a closing element to the output stream. If the element tag
name does not match the previously opened element, the function
returns `false`; otherwise returns `true`.

`def (self)`

Writes a closing element to the output stream.

### Serializer.XmlStream.writeEndElementNS

`def (self, namespaceUri, localName, qualifiedName)`

Writes a closing element to the output stream. If the element tag
name does not match the previously opened element, the function
returns `false`; otherwise returns `true`.

### Serializer.XmlStream.writeProcessingInstruction

`def (self, localName, attributes)`

Writes a processing instruction to the output stream. Returns `true` on
success; otherwise returns `false`.

### Serializer.XmlStream.writeStartDocument

`def (self)`

Begins the data writing to the output stream. Returns `true` on
success; otherwise returns `false`.

### Serializer.XmlStream.writeStartElement

`def (self, qualifiedName, attributes = Serializer.XmlAttributes ())`

Writes an opening element to the output stream. Returns `true` on
success; otherwise returns `false`.

### Serializer.XmlStream.writeStartElementNS

`def (self, namespaceUri, localName, qualifiedName, attributes = Serializer.XmlAttributes ())`

Writes an opening element to the output stream. Returns `true` on
success; otherwise returns `false`.

### Serializer.XmlStream.writer

`null`

Internal writer context.

