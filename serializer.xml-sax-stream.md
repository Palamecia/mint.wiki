# Module `serializer.xml-sax-stream`

## Description

`load serializer.xml-sax-stream`

This module provides the [Serializer.XmlSaxStream](serializer.xml-sax-stream#SerializerXmlSaxStream) class which allow to read
and write XML documents with a SAX algorithm.

## Packages

* [[Serializer|Package Serializer]]

## Classes

### Serializer.XmlSaxHandle

This class provides an interface to handle [Serializer.XmlSaxStream](serializer.xml-sax-stream#SerializerXmlSaxStream) events.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
|  | [onCData](#SerializerXmlSaxHandleonCData) | The reader calls this function when it has parsed a chunk of character data i... |
|  | [onCharacters](#SerializerXmlSaxHandleonCharacters) | The reader calls this function when it has parsed a chunk of normal character ... |
|  | [onComment](#SerializerXmlSaxHandleonComment) | The reader calls this function when it has parsed a comment. The comment cont... |
|  | [onDtd](#SerializerXmlSaxHandleonDtd) | The reader calls this function when it has parsed a chunk of character data i... |
|  | [onEndDocument](#SerializerXmlSaxHandleonEndDocument) | The reader calls this function after it has finished parsing. It is called ju... |
|  | [onEndElement](#SerializerXmlSaxHandleonEndElement) | The reader calls this function when it has parsed an end element tag with the... |
|  | [onProcessingInstruction](#SerializerXmlSaxHandleonProcessingInstruction) | The reader calls this function when it has parsed a processing instruction. T... |
|  | [onStartDocument](#SerializerXmlSaxHandleonStartDocument) | The reader calls this function when it starts parsing the document. The reade... |
|  | [onStartElement](#SerializerXmlSaxHandleonStartElement) | The reader calls this function when it has parsed a start element tag. The ta... |


### Serializer.XmlSaxStream

This class class provides a way to read and write XML documents using a SAX
algorithm.

#### Inherits

* [Serializer.XmlStream](serializer.xml-stream#SerializerXmlStream)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [getHandle](#SerializerXmlSaxStreamgetHandle) | Returns the handle used to handle XML content.  |
| `override` `const`  | [read](#SerializerXmlSaxStreamread) | Reads the next document of the stream and reports each encountered event to t... |
| `const`  | [setHandle](#SerializerXmlSaxStreamsetHandle) | Sets the handle used to handle XML content.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [handle](#SerializerXmlSaxStreamhandle) | Internal read handle.  |



## Descriptions

### Serializer.XmlSaxHandle.onCData

`def (self, content)`

The reader calls this function when it has parsed a chunk of character data
inside a CDATA section. The character data is given through the `content`
parameter. The default implementation calls [onCharacters](#SerializerXmlSaxHandleonCharacters).

If this function returns `false` the reader stops parsing and report an
unfinished parsing.

### Serializer.XmlSaxHandle.onCharacters

`def (self, content)`

The reader calls this function when it has parsed a chunk of normal character
data. The character data is given through the `content` parameter.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.

### Serializer.XmlSaxHandle.onComment

`def (self, content)`

The reader calls this function when it has parsed a comment. The comment
content is given through the `content` parameter.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.

### Serializer.XmlSaxHandle.onDtd

`def (self, content)`

The reader calls this function when it has parsed a chunk of character data
inside a DTD section. The character data is given through the `content`
parameter.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.

### Serializer.XmlSaxHandle.onEndDocument

`def (self)`

The reader calls this function after it has finished parsing. It is
called just once, and is the last handler function called. It is
called after the reader has read all input.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.

### Serializer.XmlSaxHandle.onEndElement

`def (self, namespaceUri, localName, qualifiedName)`

The reader calls this function when it has parsed an end element tag with
the name `localName`.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.

### Serializer.XmlSaxHandle.onProcessingInstruction

`def (self, name, attributes)`

The reader calls this function when it has parsed a processing instruction.
The target name is given through the `name` parameter and the attributes
of the data are passed through the `attributes` parameter as an instance
of [Serializer.XmlAttributes](serializer.xml-stream#SerializerXmlAttributes).

If this function returns `false` the reader stops parsing and report an
unfinished parsing.

### Serializer.XmlSaxHandle.onStartDocument

`def (self)`

The reader calls this function when it starts parsing the document. The
reader calls this function just once.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.

### Serializer.XmlSaxHandle.onStartElement

`def (self, namespaceUri, localName, qualifiedName, attributes)`

The reader calls this function when it has parsed a start element tag.
The tag name is given through the `localName` parameter and the attributes
of the tag are passed through the `attributes` parameter as an instance of
[Serializer.XmlAttributes](serializer.xml-stream#SerializerXmlAttributes).

There is a corresponding [onEndElement](#SerializerXmlSaxHandleonEndElement) call when the corresponding
end element tag is read. The [onStartElement](#SerializerXmlSaxHandleonStartElement) and [onEndElement](#SerializerXmlSaxHandleonEndElement)
calls are always nested correctly. Empty element tags (e.g. `<.../>`)
cause a [onStartElement](#SerializerXmlSaxHandleonStartElement) call to be immediately followed by an
[onEndElement](#SerializerXmlSaxHandleonEndElement) call.

If this function returns `false` the reader stops parsing and report an
unfinished parsing.

### Serializer.XmlSaxStream.getHandle

`def (const self)`

Returns the handle used to handle XML content.

### Serializer.XmlSaxStream.handle

`none`

Internal read handle.

### Serializer.XmlSaxStream.read

`def (self)`

Reads the next document of the stream and reports each encountered event
to the handle.

Returns `true` if the whole document has been processed, i.e. if the
handle returned `true` for every event up to the end of the document.
Returns `false` if the handle stopped the parsing by returning `false`,
if the stream ended before the end of the document, or if no handle is
set.

If the content of the stream is not a valid XML, an instance of
[Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument) is raised.

### Serializer.XmlSaxStream.setHandle

`def (self, handle)`

Sets the handle used to handle XML content.

