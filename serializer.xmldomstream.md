# Module

`load serializer.xmldomstream`



# Classes

## XmlDomCData



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [content](#XmlDomCDatacontent) |  |
| `+`  | [getContent](#XmlDomCDatagetContent) |  |
| `+`  | [new](#XmlDomCDatanew) |  |
| `+`  | [setContent](#XmlDomCDatasetContent) |  |
| `+`  | [toString](#XmlDomCDatatoString) |  |

## XmlDomComment



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [content](#XmlDomCommentcontent) |  |
| `+`  | [getContent](#XmlDomCommentgetContent) |  |
| `+`  | [new](#XmlDomCommentnew) |  |
| `+`  | [setContent](#XmlDomCommentsetContent) |  |
| `+`  | [toString](#XmlDomCommenttoString) |  |

## XmlDomDocument



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [append](#XmlDomDocumentappend) |  |
| `-`  | [children](#XmlDomDocumentchildren) |  |
| `+`  | [findChildren](#XmlDomDocumentfindChildren) |  |
| `+`  | [findFirstChild](#XmlDomDocumentfindFirstChild) |  |
| `+`  | [in](#XmlDomDocumentin) |  |
| `+`  | [insert](#XmlDomDocumentinsert) |  |
| `+`  | [isEmpty](#XmlDomDocumentisEmpty) |  |
| `+`  | [remove](#XmlDomDocumentremove) |  |
| `+`  | [size](#XmlDomDocumentsize) |  |
| `+`  | [toString](#XmlDomDocumenttoString) |  |

## XmlDomDtd



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [content](#XmlDomDtdcontent) |  |
| `+`  | [new](#XmlDomDtdnew) |  |
| `+`  | [toString](#XmlDomDtdtoString) |  |

## XmlDomElement



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [!=](#XmlDomElement-1) |  |
| `+`  | [==](#XmlDomElement-2) |  |
| `+`  | [append](#XmlDomElementappend) |  |
| `-`  | [attributes](#XmlDomElementattributes) |  |
| `-`  | [attributesToString](#XmlDomElementattributesToString) |  |
| `-`  | [children](#XmlDomElementchildren) |  |
| `+`  | [clearAttributes](#XmlDomElementclearAttributes) |  |
| `+`  | [findChildren](#XmlDomElementfindChildren) |  |
| `+`  | [findFirstChild](#XmlDomElementfindFirstChild) |  |
| `+`  | [getAttribute](#XmlDomElementgetAttribute) |  |
| `+`  | [getAttributes](#XmlDomElementgetAttributes) |  |
| `+`  | [getName](#XmlDomElementgetName) |  |
| `+`  | [hasAttribute](#XmlDomElementhasAttribute) |  |
| `+`  | [in](#XmlDomElementin) |  |
| `+`  | [insert](#XmlDomElementinsert) |  |
| `+`  | [isEmpty](#XmlDomElementisEmpty) |  |
| `-`  | [name](#XmlDomElementname) |  |
| `+`  | [new](#XmlDomElementnew) |  |
| `+`  | [remove](#XmlDomElementremove) |  |
| `+`  | [removeAttribute](#XmlDomElementremoveAttribute) |  |
| `+`  | [setAttribute](#XmlDomElementsetAttribute) |  |
| `+`  | [setName](#XmlDomElementsetName) |  |
| `+`  | [size](#XmlDomElementsize) |  |
| `+`  | [toString](#XmlDomElementtoString) |  |

## XmlDomProcessingInstruction



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [attributes](#XmlDomProcessingInstructionattributes) |  |
| `-`  | [attributesToString](#XmlDomProcessingInstructionattributesToString) |  |
| `+`  | [clearAttributes](#XmlDomProcessingInstructionclearAttributes) |  |
| `+`  | [getAttribute](#XmlDomProcessingInstructiongetAttribute) |  |
| `+`  | [getAttributes](#XmlDomProcessingInstructiongetAttributes) |  |
| `+`  | [getName](#XmlDomProcessingInstructiongetName) |  |
| `+`  | [hasAttribute](#XmlDomProcessingInstructionhasAttribute) |  |
| `-`  | [name](#XmlDomProcessingInstructionname) |  |
| `+`  | [new](#XmlDomProcessingInstructionnew) |  |
| `+`  | [removeAttribute](#XmlDomProcessingInstructionremoveAttribute) |  |
| `+`  | [setAttribute](#XmlDomProcessingInstructionsetAttribute) |  |
| `+`  | [setName](#XmlDomProcessingInstructionsetName) |  |
| `+`  | [toString](#XmlDomProcessingInstructiontoString) |  |

## XmlDomStream



### Inherits

* [[XmlSaxStream|serializer.xmlsaxstream#XmlSaxStream]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-` `class` | [Context](#XmlDomStreamContext) |  |
| `-` `class` | [SaxToDomHandle](#XmlDomStreamSaxToDomHandle) |  |
| `-`  | [context](#XmlDomStreamcontext) |  |
| `-`  | [getHandle](#XmlDomStreamgetHandle) |  |
| `+`  | [new](#XmlDomStreamnew) |  |
| `+`  | [read](#XmlDomStreamread) |  |
| `-`  | [setHandle](#XmlDomStreamsetHandle) |  |

## XmlDomStream.Context



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [document](#XmlDomStreamContextdocument) |  |
| `+`  | [elements](#XmlDomStreamContextelements) |  |
| `+`  | [popElement](#XmlDomStreamContextpopElement) |  |
| `+`  | [pushElement](#XmlDomStreamContextpushElement) |  |
| `+`  | [topElement](#XmlDomStreamContexttopElement) |  |

## XmlDomStream.SaxToDomHandle



### Inherits

* [[XmlSaxHandle|serializer.xmlsaxstream#XmlSaxHandle]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [cdata](#XmlDomStreamSaxToDomHandlecdata) |  |
| `+`  | [characters](#XmlDomStreamSaxToDomHandlecharacters) |  |
| `+`  | [comment](#XmlDomStreamSaxToDomHandlecomment) |  |
| `-`  | [context](#XmlDomStreamSaxToDomHandlecontext) |  |
| `+`  | [dtd](#XmlDomStreamSaxToDomHandledtd) |  |
| `+`  | [endDocument](#XmlDomStreamSaxToDomHandleendDocument) |  |
| `+`  | [endElement](#XmlDomStreamSaxToDomHandleendElement) |  |
| `+`  | [new](#XmlDomStreamSaxToDomHandlenew) |  |
| `+`  | [processingInstruction](#XmlDomStreamSaxToDomHandleprocessingInstruction) |  |
| `+`  | [startDocument](#XmlDomStreamSaxToDomHandlestartDocument) |  |
| `+`  | [startElement](#XmlDomStreamSaxToDomHandlestartElement) |  |

## XmlDomText



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [content](#XmlDomTextcontent) |  |
| `+`  | [getContent](#XmlDomTextgetContent) |  |
| `+`  | [new](#XmlDomTextnew) |  |
| `+`  | [setContent](#XmlDomTextsetContent) |  |
| `+`  | [toString](#XmlDomTexttoString) |  |


# Descriptions

## XmlDomCData.content

`''`



## XmlDomCData.getContent

`def (self)`



## XmlDomCData.new

`def (self, content)`



## XmlDomCData.setContent

`def (self, content)`



## XmlDomCData.toString

`def (self)`



## XmlDomComment.content

`''`



## XmlDomComment.getContent

`def (self)`



## XmlDomComment.new

`def (self, content)`



## XmlDomComment.setContent

`def (self, content)`



## XmlDomComment.toString

`def (self)`



## XmlDomDocument.append

`def (self, node)`



## XmlDomDocument.children

`[]`



## XmlDomDocument.findChildren

`def (self, name)`



## XmlDomDocument.findFirstChild

`def (self, name)`



## XmlDomDocument.in

`def (self, node)`



`def (self)`



## XmlDomDocument.insert

`def (self, index, node)`



## XmlDomDocument.isEmpty

`def (self)`



## XmlDomDocument.remove

`def (self, node)`



## XmlDomDocument.size

`def (self)`



## XmlDomDocument.toString

`def (self)`



## XmlDomDtd.content

`''`



## XmlDomDtd.new

`def (self, content)`



## XmlDomDtd.toString

`def (self)`



## XmlDomElement.!=

`def (self, other)`



## XmlDomElement.==

`def (self, other)`



## XmlDomElement.append

`def (self, node)`



## XmlDomElement.attributes

`{}`



## XmlDomElement.attributesToString

`def (self)`



## XmlDomElement.children

`[]`



## XmlDomElement.clearAttributes

`def (self)`



## XmlDomElement.findChildren

`def (self, name)`



## XmlDomElement.findFirstChild

`def (self, name)`



## XmlDomElement.getAttribute

`def (self, name)`



## XmlDomElement.getAttributes

`def (self)`



## XmlDomElement.getName

`def (self)`



## XmlDomElement.hasAttribute

`def (self, name)`



## XmlDomElement.in

`def (self, node)`



`def (self)`



## XmlDomElement.insert

`def (self, index, node)`



## XmlDomElement.isEmpty

`def (self)`



## XmlDomElement.name

`''`



## XmlDomElement.new

`def (self, name, attributes = {})`



## XmlDomElement.remove

`def (self, node)`



## XmlDomElement.removeAttribute

`def (self, name)`



## XmlDomElement.setAttribute

`def (self, name, value)`



## XmlDomElement.setName

`def (self, name)`



## XmlDomElement.size

`def (self)`



## XmlDomElement.toString

`def (self)`



## XmlDomProcessingInstruction.attributes

`{}`



## XmlDomProcessingInstruction.attributesToString

`def (self)`



## XmlDomProcessingInstruction.clearAttributes

`def (self)`



## XmlDomProcessingInstruction.getAttribute

`def (self, name)`



## XmlDomProcessingInstruction.getAttributes

`def (self)`



## XmlDomProcessingInstruction.getName

`def (self)`



## XmlDomProcessingInstruction.hasAttribute

`def (self, name)`



## XmlDomProcessingInstruction.name

`''`



## XmlDomProcessingInstruction.new

`def (self, name, attributes)`



## XmlDomProcessingInstruction.removeAttribute

`def (self, name)`



## XmlDomProcessingInstruction.setAttribute

`def (self, name, value)`



## XmlDomProcessingInstruction.setName

`def (self, name)`



## XmlDomProcessingInstruction.toString

`def (self)`



## XmlDomStream.Context.document

`none`



## XmlDomStream.Context.elements

`[]`



## XmlDomStream.Context.popElement

`def (self)`



## XmlDomStream.Context.pushElement

`def (self, element)`



## XmlDomStream.Context.topElement

`def (self)`



## XmlDomStream.SaxToDomHandle.cdata

`def (self, content)`



## XmlDomStream.SaxToDomHandle.characters

`def (self, content)`



## XmlDomStream.SaxToDomHandle.comment

`def (self, content)`



## XmlDomStream.SaxToDomHandle.context

`null`



## XmlDomStream.SaxToDomHandle.dtd

`def (self, content)`



## XmlDomStream.SaxToDomHandle.endDocument

`def (self)`



## XmlDomStream.SaxToDomHandle.endElement

`def (self, name)`



## XmlDomStream.SaxToDomHandle.new

`def (self, context)`



## XmlDomStream.SaxToDomHandle.processingInstruction

`def (self, name, attributes)`



## XmlDomStream.SaxToDomHandle.startDocument

`def (self)`



## XmlDomStream.SaxToDomHandle.startElement

`def (self, name, attributes)`



## XmlDomStream.context

`null`



## XmlDomStream.getHandle

`def (self)`



## XmlDomStream.new

`def (self, stream)`



## XmlDomStream.read

`def (self)`



## XmlDomStream.setHandle

`def (self, handle)`



## XmlDomText.content

`''`



## XmlDomText.getContent

`def (self)`



## XmlDomText.new

`def (self, content)`



## XmlDomText.setContent

`def (self, content)`



## XmlDomText.toString

`def (self)`



