# Module

`load serializer.xmldomstream`


This module provides the [[XmlDomStream|serializer.xmldomstream#XmlDomStream]] class which allow to read and write XML
documents with a DOM algorithm.


# Classes

## XmlDomCData


This class represents an XML CDATA section.

CDATA sections are used to escape blocks of text containing characters that
would otherwise be regarded as markup. The only delimiter that is recognized
in a CDATA section is the `]]>` string that terminates the CDATA section.

CDATA sections cannot be nested. Their primary purpose is for including
material such as XML fragments, without needing to escape all the delimiters.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [!=](#XmlDomCData-1) | Returns `false` if `other` is the same node than `self` ; otherwise returns ... |
| `+` `const`  | [==](#XmlDomCData-2) | Returns `true` if `other` is the same node than `self` ; otherwise returns ``... |
| `-`  | [content](#XmlDomCDatacontent) | Internal content data. |
| `+` `const`  | [getContent](#XmlDomCDatagetContent) | Returns the content of the CDATA node.  |
| `+` `const`  | [new](#XmlDomCDatanew) | Creates a new CDATA node for the text given by `content` .  |
| `+` `const`  | [setContent](#XmlDomCDatasetContent) | Sets the content of the CDATA node.  |
| `+` `const`  | [toString](#XmlDomCDatatoString) | Returns the string representation of the CDATA node.  |

## XmlDomComment


This class represents comment data in the parsed XML document.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [!=](#XmlDomComment-1) | Returns `false` if `other` is the same node than `self` ; otherwise returns ... |
| `+` `const`  | [==](#XmlDomComment-2) | Returns `true` if `other` is the same node than `self` ; otherwise returns ``... |
| `-`  | [content](#XmlDomCommentcontent) | Internal content data. |
| `+` `const`  | [getContent](#XmlDomCommentgetContent) | Returns the content of the comment node.  |
| `+` `const`  | [new](#XmlDomCommentnew) | Creates a new comment node for the comment given by `content` .  |
| `+` `const`  | [setContent](#XmlDomCommentsetContent) | Sets the content of the comment node.  |
| `+` `const`  | [toString](#XmlDomCommenttoString) | Returns the string representation of the comment node.  |

## XmlDomDocument


This class represents the entire XML document. Conceptually, it is the root
of the document tree, and provides the primary access to the document's data.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [append](#XmlDomDocumentappend) | Appends `node` at the end of the document.  |
| `-`  | [children](#XmlDomDocumentchildren) | Internal child node list. |
| `+` `const`  | [clear](#XmlDomDocumentclear) | Resets the document.  |
| `+` `const`  | [doctypes](#XmlDomDocumentdoctypes) | Returns an iterator on each top level XmlDomDtd of the document.  |
| `+` `const`  | [elements](#XmlDomDocumentelements) | Returns an iterator on each top level XmlDomElement of the document.  |
| `+` `const`  | [findChildrenElements](#XmlDomDocumentfindChildrenElements) | Returns an iterator on each top level child XmlDomElement with a name that ma... |
| `+` `const`  | [findFirstChildElement](#XmlDomDocumentfindFirstChildElement) | Returns the first child XmlDomElement with a name that match `name` or `none`... |
| `+` `const`  | [in](#XmlDomDocumentin) | Returns `true` if the document contains `node` ; otherwise returns `false` .  |
| `+` `const`  | [indexOf](#XmlDomDocumentindexOf) | Returns the index of the node `node` if contained in the document; otherwise ... |
| `+` `const`  | [insert](#XmlDomDocumentinsert) | Inserts the node `node` at the index given by `index` . If `index` is negativ... |
| `+` `const`  | [isEmpty](#XmlDomDocumentisEmpty) | Returns `true` if the document is empty; otherwise returns `false` .  |
| `+` `const`  | [lastIndexOf](#XmlDomDocumentlastIndexOf) | Returns the index of the node `node` if contained in the document; otherwise ... |
| `+` `const`  | [processingInstructions](#XmlDomDocumentprocessingInstructions) | Returns an iterator on each top level XmlDomProcessingInstruction of the docu... |
| `+` `const`  | [remove](#XmlDomDocumentremove) | Removes `node` from the document.  |
| `+` `const`  | [size](#XmlDomDocumentsize) | Returns the number of top level nodes in the document.  |
| `+` `const`  | [toString](#XmlDomDocumenttoString) | Returns the string representation of the document.  |

## XmlDomDtd


This class is the representation of the DTD in the document tree.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [!=](#XmlDomDtd-1) | Returns `false` if `other` is the same node than `self` ; otherwise returns ... |
| `+` `const`  | [==](#XmlDomDtd-2) | Returns `true` if `other` is the same node than `self` ; otherwise returns ``... |
| `-`  | [content](#XmlDomDtdcontent) | Internal content data. |
| `+` `const`  | [new](#XmlDomDtdnew) | Creates a new DTD node for the text given by `content` .  |
| `+` `const`  | [toString](#XmlDomDtdtoString) | Returns the string representation of the DTD node.  |

## XmlDomElement


This class represents one element in the DOM tree. An element have a tag name
and zero or more attributes. It can also contains children nodes.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [!=](#XmlDomElement-1) | Returns `false` if `other` is the same node than `self` ; otherwise returns ... |
| `+` `const`  | [==](#XmlDomElement-2) | Returns `true` if `other` is the same node than `self` ; otherwise returns ``... |
| `+` `const`  | [append](#XmlDomElementappend) | Appends `node` at the end of the element.  |
| `-`  | [attributes](#XmlDomElementattributes) | Internal attributes list. |
| `-` `const`  | [attributesToString](#XmlDomElementattributesToString) | Returns the string representation of the attribute list of the element.  |
| `-`  | [children](#XmlDomElementchildren) | Internal child node list. |
| `+` `const`  | [clear](#XmlDomElementclear) | Resets the element.  |
| `+` `const`  | [clearAttributes](#XmlDomElementclearAttributes) | Resets the element attributes.  |
| `+` `const`  | [findChildrenElements](#XmlDomElementfindChildrenElements) | Returns an iterator on each direct child XmlDomElement with a name that match... |
| `+` `const`  | [findFirstChildElement](#XmlDomElementfindFirstChildElement) | Returns the first child XmlDomElement with a name that match `name` or `none`... |
| `+` `const`  | [getAttribute](#XmlDomElementgetAttribute) | Returns the attribute called `name` . If the attribute does not exist `defau`... |
| `+` `const`  | [getAttributes](#XmlDomElementgetAttributes) | Returns an hash containing each attributes of the element.  |
| `+` `const`  | [getName](#XmlDomElementgetName) | Returns the tag name of the element.  |
| `+` `const`  | [hasAttribute](#XmlDomElementhasAttribute) | Returns `true` if this element has an attribute called `name` ; otherwise ret... |
| `+` `const`  | [in](#XmlDomElementin) | Returns `true` if the element contains `node` ; otherwise returns `false` .  |
| `+` `const`  | [indexOf](#XmlDomElementindexOf) | Returns the index of the node `node` if contained in the element; otherwise r... |
| `+` `const`  | [insert](#XmlDomElementinsert) | Inserts the node `node` at the index given by `index` . If `index` is negativ... |
| `+` `const`  | [isEmpty](#XmlDomElementisEmpty) | Returns `true` if the element is empty; otherwise returns `false` .  |
| `+` `const`  | [lastIndexOf](#XmlDomElementlastIndexOf) | Returns the index of the node `node` if contained in the element; otherwise r... |
| `-`  | [name](#XmlDomElementname) | Internal tag name. |
| `+` `const`  | [new](#XmlDomElementnew) | Creates a new element with the given `name` tag name. If `attributes` is spec... |
| `+` `const`  | [remove](#XmlDomElementremove) | Removes `node` from the element.  |
| `+` `const`  | [removeAttribute](#XmlDomElementremoveAttribute) | Removes the attribute called `name` from this element.  |
| `+` `const`  | [setAttribute](#XmlDomElementsetAttribute) | Adds an attribute called `name` with value `value` . If an attribute with the... |
| `+` `const`  | [setName](#XmlDomElementsetName) | Sets the tag name of the element.  |
| `+` `const`  | [size](#XmlDomElementsize) | Returns the number of direct children nodes in the element.  |
| `+` `const`  | [toString](#XmlDomElementtoString) | Returns the string representation of the element.  |

## XmlDomProcessingInstruction


This class represents an XML processing instruction. A processing instruction
have a target name and one or more ettributes.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [!=](#XmlDomProcessingInstruction-1) | Returns `false` if `other` is the same node than `self` ; otherwise returns ... |
| `+` `const`  | [==](#XmlDomProcessingInstruction-2) | Returns `true` if `other` is the same node than `self` ; otherwise returns ``... |
| `-`  | [attributes](#XmlDomProcessingInstructionattributes) | Internal attributes list. |
| `-` `const`  | [attributesToString](#XmlDomProcessingInstructionattributesToString) | Returns the string representation of the attribute list of the processing ins... |
| `+` `const`  | [clearAttributes](#XmlDomProcessingInstructionclearAttributes) | Resets the processing instruction attributes.  |
| `+` `const`  | [getAttribute](#XmlDomProcessingInstructiongetAttribute) | Returns the attribute called `name` . If the attribute does not exist `defau`... |
| `+` `const`  | [getAttributes](#XmlDomProcessingInstructiongetAttributes) | Returns an hash containing each attributes of the processing instruction.  |
| `+` `const`  | [getName](#XmlDomProcessingInstructiongetName) | Returns the target name of the processing instruction.  |
| `+` `const`  | [hasAttribute](#XmlDomProcessingInstructionhasAttribute) | Returns `true` if this processing instruction has an attribute called `name` ... |
| `-`  | [name](#XmlDomProcessingInstructionname) | Internal target name. |
| `+` `const`  | [new](#XmlDomProcessingInstructionnew) | Creates a new processing instruction with the given `name` target name and ``... |
| `+` `const`  | [removeAttribute](#XmlDomProcessingInstructionremoveAttribute) | Removes the attribute called `name` from this processing instruction.  |
| `+` `const`  | [setAttribute](#XmlDomProcessingInstructionsetAttribute) | Adds an attribute called `name` with value `value` . If an attribute with the... |
| `+` `const`  | [setName](#XmlDomProcessingInstructionsetName) | Sets the target name of the processing instruction.  |
| `+` `const`  | [toString](#XmlDomProcessingInstructiontoString) | Returns the string representation of the processing instruction.  |

## XmlDomStream


This class class provides a way to read and write XML documents using a DOM
algorithm.


### Inherits

* [[XmlSaxStream|serializer.xmlsaxstream#XmlSaxStream]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-` `class` | [Context](#XmlDomStreamContext) | This class provides the parsing context of a XmlDomStream.  |
| `-` `class` | [SaxToDomHandle](#XmlDomStreamSaxToDomHandle) | This class provides a reader to convert events to XML node objects into a Xml... |
| `-`  | [context](#XmlDomStreamcontext) | Internal context object. |
| `-` `const`  | [getHandle](#XmlDomStreamgetHandle) | Returns the handle used to handle XML content.  |
| `+` `const`  | [new](#XmlDomStreamnew) | Creates a new stream for reading and writing data using `stream` .  |
| `+` `const`  | [read](#XmlDomStreamread) | Reads the content of the stream and return it as an instance of XmlDomDocumen... |
| `-` `const`  | [setHandle](#XmlDomStreamsetHandle) | Sets the handle used to handle XML content.  |

## XmlDomStream.Context


This class provides the parsing context of a [[XmlDomStream|serializer.xmldomstream#XmlDomStream]].


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [document](#XmlDomStreamContextdocument) | Current document node. |
| `+`  | [elements](#XmlDomStreamContextelements) | Current element stack. |
| `+` `const`  | [popElement](#XmlDomStreamContextpopElement) | Removes the top element from the stack and returns it. This function assumes ... |
| `+` `const`  | [pushElement](#XmlDomStreamContextpushElement) | Adds element `element` to the top of the stack.  |
| `+` `const`  | [topElement](#XmlDomStreamContexttopElement) | Returns the stack's top element. This function assumes that the stack is not ... |
| `+` `const`  | [topParent](#XmlDomStreamContexttopParent) | Returns the stack's top element if any or the document root node.  |

## XmlDomStream.SaxToDomHandle


This class provides a reader to convert events to XML node objects into a
[[XmlDomStream.Context|serializer.xmldomstream#XmlDomStreamContext]].


### Inherits

* [[XmlSaxHandle|serializer.xmlsaxstream#XmlSaxHandle]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [context](#XmlDomStreamSaxToDomHandlecontext) | Internal context object. |
| `+` `const`  | [new](#XmlDomStreamSaxToDomHandlenew) | Creates a new writer on the context given by `context` .  |
| `+` `const`  | [onCData](#XmlDomStreamSaxToDomHandleonCData) | Creates a new XmlDomCData node into the context. Returns `true` if the node w... |
| `+` `const`  | [onCharacters](#XmlDomStreamSaxToDomHandleonCharacters) | Creates a new XmlDomText node into the context. Returns `true` if the node wa... |
| `+` `const`  | [onComment](#XmlDomStreamSaxToDomHandleonComment) | Creates a new XmlDomComment node into the context. Returns `true` if the node... |
| `+` `const`  | [onDtd](#XmlDomStreamSaxToDomHandleonDtd) | Creates a new XmlDomDtd node into the context. Returns `true` if the node was... |
| `+` `const`  | [onEndDocument](#XmlDomStreamSaxToDomHandleonEndDocument) | Finalize the XmlDomDocument node of the context. Returns `true` if all the el... |
| `+` `const`  | [onEndElement](#XmlDomStreamSaxToDomHandleonEndElement) | Finalize the last pushed XmlDomElement of the context. Returns `true` if the ... |
| `+` `const`  | [onProcessingInstruction](#XmlDomStreamSaxToDomHandleonProcessingInstruction) | Creates a new XmlDomProcessingInstruction node into the context. Returns `tr`... |
| `+` `const`  | [onStartDocument](#XmlDomStreamSaxToDomHandleonStartDocument) | Creates a new XmlDomDocument node into the context. Returns `true` to continu... |
| `+` `const`  | [onStartElement](#XmlDomStreamSaxToDomHandleonStartElement) | Creates a new XmlDomElement node and push it in the context. Returns `true` t... |

## XmlDomText


This class represents text data in the parsed XML document.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [!=](#XmlDomText-1) | Returns `false` if `other` is the same node than `self` ; otherwise returns ... |
| `+` `const`  | [==](#XmlDomText-2) | Returns `true` if `other` is the same node than `self` ; otherwise returns ``... |
| `-`  | [content](#XmlDomTextcontent) | Internal content data. |
| `+` `const`  | [getContent](#XmlDomTextgetContent) | Returns the content of the text node.  |
| `+` `const`  | [new](#XmlDomTextnew) | Creates a new text node for the text given by `content` .  |
| `+` `const`  | [setContent](#XmlDomTextsetContent) | Sets the content of the text node.  |
| `+` `const`  | [toString](#XmlDomTexttoString) | Returns the string representation of the text node.  |


# Descriptions

## XmlDomCData.!=

`def (const self, const other)`


Returns `false` if `other` is the same node than `self` ; otherwise
returns `true` .


## XmlDomCData.==

`def (const self, const other)`


Returns `true` if `other` is the same node than `self` ; otherwise returns
`false` .


## XmlDomCData.content

`''`

Internal content data.

## XmlDomCData.getContent

`def (const self)`


Returns the content of the CDATA node.


## XmlDomCData.new

`def (self, content)`


Creates a new CDATA node for the text given by `content` .


## XmlDomCData.setContent

`def (self, content)`


Sets the content of the CDATA node.


## XmlDomCData.toString

`def (const self)`


Returns the string representation of the CDATA node.


## XmlDomComment.!=

`def (const self, const other)`


Returns `false` if `other` is the same node than `self` ; otherwise
returns `true` .


## XmlDomComment.==

`def (const self, const other)`


Returns `true` if `other` is the same node than `self` ; otherwise returns
`false` .


## XmlDomComment.content

`''`

Internal content data.

## XmlDomComment.getContent

`def (const self)`


Returns the content of the comment node.


## XmlDomComment.new

`def (self, content)`


Creates a new comment node for the comment given by `content` .


## XmlDomComment.setContent

`def (self, content)`


Sets the content of the comment node.


## XmlDomComment.toString

`def (const self)`


Returns the string representation of the comment node.


## XmlDomDocument.append

`def (self, node)`


Appends `node` at the end of the document.


## XmlDomDocument.children

`[]`

Internal child node list.

## XmlDomDocument.clear

`def (self)`


Resets the document.


## XmlDomDocument.doctypes

`def (const self)`


Returns an iterator on each top level [[XmlDomDtd|serializer.xmldomstream#XmlDomDtd]] of the document.


## XmlDomDocument.elements

`def (const self)`


Returns an iterator on each top level [[XmlDomElement|serializer.xmldomstream#XmlDomElement]] of the document.


## XmlDomDocument.findChildrenElements

`def (const self, name)`


Returns an iterator on each top level child [[XmlDomElement|serializer.xmldomstream#XmlDomElement]] with a name
that match `name` .


## XmlDomDocument.findFirstChildElement

`def (const self, name)`


Returns the first child [[XmlDomElement|serializer.xmldomstream#XmlDomElement]] with a name that match `name` or
`none` if no top level node match.


## XmlDomDocument.in

`def (const self, const node)`


Returns `true` if the document contains `node` ; otherwise returns
`false` .


`def (const self)`


Returns an iterator on each top level nodes of the document.


## XmlDomDocument.indexOf

`def (const self, node)`


Returns the index of the node `node` if contained in the document;
otherwise returns `none` . Searching forward from index position `0` .


`def (const self, node, from)`


Returns the index of the node `node` if contained in the document;
otherwise returns `none` . Searching forward from index position `from` .


## XmlDomDocument.insert

`def (self, index, node)`


Inserts the node `node` at the index given by `index` . If `index` is
negative, the position is relative to the end of the document.


## XmlDomDocument.isEmpty

`def (const self)`


Returns `true` if the document is empty; otherwise returns `false` .


## XmlDomDocument.lastIndexOf

`def (const self, node)`


Returns the index of the node `node` if contained in the document;
otherwise returns `none` . Searching backward from the end of the
document.


`def (const self, node, from)`


Returns the index of the node `node` if contained in the document;
otherwise returns `none` . Searching backward from index position `from` .


## XmlDomDocument.processingInstructions

`def (const self)`


Returns an iterator on each top level [[XmlDomProcessingInstruction|serializer.xmldomstream#XmlDomProcessingInstruction]] of the
document.


## XmlDomDocument.remove

`def (self, node)`


Removes `node` from the document.


## XmlDomDocument.size

`def (const self)`


Returns the number of top level nodes in the document.


## XmlDomDocument.toString

`def (const self)`


Returns the string representation of the document.


## XmlDomDtd.!=

`def (const self, const other)`


Returns `false` if `other` is the same node than `self` ; otherwise
returns `true` .


## XmlDomDtd.==

`def (const self, const other)`


Returns `true` if `other` is the same node than `self` ; otherwise returns
`false` .


## XmlDomDtd.content

`''`

Internal content data.

## XmlDomDtd.new

`def (self, content)`


Creates a new DTD node for the text given by `content` .


## XmlDomDtd.toString

`def (const self)`


Returns the string representation of the DTD node.


## XmlDomElement.!=

`def (const self, const other)`


Returns `false` if `other` is the same node than `self` ; otherwise
returns `true` .


## XmlDomElement.==

`def (const self, const other)`


Returns `true` if `other` is the same node than `self` ; otherwise returns
`false` .


## XmlDomElement.append

`def (self, node)`


Appends `node` at the end of the element.


## XmlDomElement.attributes

`{}`

Internal attributes list.

## XmlDomElement.attributesToString

`def (const self)`


Returns the string representation of the attribute list of the element.


## XmlDomElement.children

`[]`

Internal child node list.

## XmlDomElement.clear

`def (self)`


Resets the element.


## XmlDomElement.clearAttributes

`def (self)`


Resets the element attributes.


## XmlDomElement.findChildrenElements

`def (const self, name)`


Returns an iterator on each direct child [[XmlDomElement|serializer.xmldomstream#XmlDomElement]] with a name that
match `name` .


## XmlDomElement.findFirstChildElement

`def (const self, name)`


Returns the first child [[XmlDomElement|serializer.xmldomstream#XmlDomElement]] with a name that match `name` or
`none` if no direct child node match.


## XmlDomElement.getAttribute

`def (const self, name, default_value = none)`


Returns the attribute called `name` . If the attribute does not exist
`default_value` is returned.


## XmlDomElement.getAttributes

`def (const self)`


Returns an hash containing each attributes of the element.


## XmlDomElement.getName

`def (const self)`


Returns the tag name of the element.


## XmlDomElement.hasAttribute

`def (const self, name)`


Returns `true` if this element has an attribute called `name` ; otherwise
returns `false` .


## XmlDomElement.in

`def (const self, const node)`


Returns `true` if the element contains `node` ; otherwise returns
`false` .


`def (const self)`


Returns an iterator on each direct children nodes of the element.


## XmlDomElement.indexOf

`def (const self, node)`


Returns the index of the node `node` if contained in the element;
otherwise returns `none` . Searching forward from index position `0` .


`def (const self, node, from)`


Returns the index of the node `node` if contained in the element;
otherwise returns `none` . Searching forward from index position `from` .


## XmlDomElement.insert

`def (self, index, node)`


Inserts the node `node` at the index given by `index` . If `index` is
negative, the position is relative to the end of the element.


## XmlDomElement.isEmpty

`def (const self)`


Returns `true` if the element is empty; otherwise returns `false` .


## XmlDomElement.lastIndexOf

`def (const self, node)`


Returns the index of the node `node` if contained in the element;
otherwise returns `none` . Searching backward from the end of the
element.


`def (const self, node, from)`


Returns the index of the node `node` if contained in the element;
otherwise returns `none` . Searching backward from index position `from` .


## XmlDomElement.name

`''`

Internal tag name.

## XmlDomElement.new

`def (self, name, attributes = {})`


Creates a new element with the given `name` tag name. If `attributes` is
specified, it provides the attributes of the element.


## XmlDomElement.remove

`def (self, node)`


Removes `node` from the element.


## XmlDomElement.removeAttribute

`def (self, name)`


Removes the attribute called `name` from this element.


## XmlDomElement.setAttribute

`def (self, name, value)`


Adds an attribute called `name` with value `value` . If an attribute with
the same name exists, its value is replaced by `value` .


## XmlDomElement.setName

`def (self, name)`


Sets the tag name of the element.


## XmlDomElement.size

`def (const self)`


Returns the number of direct children nodes in the element.


## XmlDomElement.toString

`def (const self)`


Returns the string representation of the element.


## XmlDomProcessingInstruction.!=

`def (const self, const other)`


Returns `false` if `other` is the same node than `self` ; otherwise
returns `true` .


## XmlDomProcessingInstruction.==

`def (const self, const other)`


Returns `true` if `other` is the same node than `self` ; otherwise returns
`false` .


## XmlDomProcessingInstruction.attributes

`{}`

Internal attributes list.

## XmlDomProcessingInstruction.attributesToString

`def (const self)`


Returns the string representation of the attribute list of the processing
instruction.


## XmlDomProcessingInstruction.clearAttributes

`def (self)`


Resets the processing instruction attributes.


## XmlDomProcessingInstruction.getAttribute

`def (const self, name, default_value = none)`


Returns the attribute called `name` . If the attribute does not exist
`default_value` is returned.


## XmlDomProcessingInstruction.getAttributes

`def (const self)`


Returns an hash containing each attributes of the processing instruction.


## XmlDomProcessingInstruction.getName

`def (const self)`


Returns the target name of the processing instruction.


## XmlDomProcessingInstruction.hasAttribute

`def (const self, name)`


Returns `true` if this processing instruction has an attribute called
`name` ; otherwise returns `false` .


## XmlDomProcessingInstruction.name

`''`

Internal target name.

## XmlDomProcessingInstruction.new

`def (self, name, attributes)`


Creates a new processing instruction with the given `name` target name
and `attributes` attribute list.


## XmlDomProcessingInstruction.removeAttribute

`def (self, name)`


Removes the attribute called `name` from this processing instruction.


## XmlDomProcessingInstruction.setAttribute

`def (self, name, value)`


Adds an attribute called `name` with value `value` . If an attribute with
the same name exists, its value is replaced by `value` .


## XmlDomProcessingInstruction.setName

`def (self, name)`


Sets the target name of the processing instruction.


## XmlDomProcessingInstruction.toString

`def (const self)`


Returns the string representation of the processing instruction.


## XmlDomStream.Context.document

`none`

Current document node.

## XmlDomStream.Context.elements

`[]`

Current element stack.

## XmlDomStream.Context.popElement

`def (self)`


Removes the top element from the stack and returns it. This function
assumes that the stack is not empty.


## XmlDomStream.Context.pushElement

`def (self, element)`


Adds element `element` to the top of the stack.


## XmlDomStream.Context.topElement

`def (const self)`


Returns the stack's top element. This function assumes that the stack
is not empty.


## XmlDomStream.Context.topParent

`def (const self)`


Returns the stack's top element if any or the document root node.


## XmlDomStream.SaxToDomHandle.context

`null`

Internal context object.

## XmlDomStream.SaxToDomHandle.new

`def (self, context)`


Creates a new writer on the context given by `context` .


## XmlDomStream.SaxToDomHandle.onCData

`def (self, content)`


Creates a new [[XmlDomCData|serializer.xmldomstream#XmlDomCData]] node into the context. Returns `true`
if the node was correctly inserted into the context to continue input
stream parsing; otherwise returns `false` .


## XmlDomStream.SaxToDomHandle.onCharacters

`def (self, content)`


Creates a new [[XmlDomText|serializer.xmldomstream#XmlDomText]] node into the context. Returns `true` if
the node was correctly inserted into the context to continue input
stream parsing; otherwise returns `false` .


## XmlDomStream.SaxToDomHandle.onComment

`def (self, content)`


Creates a new [[XmlDomComment|serializer.xmldomstream#XmlDomComment]] node into the context. Returns `true`
if the node was correctly inserted into the context to continue input
stream parsing; otherwise returns `false` .


## XmlDomStream.SaxToDomHandle.onDtd

`def (self, content)`


Creates a new [[XmlDomDtd|serializer.xmldomstream#XmlDomDtd]] node into the context. Returns `true` if
the node was correctly inserted into the context to continue input
stream parsing; otherwise returns `false` .


## XmlDomStream.SaxToDomHandle.onEndDocument

`def (self)`


Finalize the [[XmlDomDocument|serializer.xmldomstream#XmlDomDocument]] node of the context. Returns `true`
if all the elements were correctly closed to continue input stream
parsing; otherwise returns `false` .


## XmlDomStream.SaxToDomHandle.onEndElement

`def (self, name)`


Finalize the last pushed [[XmlDomElement|serializer.xmldomstream#XmlDomElement]] of the context. Returns
`true` if the closed element match the last pushed element to
continue input stream parsing; otherwise returns `false` .


## XmlDomStream.SaxToDomHandle.onProcessingInstruction

`def (self, name, attributes)`


Creates a new [[XmlDomProcessingInstruction|serializer.xmldomstream#XmlDomProcessingInstruction]] node into the context.
Returns `true` if the node was correctly inserted into the context
to continue input stream parsing; otherwise returns `false` .


## XmlDomStream.SaxToDomHandle.onStartDocument

`def (self)`


Creates a new [[XmlDomDocument|serializer.xmldomstream#XmlDomDocument]] node into the context. Returns `true`
to continue input stream parsing.


## XmlDomStream.SaxToDomHandle.onStartElement

`def (self, name, attributes)`


Creates a new [[XmlDomElement|serializer.xmldomstream#XmlDomElement]] node and push it in the context.
Returns `true` to continue input stream parsing.


## XmlDomStream.context

`null`

Internal context object.

## XmlDomStream.getHandle

`def (const self)`


Returns the handle used to handle XML content.


## XmlDomStream.new

`def (self, stream)`


Creates a new stream for reading and writing data using `stream` .


## XmlDomStream.read

`def (self)`


Reads the content of the stream and return it as an instance of
[[XmlDomDocument|serializer.xmldomstream#XmlDomDocument]]. If the content of the stream is not a valid XML, an
instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised.


## XmlDomStream.setHandle

`def (self, handle)`


Sets the handle used to handle XML content.


## XmlDomText.!=

`def (const self, const other)`


Returns `false` if `other` is the same node than `self` ; otherwise
returns `true` .


## XmlDomText.==

`def (const self, const other)`


Returns `true` if `other` is the same node than `self` ; otherwise returns
`false` .


## XmlDomText.content

`''`

Internal content data.

## XmlDomText.getContent

`def (const self)`


Returns the content of the text node.


## XmlDomText.new

`def (self, content)`


Creates a new text node for the text given by `content` .


## XmlDomText.setContent

`def (self, content)`


Sets the content of the text node.


## XmlDomText.toString

`def (const self)`


Returns the string representation of the text node.


