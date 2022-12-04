# Module `serializer.xml-dom-stream`

## Description

`load serializer.xml-dom-stream`

This module provides the [Serializer.XmlDomStream](serializer.xml-dom-stream#SerializerXmlDomStream) class which allow to read
and write XML documents with a DOM algorithm.

## Packages

* [[Serializer|Package Serializer]]

## Enums

### Serializer.XmlDomException.Code

This enum describes the error codes of DOM exceptions.

| Constant | Value | Description |
|----------|-------|-------------|
| [ABORT_ERR](#SerializerXmlDomExceptionCodeABORT_ERR) | `20` |  |
| [DATA_CLONE_ERR](#SerializerXmlDomExceptionCodeDATA_CLONE_ERR) | `25` |  |
| [DOMSTRING_SIZE_ERR](#SerializerXmlDomExceptionCodeDOMSTRING_SIZE_ERR) | `2` |  |
| [HIERARCHY_REQUEST_ERR](#SerializerXmlDomExceptionCodeHIERARCHY_REQUEST_ERR) | `3` |  |
| [INDEX_SIZE_ERR](#SerializerXmlDomExceptionCodeINDEX_SIZE_ERR) | `1` |  |
| [INUSE_ATTRIBUTE_ERR](#SerializerXmlDomExceptionCodeINUSE_ATTRIBUTE_ERR) | `10` |  |
| [INVALID_ACCESS_ERR](#SerializerXmlDomExceptionCodeINVALID_ACCESS_ERR) | `15` |  |
| [INVALID_CHARACTER_ERR](#SerializerXmlDomExceptionCodeINVALID_CHARACTER_ERR) | `5` |  |
| [INVALID_MODIFICATION_ERR](#SerializerXmlDomExceptionCodeINVALID_MODIFICATION_ERR) | `13` |  |
| [INVALID_NODE_TYPE_ERR](#SerializerXmlDomExceptionCodeINVALID_NODE_TYPE_ERR) | `24` |  |
| [INVALID_STATE_ERR](#SerializerXmlDomExceptionCodeINVALID_STATE_ERR) | `11` |  |
| [NAMESPACE_ERR](#SerializerXmlDomExceptionCodeNAMESPACE_ERR) | `14` |  |
| [NETWORK_ERR](#SerializerXmlDomExceptionCodeNETWORK_ERR) | `19` |  |
| [NOT_FOUND_ERR](#SerializerXmlDomExceptionCodeNOT_FOUND_ERR) | `8` |  |
| [NOT_SUPPORTED_ERR](#SerializerXmlDomExceptionCodeNOT_SUPPORTED_ERR) | `9` |  |
| [NO_DATA_ALLOWED_ERR](#SerializerXmlDomExceptionCodeNO_DATA_ALLOWED_ERR) | `6` |  |
| [NO_MODIFICATION_ALLOWED_ERR](#SerializerXmlDomExceptionCodeNO_MODIFICATION_ALLOWED_ERR) | `7` |  |
| [QUOTA_EXCEEDED_ERR](#SerializerXmlDomExceptionCodeQUOTA_EXCEEDED_ERR) | `22` |  |
| [SECURITY_ERR](#SerializerXmlDomExceptionCodeSECURITY_ERR) | `18` |  |
| [SYNTAX_ERR](#SerializerXmlDomExceptionCodeSYNTAX_ERR) | `12` |  |
| [TIMEOUT_ERR](#SerializerXmlDomExceptionCodeTIMEOUT_ERR) | `23` |  |
| [TYPE_MISMATCH_ERR](#SerializerXmlDomExceptionCodeTYPE_MISMATCH_ERR) | `17` |  |
| [URL_MISMATCH_ERR](#SerializerXmlDomExceptionCodeURL_MISMATCH_ERR) | `21` |  |
| [VALIDATION_ERR](#SerializerXmlDomExceptionCodeVALIDATION_ERR) | `16` |  |
| [WRONG_DOCUMENT_ERR](#SerializerXmlDomExceptionCodeWRONG_DOCUMENT_ERR) | `4` |  |

## Classes

### Serializer.XmlDomAttribute

This class represents one attribute in the DOM tree.

#### Inherits

* [Serializer.XmlDomNode](serializer.xml-dom-stream#SerializerXmlDomNode)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [==](#SerializerXmlDomAttribute-1) | Returns `true` if `other` is equal to `self`; otherwise returns `false`.  |
| `override` `const`  | [cloneNode](#SerializerXmlDomAttributecloneNode) | Returns a copy of this node. If `deep` is `true`, the copy also includes the node... |
| `const`  | [getLocalName](#SerializerXmlDomAttributegetLocalName) | Returns the local name of the attribute.  |
| `const`  | [getNamespaceUri](#SerializerXmlDomAttributegetNamespaceUri) | Returns the namespace URI of the attribute.  |
| `override` `const`  | [getNodeValue](#SerializerXmlDomAttributegetNodeValue) | Returns the node's meaningful value.  |
| `const`  | [getOwnerElement](#SerializerXmlDomAttributegetOwnerElement) | Returns the owner element of the attribute.  |
| `const`  | [getPrefix](#SerializerXmlDomAttributegetPrefix) | Returns the prefix (namespace) of the attribute.  |
| `const`  | [getQualifiedName](#SerializerXmlDomAttributegetQualifiedName) | Returns the qualified name of the attribute (prefix + name).  |
| `override` `const`  | [getTextContent](#SerializerXmlDomAttributegetTextContent) | Returns the node's text content by concatenating its meaningful value with th... |
| `const`  | [getValue](#SerializerXmlDomAttributegetValue) | Returns the value of the attribute.  |
| `const`  | [new](#SerializerXmlDomAttributenew) | Creates a new attribute from `Serializer.XmlDomAttribute.Serializer.XmlAttribute` ``... |
| `const`  | [toString](#SerializerXmlDomAttributetoString) | Returns the string representation of the attribute.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [attribute](#SerializerXmlDomAttributeattribute) |  |


### Serializer.XmlDomCData

This class represents an XML CDATA section.

CDATA sections are used to escape blocks of text containing characters that
would otherwise be regarded as markup. The only delimiter that is recognized
in a CDATA section is the `]]>` string that terminates the CDATA section.

CDATA sections cannot be nested. Their primary purpose is for including
material such as XML fragments, without needing to escape all the delimiters.

#### Inherits

* [Serializer.XmlDomCharacterData](serializer.xml-dom-stream#SerializerXmlDomCharacterData)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [toString](#SerializerXmlDomCDatatoString) | Returns the string representation of the CDATA node.  |


### Serializer.XmlDomCharacterData

This class represents abstract character data in the parsed XML document.

#### Inherits

* [Serializer.XmlDomNode](serializer.xml-dom-stream#SerializerXmlDomNode)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [==](#SerializerXmlDomCharacterData-1) | Returns `true` if `other` is equal to `self`; otherwise returns `false`.  |
| `const`  | [appendData](#SerializerXmlDomCharacterDataappendData) | Appends the string `data` to the stored string.  |
| `const`  | [deleteData](#SerializerXmlDomCharacterDatadeleteData) | Deletes a substring of length `count` from position `offset`. Raises `Serializer.X`... |
| `const`  | [getData](#SerializerXmlDomCharacterDatagetData) | Returns the content of the text node.  |
| `override` `const`  | [getNodeValue](#SerializerXmlDomCharacterDatagetNodeValue) | Returns the node's meaningful value.  |
| `override` `const`  | [getTextContent](#SerializerXmlDomCharacterDatagetTextContent) | Returns the node's text content by concatenating its meaningful value with th... |
| `const`  | [insertData](#SerializerXmlDomCharacterDatainsertData) | Inserts the string `data` into the stored string at position `offset`. Raises `Ser`... |
| `const`  | [length](#SerializerXmlDomCharacterDatalength) | Returns the length of the data.  |
| `const`  | [new](#SerializerXmlDomCharacterDatanew) | Creates a new character node for the characters given by `data`. The data is ke... |
| `const`  | [replaceData](#SerializerXmlDomCharacterDatareplaceData) | Replaces the substring of length `count` starting at position `offset` with the s... |
| `const`  | [setData](#SerializerXmlDomCharacterDatasetData) | Sets the content of the text node.  |
| `const`  | [size](#SerializerXmlDomCharacterDatasize) | Returns the length of the data.  |
| `const`  | [substringData](#SerializerXmlDomCharacterDatasubstringData) | Returns the substring of length `count` from position `offset`. Raises `Serializer`... |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [data](#SerializerXmlDomCharacterDatadata) | Internal content data.  |


### Serializer.XmlDomComment

This class represents comment data in the parsed XML document.

#### Inherits

* [Serializer.XmlDomCharacterData](serializer.xml-dom-stream#SerializerXmlDomCharacterData)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [cloneNode](#SerializerXmlDomCommentcloneNode) | Returns a copy of this node. If `deep` is `true`, the copy also includes the node... |
| `const`  | [toString](#SerializerXmlDomCommenttoString) | Returns the string representation of the comment node.  |


### Serializer.XmlDomDocument

This class represents the entire XML document. Conceptually, it is the root
of the document tree, and provides the primary access to the document's data.

#### Inherits

* [Serializer.XmlDomNode](serializer.xml-dom-stream#SerializerXmlDomNode)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [adoptNode](#SerializerXmlDomDocumentadoptNode) | Moves `node` from another document and returns it. Raises `Serializer.XmlDomDocu`... |
| `override` `const`  | [cloneNode](#SerializerXmlDomDocumentcloneNode) | Returns a copy of this node. If `deep` is `true`, the copy also includes the node... |
| `const`  | [createAttribute](#SerializerXmlDomDocumentcreateAttribute) | Creates a new instance of `Serializer.XmlDomDocument.Serializer.XmlDomAttribute`... |
| `const`  | [createAttributeNS](#SerializerXmlDomDocumentcreateAttributeNS) | Creates a new instance of `Serializer.XmlDomDocument.Serializer.XmlDomAttribute`... |
| `const`  | [createCDATASection](#SerializerXmlDomDocumentcreateCDATASection) | Creates a new instance of `Serializer.XmlDomDocument.Serializer.XmlDomCData` wi... |
| `const`  | [createComment](#SerializerXmlDomDocumentcreateComment) | Creates a new instance of `Serializer.XmlDomDocument.Serializer.XmlDomComment` ... |
| `const`  | [createDocumentFragment](#SerializerXmlDomDocumentcreateDocumentFragment) | Creates a new instance of `Serializer.XmlDomDocument.Serializer.XmlDomDocument`... |
| `const`  | [createElement](#SerializerXmlDomDocumentcreateElement) | Creates a new instance of `Serializer.XmlDomDocument.Serializer.XmlDomElement` ... |
| `const`  | [createElementNS](#SerializerXmlDomDocumentcreateElementNS) | Creates a new instance of `Serializer.XmlDomDocument.Serializer.XmlDomElement` ... |
| `const`  | [createProcessingInstruction](#SerializerXmlDomDocumentcreateProcessingInstruction) | Creates a new instance of `Serializer.XmlDomDocument.Serializer.XmlDomProcessi`... |
| `const`  | [createTextNode](#SerializerXmlDomDocumentcreateTextNode) | Creates a new instance of `Serializer.XmlDomDocument.Serializer.XmlDomText` wit... |
| `const`  | [getDoctype](#SerializerXmlDomDocumentgetDoctype) | Returns the document type of this document.  |
| `const`  | [getDocumentElement](#SerializerXmlDomDocumentgetDocumentElement) | Returns the root element of the document.  |
| `const`  | [getElementById](#SerializerXmlDomDocumentgetElementById) | Returns the first element within node’s descendants whose ID is `elementId` or ``... |
| `const`  | [getElementsByClassName](#SerializerXmlDomDocumentgetElementsByClassName) | Returns an iterator on each descendants elements of this node with all their ... |
| `const`  | [getElementsByTagName](#SerializerXmlDomDocumentgetElementsByTagName) | Returns an iterator on each top level child `Serializer.XmlDomDocument.Seriali`... |
| `const`  | [getElementsByTagNameNS](#SerializerXmlDomDocumentgetElementsByTagNameNS) | Returns an iterator on each top level child `Serializer.XmlDomDocument.Seriali`... |
| `const`  | [getProcessingInstructions](#SerializerXmlDomDocumentgetProcessingInstructions) | Returns an iterator on each top level `Serializer.XmlDomDocument.Serializer.Xm`... |
| `const`  | [importNode](#SerializerXmlDomDocumentimportNode) | Returns a copy of `node`. If `deep` is `true`, the copy also includes the `node`’s ... |
| `const`  | [toString](#SerializerXmlDomDocumenttoString) | Returns the string representation of the document.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `const`  | [setDocumentOf](#SerializerXmlDomDocumentsetDocumentOf) | Sets this document as the owner document of `node` and of each of its descendants. |


### Serializer.XmlDomDocumentFragment

This class represents a fragment of the DOM tree.

#### Inherits

* [Serializer.XmlDomNode](serializer.xml-dom-stream#SerializerXmlDomNode)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [getElementById](#SerializerXmlDomDocumentFragmentgetElementById) | Returns the first element within node’s descendants whose ID is `elementId` or ``... |
| `override` `const`  | [getTextContent](#SerializerXmlDomDocumentFragmentgetTextContent) | Returns the node's text content by concatenating its meaningful value with th... |
| `const`  | [toString](#SerializerXmlDomDocumentFragmenttoString) | Returns the string representation of the document fragment.  |


### Serializer.XmlDomDtd

This class is the representation of the DTD in the document tree.

#### Inherits

* [Serializer.XmlDomNode](serializer.xml-dom-stream#SerializerXmlDomNode)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [==](#SerializerXmlDomDtd-1) | Returns `true` if `other` is equal to `self`; otherwise returns `false`.  |
| `override` `const`  | [cloneNode](#SerializerXmlDomDtdcloneNode) | Returns a copy of this node. If `deep` is `true`, the copy also includes the node... |
| `const`  | [getData](#SerializerXmlDomDtdgetData) | Returns the content of the DTD node.  |
| `const`  | [new](#SerializerXmlDomDtdnew) | Creates a new DTD node for the text given by `content`. The content is kept as is. |
| `const`  | [toString](#SerializerXmlDomDtdtoString) | Returns the string representation of the DTD node.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [content](#SerializerXmlDomDtdcontent) | Internal content data.  |


### Serializer.XmlDomElement

This class represents one element in the DOM tree. An element have a tag name
and zero or more attributes. It can also contains children nodes.

#### Inherits

* [Serializer.XmlDomNode](serializer.xml-dom-stream#SerializerXmlDomNode)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [==](#SerializerXmlDomElement-1) | Returns `true` if `other` is equal to `self`; otherwise returns `false`.  |
| `override` `const`  | [cloneNode](#SerializerXmlDomElementcloneNode) | Returns a copy of this node. If `deep` is `true`, the copy also includes the node... |
| `const`  | [getAttribute](#SerializerXmlDomElementgetAttribute) | Returns the value of the attribute with the given `qualifiedName` or `null` if th... |
| `const`  | [getAttributeNS](#SerializerXmlDomElementgetAttributeNS) | Returns the value of the attribute with the given `namespaceUri` and `localName` or ``... |
| `const`  | [getAttributeNames](#SerializerXmlDomElementgetAttributeNames) | Returns an iterator on each element's attribute's qualified name.  |
| `const`  | [getAttributeNode](#SerializerXmlDomElementgetAttributeNode) | Returns the first attribute with the given `qualifiedName`; otherwise `null`.  |
| `const`  | [getAttributeNodeNS](#SerializerXmlDomElementgetAttributeNodeNS) | Returns the first attribute with the givens `namespaceUri` and `localName`; other... |
| `const`  | [getAttributes](#SerializerXmlDomElementgetAttributes) | Returns an instance of `Serializer.XmlDomElement.Serializer.XmlAttributes` cont... |
| `const`  | [getClassList](#SerializerXmlDomElementgetClassList) | Returns an array containing the list of values in the `class` attribute of the ... |
| `const`  | [getClassName](#SerializerXmlDomElementgetClassName) | Returns the value of the `class` attribute of the element or `none` if the elemen... |
| `const`  | [getElementsByClassName](#SerializerXmlDomElementgetElementsByClassName) | Returns an iterator on each descendants elements of this node with all their ... |
| `const`  | [getElementsByTagName](#SerializerXmlDomElementgetElementsByTagName) | Returns an iterator on each direct child `Serializer.XmlDomElement.Serializer.`... |
| `const`  | [getElementsByTagNameNS](#SerializerXmlDomElementgetElementsByTagNameNS) | Returns an iterator on each direct child `Serializer.XmlDomElement.Serializer.`... |
| `const`  | [getId](#SerializerXmlDomElementgetId) | Returns the value of the `id` attribute of the element or `none` if the element h... |
| `const`  | [getLocalName](#SerializerXmlDomElementgetLocalName) | Returns the name of the tag.  |
| `const`  | [getNamespaceUri](#SerializerXmlDomElementgetNamespaceUri) | Returns the namespace URI of the tag.  |
| `const`  | [getPrefix](#SerializerXmlDomElementgetPrefix) | Returns the prefix (namespace) of the tag.  |
| `const`  | [getSlot](#SerializerXmlDomElementgetSlot) | Returns the value of the `slot` attribute of the element or `none` if the element... |
| `const`  | [getTagName](#SerializerXmlDomElementgetTagName) | Returns the qualified name of the tag (prefix + name).  |
| `override` `const`  | [getTextContent](#SerializerXmlDomElementgetTextContent) | Returns the node's text content by concatenating its meaningful value with th... |
| `const`  | [hasAttribute](#SerializerXmlDomElementhasAttribute) | Returns `true` if this element has an attribute with the given `qualifiedName`; o... |
| `const`  | [hasAttributeNS](#SerializerXmlDomElementhasAttributeNS) | Returns `true` if this element has an attribute with the given `namespaceUri` and ``... |
| `const`  | [hasAttributes](#SerializerXmlDomElementhasAttributes) | Returns `true` if the element has attributes; otherwise `false`.  |
| `const`  | [new](#SerializerXmlDomElementnew) | Creates a new element with the given `qualifiedName`.  |
| `const`  | [removeAttribute](#SerializerXmlDomElementremoveAttribute) | Removes the attribute with the given `qualifiedName` from this element.  |
| `const`  | [removeAttributeNS](#SerializerXmlDomElementremoveAttributeNS) | Removes the attribute with the given `namespaceUri` and `localName` from this ele... |
| `const`  | [removeAttributeNode](#SerializerXmlDomElementremoveAttributeNode) | Removes the attribute `attr` from the list and returns it. The list must contai... |
| `const`  | [removeAttributeNodeNS](#SerializerXmlDomElementremoveAttributeNodeNS) | Removes the attribute `attr` from the list and returns it. The list must contai... |
| `const`  | [setAttribute](#SerializerXmlDomElementsetAttribute) | Sets the value of the attribute with the given `qualifiedName` to `value`. If no ... |
| `const`  | [setAttributeNS](#SerializerXmlDomElementsetAttributeNS) | Sets the value of the attribute with the given `namespaceUri` and `qualifiedName`... |
| `const`  | [setAttributeNode](#SerializerXmlDomElementsetAttributeNode) | Sets the attribute `attr` into the list. If an attribute with the same qualifie... |
| `const`  | [setAttributeNodeNS](#SerializerXmlDomElementsetAttributeNodeNS) | Sets the attribute `attr` into the list. If an attribute with the same namespac... |
| `const`  | [toString](#SerializerXmlDomElementtoString) | Returns the string representation of the element.  |
| `const`  | [toggleAttribute](#SerializerXmlDomElementtoggleAttribute) | Toggles the attribute with the given qualifiedName`, removing it if it
is present and adding it if`... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [attributes](#SerializerXmlDomElementattributes) | Internal attributes list.  |
| `final`  | [localName](#SerializerXmlDomElementlocalName) | Internal tag name.  |
| `final`  | [namespaceUri](#SerializerXmlDomElementnamespaceUri) | Internal tag namespace URI.  |
| `final`  | [qualifiedName](#SerializerXmlDomElementqualifiedName) | Internal tag qualified name.  |


### Serializer.XmlDomException

This class provides the context of a DOM exception.

#### Inherits

* [Exception.Exception](exception.exception#ExceptionException)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `enum` | [Code](#SerializerXmlDomExceptionCode) | This enum describes the error codes of DOM exceptions.  |
| `@` `const`  | [Messages](#SerializerXmlDomExceptionMessages) | This hash provides the messages associated to the values of `Serializer.XmlDom`... |
| `@` `const`  | [Names](#SerializerXmlDomExceptionNames) | This hash provides the names associated to the values of `Serializer.XmlDomExc`... |
| `const`  | [getCode](#SerializerXmlDomExceptiongetCode) | Returns the code of the exception or `none` if there is no code.  |
| `const`  | [getMessage](#SerializerXmlDomExceptiongetMessage) | Returns the message of the exception.  |
| `const`  | [getName](#SerializerXmlDomExceptiongetName) | Returns the name of the exception.  |
| `const`  | [new](#SerializerXmlDomExceptionnew) | Creates a new exception context. The message is found in the `Serializer.XmlDo`... |
| `const`  | [toString](#SerializerXmlDomExceptiontoString) | Returns the exception informations as a string.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [code](#SerializerXmlDomExceptioncode) | Internal exception code.  |
| `final`  | [message](#SerializerXmlDomExceptionmessage) | Internal exception message.  |
| `final`  | [name](#SerializerXmlDomExceptionname) | Internal exception name.  |


### Serializer.XmlDomNamedNodeMap

This class represents an attribute list in the DOM tree.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!=](#SerializerXmlDomNamedNodeMap-1) | Returns `true` if `other` is not equal to this list of attributes; otherwise retu... |
| `const`  | [==](#SerializerXmlDomNamedNodeMap-2) | Returns `true` if `other` is equal to this list of attributes; otherwise returns ``... |
| `const`  | [contains](#SerializerXmlDomNamedNodeMapcontains) | Returns `true` if the list contains an attribute with the given `qualifiedName`; ... |
| `const`  | [containsNS](#SerializerXmlDomNamedNodeMapcontainsNS) | Returns `true` if the list contains an attribute with the givens `namespaceUri` and ``... |
| `const`  | [getNamedItem](#SerializerXmlDomNamedNodeMapgetNamedItem) | Returns the first attribute with the given `qualifiedName`; otherwise `null`.  |
| `const`  | [getNamedItemNS](#SerializerXmlDomNamedNodeMapgetNamedItemNS) | Returns the first attribute with the givens `namespaceUri` and `localName`; other... |
| `const`  | [in](#SerializerXmlDomNamedNodeMapin) | Returns `true` if the list contains an attribute with the given `qualifiedName`; ... |
| `const`  | [indexOf](#SerializerXmlDomNamedNodeMapindexOf) | Returns the index position of the first attribute with the given `qualifiedName`... |
| `const`  | [indexOfNS](#SerializerXmlDomNamedNodeMapindexOfNS) | Returns the index position of the first attribute with the givens `namespaceUri`... |
| `const`  | [isEmpty](#SerializerXmlDomNamedNodeMapisEmpty) | Returns `true` if the list is empty; otherwise returns `false`.  |
| `const`  | [item](#SerializerXmlDomNamedNodeMapitem) | Returns the attribute at the given `index` in the list or `null` if no attribute ... |
| `const`  | [length](#SerializerXmlDomNamedNodeMaplength) | Returns the number of attributes in the list.  |
| `const`  | [new](#SerializerXmlDomNamedNodeMapnew) | Creates a new attribute list.  |
| `const`  | [removeNamedItem](#SerializerXmlDomNamedNodeMapremoveNamedItem) | Removes the first attribute with the given `qualifiedName` and returns it. Retu... |
| `const`  | [removeNamedItemNS](#SerializerXmlDomNamedNodeMapremoveNamedItemNS) | Removes the first attribute with the givens `namespaceUri` and `localName` and re... |
| `const`  | [setNamedItem](#SerializerXmlDomNamedNodeMapsetNamedItem) | Sets the attribute `attr` into the list. If an attribute with the same qualifie... |
| `const`  | [setNamedItemNS](#SerializerXmlDomNamedNodeMapsetNamedItemNS) | Sets the attribute `attr` into the list. If an attribute with the same namespac... |
| `const`  | [size](#SerializerXmlDomNamedNodeMapsize) | Returns the number of attributes in the list.  |
| `const`  | [toString](#SerializerXmlDomNamedNodeMaptoString) | Returns the string representation of the attribute list.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [attributes](#SerializerXmlDomNamedNodeMapattributes) | Internal attributes.  |


### Serializer.XmlDomNode

This class represents abstract node in the parsed XML document.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [!=](#SerializerXmlDomNode-1) | Returns `false` if `other` is equal to `self`; otherwise returns `true`.  |
| `const`  | [==](#SerializerXmlDomNode-2) | Returns `true` if `other` is equal to `self`; otherwise returns `false`.  |
| `const`  | [appendChild](#SerializerXmlDomNodeappendChild) | Appends `node` at the end of this node. Raises `Serializer.XmlDomNode.Serializer`... |
| `const`  | [cloneNode](#SerializerXmlDomNodecloneNode) | Returns a copy of this node. If `deep` is `true`, the copy also includes the node... |
| `const`  | [contains](#SerializerXmlDomNodecontains) |  |
| `const`  | [getChildNodes](#SerializerXmlDomNodegetChildNodes) | Returns an array containing the children nodes of this node.  |
| `const`  | [getFirstChild](#SerializerXmlDomNodegetFirstChild) | Returns the first child of this node of this node or `null` id the node has no ... |
| `const`  | [getLastChild](#SerializerXmlDomNodegetLastChild) | Returns the last child of this node of this node or `null` id the node has no c... |
| `const`  | [getNextSibling](#SerializerXmlDomNodegetNextSibling) | Returns the next sibling in the document tree or `null`.  |
| `const`  | [getNodeValue](#SerializerXmlDomNodegetNodeValue) | Returns the node's meaningful value.  |
| `const`  | [getOwnerDocument](#SerializerXmlDomNodegetOwnerDocument) | Returns the document to which this node belongs.  |
| `const`  | [getParentNode](#SerializerXmlDomNodegetParentNode) | Returns the parent node. If this node has no parent, `null` is returned.  |
| `const`  | [getPreviousSibling](#SerializerXmlDomNodegetPreviousSibling) | Returns the previous sibling in the document tree or `null`.  |
| `const`  | [getRootNode](#SerializerXmlDomNodegetRootNode) | Returns the root node of this node. If `composed` is `true`, the root node may be... |
| `const`  | [getTextContent](#SerializerXmlDomNodegetTextContent) | Returns the node's text content by concatenating its meaningful value with th... |
| `const`  | [hasChildNodes](#SerializerXmlDomNodehasChildNodes) | Returns `true` if the node has children; otherwise returns `false`.  |
| `const`  | [in](#SerializerXmlDomNodein) | Returns `true` if this node contains `node`; otherwise returns `false`.  |
| `const`  | [insert](#SerializerXmlDomNodeinsert) | Inserts the node `node` at the index given by `index`. If `index` is negative, the ... |
| `const`  | [insertBefore](#SerializerXmlDomNodeinsertBefore) | Inserts `node` before `child` in this node. If `child` is `none`, the is inserted as ... |
| `const`  | [isEqualNode](#SerializerXmlDomNodeisEqualNode) | Returns `true` is `self` and `other` are equals nodes (i.e `self` and `other` have the ... |
| `const`  | [isSameNode](#SerializerXmlDomNodeisSameNode) | Returns `true` is `self` and `other` are the same node (i.e `self` is `other`); otherwi... |
| `const`  | [normalize](#SerializerXmlDomNodenormalize) | Removes empty exclusive Text nodes and concatenates the data of remaining con... |
| `const`  | [parentElement](#SerializerXmlDomNodeparentElement) | Returns the parent node if it is an instance of `Serializer.XmlDomNode.Seriali`... |
| `const`  | [remove](#SerializerXmlDomNoderemove) | Removes the node at the given `index` from this node. Raises `Serializer.XmlDomN`... |
| `const`  | [removeChild](#SerializerXmlDomNoderemoveChild) | Removes `node` from this node. Raises `Serializer.XmlDomNode.Serializer.XmlDomEx`... |
| `const`  | [replace](#SerializerXmlDomNodereplace) | Replaces the node at the given `index` with `node` in this node. Raises `Serialize`... |
| `const`  | [replaceChild](#SerializerXmlDomNodereplaceChild) | Replaces the `child` node with `node` in this node. Raises `Serializer.XmlDomNode.`... |

#### Protected members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `const`  | [checkChild](#SerializerXmlDomNodecheckChild) | Raises `Serializer.XmlDomNode.Serializer.XmlDomException` if `node` can not be a ... |
| `final`  | [children](#SerializerXmlDomNodechildren) | Internal child node list.  |
| `final`  | [document](#SerializerXmlDomNodedocument) | Internal document node.  |
| `const`  | [findRecursive](#SerializerXmlDomNodefindRecursive) | Returns the first node where `predicate` returns `true` for the node. The nodes a... |
| `final` `const`  | [indexOfNode](#SerializerXmlDomNodeindexOfNode) | Returns the index of `node` in the children of this node, compared by identity,... |
| `final`  | [parent](#SerializerXmlDomNodeparent) | Internal parent node.  |


### Serializer.XmlDomProcessingInstruction

This class represents an XML processing instruction. A processing instruction
have a target name and one or more attributes.

#### Inherits

* [Serializer.XmlDomCharacterData](serializer.xml-dom-stream#SerializerXmlDomCharacterData)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [==](#SerializerXmlDomProcessingInstruction-1) | Returns `true` if `other` is equal to `self`; otherwise returns `false`.  |
| `override` `const`  | [cloneNode](#SerializerXmlDomProcessingInstructioncloneNode) | Returns a copy of this node. If `deep` is `true`, the copy also includes the node... |
| `const`  | [getAttribute](#SerializerXmlDomProcessingInstructiongetAttribute) | Returns the attribute with the given `qualifiedName`.  |
| `const`  | [getAttributes](#SerializerXmlDomProcessingInstructiongetAttributes) | Returns an instance of `Serializer.XmlDomProcessingInstruction.Serializer.XmlA`... |
| `const`  | [getTarget](#SerializerXmlDomProcessingInstructiongetTarget) | Returns the target name of the processing instruction.  |
| `const`  | [hasAttribute](#SerializerXmlDomProcessingInstructionhasAttribute) | Returns `true` if this element has an attribute with the given `qualifiedName`; o... |
| `const`  | [new](#SerializerXmlDomProcessingInstructionnew) | Creates a new processing instruction with the given `name` target name and `data`... |
| `const`  | [removeAttribute](#SerializerXmlDomProcessingInstructionremoveAttribute) | Removes the attribute with the given `qualifiedName` from this element.  |
| `const`  | [setAttribute](#SerializerXmlDomProcessingInstructionsetAttribute) | Sets the value of the attribute with the given `qualifiedName` to `value`. If no ... |
| `const`  | [setTarget](#SerializerXmlDomProcessingInstructionsetTarget) | Sets the target name of the processing instruction.  |
| `const`  | [toString](#SerializerXmlDomProcessingInstructiontoString) | Returns the string representation of the processing instruction.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [attributes](#SerializerXmlDomProcessingInstructionattributes) | Internal attributes list.  |
| `final`  | [target](#SerializerXmlDomProcessingInstructiontarget) | Internal target name.  |


### Serializer.XmlDomStream

This class class provides a way to read and write XML documents using a DOM
algorithm.

#### Inherits

* [Serializer.XmlStream](serializer.xml-stream#SerializerXmlStream)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [new](#SerializerXmlDomStreamnew) | Creates a new stream for reading and writing data using `stream`.  |
| `override` `const`  | [read](#SerializerXmlDomStreamread) | Reads the content of the stream and return it as an instance of `Serializer.Xm`... |
| `override` `const`  | [write](#SerializerXmlDomStreamwrite) | Writes the XML described by `data` to the stream. The XML will be adapted to ma... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `class` | [Context](#SerializerXmlDomStreamContext) | This class provides the parsing context to convert XML into nodes.  |
| `final`  | [context](#SerializerXmlDomStreamcontext) | Internal context object.  |


### Serializer.XmlDomStream.Context

This class provides the parsing context to convert XML into nodes.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [currentElement](#SerializerXmlDomStreamContextcurrentElement) | Current element.  |
| `final`  | [document](#SerializerXmlDomStreamContextdocument) | Current document node.  |
| `final`  | [documentType](#SerializerXmlDomStreamContextdocumentType) | Document's type definition.  |
| `const`  | [new](#SerializerXmlDomStreamContextnew) | Creates a new parsing context.  |
| `const`  | [onCData](#SerializerXmlDomStreamContextonCData) | Creates a new `Serializer.XmlDomStream.Context.Serializer.XmlDomCData` node int... |
| `const`  | [onCharacters](#SerializerXmlDomStreamContextonCharacters) | Creates a new `Serializer.XmlDomStream.Context.Serializer.XmlDomCharacterData` ... |
| `const`  | [onComment](#SerializerXmlDomStreamContextonComment) | Creates a new `Serializer.XmlDomStream.Context.Serializer.XmlDomComment` node i... |
| `const`  | [onDtd](#SerializerXmlDomStreamContextonDtd) | Creates a new `Serializer.XmlDomStream.Context.Serializer.XmlDomDtd` node into ... |
| `const`  | [onEndDocument](#SerializerXmlDomStreamContextonEndDocument) | Finalize the `Serializer.XmlDomStream.Context.Serializer.XmlDomDocument` node o... |
| `const`  | [onEndElement](#SerializerXmlDomStreamContextonEndElement) | Finalize the last pushed `Serializer.XmlDomStream.Context.Serializer.XmlDomEle`... |
| `const`  | [onProcessingInstruction](#SerializerXmlDomStreamContextonProcessingInstruction) | Creates a new `Serializer.XmlDomStream.Context.Serializer.XmlDomProcessingInst`... |
| `const`  | [onStartDocument](#SerializerXmlDomStreamContextonStartDocument) | Creates a new `Serializer.XmlDomStream.Context.Serializer.XmlDomDocument` node ... |
| `const`  | [onStartElement](#SerializerXmlDomStreamContextonStartElement) | Creates a new `Serializer.XmlDomStream.Context.Serializer.XmlDomElement` node a... |
| `final`  | [parentElements](#SerializerXmlDomStreamContextparentElements) | Parent elements stack.  |
| `final`  | [rootElement](#SerializerXmlDomStreamContextrootElement) | Document's root element.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `const`  | [currentParent](#SerializerXmlDomStreamContextcurrentParent) | Returns the current element if any or the document node.  |
| `final`  | [stream](#SerializerXmlDomStreamContextstream) | Internal stream object.  |


### Serializer.XmlDomText

This class represents text data in the parsed XML document.

#### Inherits

* [Serializer.XmlDomCharacterData](serializer.xml-dom-stream#SerializerXmlDomCharacterData)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `override` `const`  | [cloneNode](#SerializerXmlDomTextcloneNode) | Returns a copy of this node. If `deep` is `true`, the copy also includes the node... |
| `const`  | [splitText](#SerializerXmlDomTextsplitText) | Splits data at the given `offset` and returns the remainder as `Serializer.XmlDo`... |
| `const`  | [toString](#SerializerXmlDomTexttoString) | Returns the string representation of the text node.  |
| `const`  | [wholeText](#SerializerXmlDomTextwholeText) | Returns the combined data of all direct `Serializer.XmlDomText.Serializer.XmlD`... |



## Descriptions

### Serializer.XmlDomAttribute.==

`def (const self, const other)`

Returns `true` if `other` is equal to `self`; otherwise returns `false`.

### Serializer.XmlDomAttribute.attribute

`null`

### Serializer.XmlDomAttribute.cloneNode

`def (self, deep = false)`

Returns a copy of this node. If `deep` is `true`, the copy also includes
the node’s descendants. 

### Serializer.XmlDomAttribute.getLocalName

`def (const self)`

Returns the local name of the attribute.

### Serializer.XmlDomAttribute.getNamespaceUri

`def (const self)`

Returns the namespace URI of the attribute.

### Serializer.XmlDomAttribute.getNodeValue

`def (const self)`

Returns the node's meaningful value.

### Serializer.XmlDomAttribute.getOwnerElement

`def (const self)`

Returns the owner element of the attribute.

### Serializer.XmlDomAttribute.getPrefix

`def (const self)`

Returns the prefix (namespace) of the attribute.

### Serializer.XmlDomAttribute.getQualifiedName

`def (const self)`

Returns the qualified name of the attribute (prefix + name).

### Serializer.XmlDomAttribute.getTextContent

`def (const self)`

Returns the node's text content by concatenating its meaningful value
with the value of each its descendants recursively.

### Serializer.XmlDomAttribute.getValue

`def (const self)`

Returns the value of the attribute.

### Serializer.XmlDomAttribute.new

`def (self, attribute)`

Creates a new attribute from [Serializer.XmlAttribute](serializer.xml-stream#SerializerXmlAttribute) `attribute`.

`def (self, qualifiedName, value)`

Creates a new attribute with the given `qualifiedName` and `value`.

`def (self, namespaceUri, qualifiedName, value)`

Creates a new attribute with the given `namespaceUri`, `qualifiedName`
and `value`.

### Serializer.XmlDomAttribute.toString

`def (const self)`

Returns the string representation of the attribute.

### Serializer.XmlDomCData.toString

`def (const self)`

Returns the string representation of the CDATA node.

### Serializer.XmlDomCharacterData.==

`def (const self, const other)`

Returns `true` if `other` is equal to `self`; otherwise returns `false`.

### Serializer.XmlDomCharacterData.appendData

`def (self, data)`

Appends the string `data` to the stored string.

### Serializer.XmlDomCharacterData.data

`''`

Internal content data.

### Serializer.XmlDomCharacterData.deleteData

`def (self, offset, count)`

Deletes a substring of length `count` from position `offset`.

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) on error.

### Serializer.XmlDomCharacterData.getData

`def (const self)`

Returns the content of the text node.

### Serializer.XmlDomCharacterData.getNodeValue

`def (const self)`

Returns the node's meaningful value.

### Serializer.XmlDomCharacterData.getTextContent

`def (const self)`

Returns the node's text content by concatenating its meaningful value
with the value of each its descendants recursively.

### Serializer.XmlDomCharacterData.insertData

`def (self, offset, data)`

Inserts the string `data` into the stored string at position `offset`.

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) on error.

### Serializer.XmlDomCharacterData.length

`def (const self)`

Returns the length of the data.

### Serializer.XmlDomCharacterData.new

`def (self, data)`

Creates a new character node for the characters given by `data`. The
data is kept as is: no whitespace is removed.

### Serializer.XmlDomCharacterData.replaceData

`def (self, offset, count, data)`

Replaces the substring of length `count` starting at position `offset`
with the string `data`.

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) on error.

### Serializer.XmlDomCharacterData.setData

`def (self, content)`

Sets the content of the text node.

### Serializer.XmlDomCharacterData.size

`def (const self)`

Returns the length of the data.

### Serializer.XmlDomCharacterData.substringData

`def (const self, offset, count)`

Returns the substring of length `count` from position `offset`.

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) on error.

### Serializer.XmlDomComment.cloneNode

`def (self, deep = false)`

Returns a copy of this node. If `deep` is `true`, the copy also includes
the node’s descendants. 

### Serializer.XmlDomComment.toString

`def (const self)`

Returns the string representation of the comment node.

### Serializer.XmlDomDocument.adoptNode

`def (self, node)`

Moves `node` from another document and returns it.

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) on error.

### Serializer.XmlDomDocument.cloneNode

`def (self, deep = false)`

Returns a copy of this node. If `deep` is `true`, the copy also includes
the node’s descendants. 

### Serializer.XmlDomDocument.createAttribute

`def (self, qualifiedName)`

Creates a new instance of [Serializer.XmlDomAttribute](serializer.xml-dom-stream#SerializerXmlDomAttribute) with the given
`qualifiedName` for this document.

### Serializer.XmlDomDocument.createAttributeNS

`def (self, namespaceUri, qualifiedName)`

Creates a new instance of [Serializer.XmlDomAttribute](serializer.xml-dom-stream#SerializerXmlDomAttribute) with the givens
`namespaceUri` and `qualifiedName` for this document.

### Serializer.XmlDomDocument.createCDATASection

`def (self, data)`

Creates a new instance of [Serializer.XmlDomCData](serializer.xml-dom-stream#SerializerXmlDomCData) with the given `data`
for this document.

### Serializer.XmlDomDocument.createComment

`def (self, data)`

Creates a new instance of [Serializer.XmlDomComment](serializer.xml-dom-stream#SerializerXmlDomComment) with the given `data`
for this document.

### Serializer.XmlDomDocument.createDocumentFragment

`def (self)`

Creates a new instance of [Serializer.XmlDomDocument](serializer.xml-dom-stream#SerializerXmlDomDocument) for this document.

### Serializer.XmlDomDocument.createElement

`def (self, qualifiedName, attributes = Serializer.XmlAttributes ())`

Creates a new instance of [Serializer.XmlDomElement](serializer.xml-dom-stream#SerializerXmlDomElement) with the givens
`qualifiedName` and `attributes` for this document.

### Serializer.XmlDomDocument.createElementNS

`def (self, namespaceUri, qualifiedName, attributes = Serializer.XmlAttributes ())`

Creates a new instance of [Serializer.XmlDomElement](serializer.xml-dom-stream#SerializerXmlDomElement) with the givens
`namespaceUri`, `qualifiedName` and `attributes` for this document.

### Serializer.XmlDomDocument.createProcessingInstruction

`def (self, target, data)`

Creates a new instance of [Serializer.XmlDomProcessingInstruction](serializer.xml-dom-stream#SerializerXmlDomProcessingInstruction) with
the givens `target` and `data` for this document.

### Serializer.XmlDomDocument.createTextNode

`def (self, data)`

Creates a new instance of [Serializer.XmlDomText](serializer.xml-dom-stream#SerializerXmlDomText) with the given `data`
for this document.

### Serializer.XmlDomDocument.getDoctype

`def (const self)`

Returns the document type of this document.

### Serializer.XmlDomDocument.getDocumentElement

`def (const self)`

Returns the root element of the document.

### Serializer.XmlDomDocument.getElementById

`def (const self, elementId)`

Returns the first element within node’s descendants whose ID is
`elementId` or `null` if no matching element can be found.

### Serializer.XmlDomDocument.getElementsByClassName

`def (const self, classNames)`

Returns an iterator on each descendants elements of this node with all
their classes contained in `classNames`. The `classNames` parameter can
either be an array of names or a string containing each names separated
with white spaces.

### Serializer.XmlDomDocument.getElementsByTagName

`def (const self, qualifiedName)`

Returns an iterator on each top level child [Serializer.XmlDomElement](serializer.xml-dom-stream#SerializerXmlDomElement)
with a name that match `qualifiedName`.

### Serializer.XmlDomDocument.getElementsByTagNameNS

`def (const self, namespaceUri, localName)`

Returns an iterator on each top level child [Serializer.XmlDomElement](serializer.xml-dom-stream#SerializerXmlDomElement)
with a name that match `namespaceUri` and `localName`.

### Serializer.XmlDomDocument.getProcessingInstructions

`def (const self)`

Returns an iterator on each top level [Serializer.XmlDomProcessingInstruction](serializer.xml-dom-stream#SerializerXmlDomProcessingInstruction)
of the document.

### Serializer.XmlDomDocument.importNode

`def (self, node, deep = false)`

Returns a copy of `node`. If `deep` is `true`, the copy also includes the
`node`’s descendants.

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) on error.

### Serializer.XmlDomDocument.setDocumentOf

`def (const self, node)`

Sets this document as the owner document of `node` and of each of its
descendants.

### Serializer.XmlDomDocument.toString

`def (const self)`

Returns the string representation of the document.

### Serializer.XmlDomDocumentFragment.getElementById

`def (const self, elementId)`

Returns the first element within node’s descendants whose ID is
`elementId` or `null` if no matching element can be found.

### Serializer.XmlDomDocumentFragment.getTextContent

`def (const self)`

Returns the node's text content by concatenating its meaningful value
with the value of each its descendants recursively.

### Serializer.XmlDomDocumentFragment.toString

`def (const self)`

Returns the string representation of the document fragment.

### Serializer.XmlDomDtd.==

`def (const self, const other)`

Returns `true` if `other` is equal to `self`; otherwise returns `false`.

### Serializer.XmlDomDtd.cloneNode

`def (self, deep = false)`

Returns a copy of this node. If `deep` is `true`, the copy also includes
the node’s descendants. 

### Serializer.XmlDomDtd.content

`''`

Internal content data.

### Serializer.XmlDomDtd.getData

`def (const self)`

Returns the content of the DTD node.

### Serializer.XmlDomDtd.new

`def (self, content)`

Creates a new DTD node for the text given by `content`. The content is
kept as is.

### Serializer.XmlDomDtd.toString

`def (const self)`

Returns the string representation of the DTD node.

### Serializer.XmlDomElement.==

`def (const self, const other)`

Returns `true` if `other` is equal to `self`; otherwise returns `false`.

### Serializer.XmlDomElement.attributes

`null`

Internal attributes list.

### Serializer.XmlDomElement.cloneNode

`def (self, deep = false)`

Returns a copy of this node. If `deep` is `true`, the copy also includes
the node’s descendants. 

### Serializer.XmlDomElement.getAttribute

`def (const self, qualifiedName)`

Returns the value of the attribute with the given `qualifiedName` or
`null` if the element has no such attribute.

### Serializer.XmlDomElement.getAttributeNS

`def (const self, namespaceUri, localName)`

Returns the value of the attribute with the given `namespaceUri` and
`localName` or `null` if the element has no such attribute.

### Serializer.XmlDomElement.getAttributeNames

`def (const self)`

Returns an iterator on each element's attribute's qualified name.

### Serializer.XmlDomElement.getAttributeNode

`def (const self, qualifiedName)`

Returns the first attribute with the given `qualifiedName`; otherwise
`null`.

### Serializer.XmlDomElement.getAttributeNodeNS

`def (const self, namespaceUri, localName)`

Returns the first attribute with the givens `namespaceUri` and
`localName`; otherwise `null`.

### Serializer.XmlDomElement.getAttributes

`def (const self)`

Returns an instance of [Serializer.XmlAttributes](serializer.xml-stream#SerializerXmlAttributes) containing each
attributes of the element.

### Serializer.XmlDomElement.getClassList

`def (const self)`

Returns an array containing the list of values in the `class` attribute
of the element or an empty list if the element has no class name.

### Serializer.XmlDomElement.getClassName

`def (const self)`

Returns the value of the `class` attribute of the element or `none` if
the element has no class name.

### Serializer.XmlDomElement.getElementsByClassName

`def (const self, classNames)`

Returns an iterator on each descendants elements of this node with all
their classes contained in `classNames`. The `classNames` parameter can
either be an array of names or a string containing each names separated
with white spaces.

### Serializer.XmlDomElement.getElementsByTagName

`def (const self, qualifiedName)`

Returns an iterator on each direct child [Serializer.XmlDomElement](serializer.xml-dom-stream#SerializerXmlDomElement) with
a name that match `qualifiedName`.

### Serializer.XmlDomElement.getElementsByTagNameNS

`def (const self, namespaceUri, localName)`

Returns an iterator on each direct child [Serializer.XmlDomElement](serializer.xml-dom-stream#SerializerXmlDomElement) with
a name that match `namespaceUri` and `localName`.

### Serializer.XmlDomElement.getId

`def (const self)`

Returns the value of the `id` attribute of the element or `none` if the
element has no ID.

### Serializer.XmlDomElement.getLocalName

`def (const self)`

Returns the name of the tag.

### Serializer.XmlDomElement.getNamespaceUri

`def (const self)`

Returns the namespace URI of the tag.

### Serializer.XmlDomElement.getPrefix

`def (const self)`

Returns the prefix (namespace) of the tag.

### Serializer.XmlDomElement.getSlot

`def (const self)`

Returns the value of the `slot` attribute of the element or `none` if
the element has no class slot.

### Serializer.XmlDomElement.getTagName

`def (const self)`

Returns the qualified name of the tag (prefix + name).

### Serializer.XmlDomElement.getTextContent

`def (const self)`

Returns the node's text content by concatenating its meaningful value
with the value of each its descendants recursively.

### Serializer.XmlDomElement.hasAttribute

`def (const self, qualifiedName)`

Returns `true` if this element has an attribute with the given
`qualifiedName`; otherwise returns `false`.

### Serializer.XmlDomElement.hasAttributeNS

`def (const self, namespaceUri, localName)`

Returns `true` if this element has an attribute with the given
`namespaceUri` and `localName`; otherwise returns `false`.

### Serializer.XmlDomElement.hasAttributes

`def (const self)`

Returns `true` if the element has attributes; otherwise `false`. 

### Serializer.XmlDomElement.localName

`''`

Internal tag name.

### Serializer.XmlDomElement.namespaceUri

`''`

Internal tag namespace URI.

### Serializer.XmlDomElement.new

`def (self, qualifiedName)`

Creates a new element with the given `qualifiedName`.

`def (self, namespaceUri, qualifiedName)`

Creates a new element with the given `namespaceUri` and `qualifiedName`.

### Serializer.XmlDomElement.qualifiedName

`''`

Internal tag qualified name.

### Serializer.XmlDomElement.removeAttribute

`def (self, qualifiedName)`

Removes the attribute with the given `qualifiedName` from this element.

### Serializer.XmlDomElement.removeAttributeNS

`def (self, namespaceUri, localName)`

Removes the attribute with the given `namespaceUri` and `localName` from this element.

### Serializer.XmlDomElement.removeAttributeNode

`def (self, attr)`

Removes the attribute `attr` from the list and returns it. The list must
contains an attribute with the same qualified name. 

### Serializer.XmlDomElement.removeAttributeNodeNS

`def (self, attr)`

Removes the attribute `attr` from the list and returns it. The list must
contains an attribute with the same namespace URI and local name. 

### Serializer.XmlDomElement.setAttribute

`def (self, qualifiedName, value)`

Sets the value of the attribute with the given `qualifiedName` to `value`.
If no attribute was found, a new attribute is created at the end of the
list.

### Serializer.XmlDomElement.setAttributeNS

`def (self, namespaceUri, qualifiedName, value)`

Sets the value of the attribute with the given `namespaceUri` and
`qualifiedName` to `value`. If no attribute was found, a new attribute
is created at the end of the list.

### Serializer.XmlDomElement.setAttributeNode

`def (self, attr)`

Sets the attribute `attr` into the list. If an attribute with the same
qualified name is found in the list, the attribute is replaced with the
new value and the previous instance is returned; otherwise the node is
inserted at the end of the list and `null` is returned.

### Serializer.XmlDomElement.setAttributeNodeNS

`def (self, attr)`

Sets the attribute `attr` into the list. If an attribute with the same
namespace URI and local name is found in the list, the attribute is
replaced with the new value and the previous instance is returned;
otherwise the node is inserted at the end of the list and `null` is
returned.

### Serializer.XmlDomElement.toString

`def (const self)`

Returns the string representation of the element.

### Serializer.XmlDomElement.toggleAttribute

`def (self, qualifiedName)`

Toggles the attribute with the given qualifiedName`, removing it if it
is present and adding it if it is not present.

erwise false.
`

`def (self, qualifiedName, force)`

If `force` is `true`, adds an attribute with the given qualifiedName`.
`force` is `false`, removes the attribute with the given qualifiedName`.

Returns `true` if the attribute is now present; otherwise false.

### Serializer.XmlDomException.Code.ABORT_ERR

`20`

### Serializer.XmlDomException.Code.DATA_CLONE_ERR

`25`

### Serializer.XmlDomException.Code.DOMSTRING_SIZE_ERR

`2`

### Serializer.XmlDomException.Code.HIERARCHY_REQUEST_ERR

`3`

### Serializer.XmlDomException.Code.INDEX_SIZE_ERR

`1`

### Serializer.XmlDomException.Code.INUSE_ATTRIBUTE_ERR

`10`

### Serializer.XmlDomException.Code.INVALID_ACCESS_ERR

`15`

### Serializer.XmlDomException.Code.INVALID_CHARACTER_ERR

`5`

### Serializer.XmlDomException.Code.INVALID_MODIFICATION_ERR

`13`

### Serializer.XmlDomException.Code.INVALID_NODE_TYPE_ERR

`24`

### Serializer.XmlDomException.Code.INVALID_STATE_ERR

`11`

### Serializer.XmlDomException.Code.NAMESPACE_ERR

`14`

### Serializer.XmlDomException.Code.NETWORK_ERR

`19`

### Serializer.XmlDomException.Code.NOT_FOUND_ERR

`8`

### Serializer.XmlDomException.Code.NOT_SUPPORTED_ERR

`9`

### Serializer.XmlDomException.Code.NO_DATA_ALLOWED_ERR

`6`

### Serializer.XmlDomException.Code.NO_MODIFICATION_ALLOWED_ERR

`7`

### Serializer.XmlDomException.Code.QUOTA_EXCEEDED_ERR

`22`

### Serializer.XmlDomException.Code.SECURITY_ERR

`18`

### Serializer.XmlDomException.Code.SYNTAX_ERR

`12`

### Serializer.XmlDomException.Code.TIMEOUT_ERR

`23`

### Serializer.XmlDomException.Code.TYPE_MISMATCH_ERR

`17`

### Serializer.XmlDomException.Code.URL_MISMATCH_ERR

`21`

### Serializer.XmlDomException.Code.VALIDATION_ERR

`16`

### Serializer.XmlDomException.Code.WRONG_DOCUMENT_ERR

`4`

### Serializer.XmlDomException.Messages

`none`

This hash provides the messages associated to the values of
[Serializer.XmlDomException.Code](serializer.xml-dom-stream#SerializerXmlDomExceptionCode).

### Serializer.XmlDomException.Names

`none`

This hash provides the names associated to the values of
[Serializer.XmlDomException.Code](serializer.xml-dom-stream#SerializerXmlDomExceptionCode).

### Serializer.XmlDomException.code

`none`

Internal exception code.

### Serializer.XmlDomException.getCode

`def (const self)`

Returns the code of the exception or `none` if there is no code.

### Serializer.XmlDomException.getMessage

`def (const self)`

Returns the message of the exception.

### Serializer.XmlDomException.getName

`def (const self)`

Returns the name of the exception.

### Serializer.XmlDomException.message

`''`

Internal exception message.

### Serializer.XmlDomException.name

`''`

Internal exception name.

### Serializer.XmlDomException.new

`def (self, code)`

Creates a new exception context. The message is found in the
[Serializer.XmlDomException.Messages](serializer.xml-dom-stream#SerializerXmlDomExceptionMessages) hash and the name is found in the
[Serializer.XmlDomException.Names](serializer.xml-dom-stream#SerializerXmlDomExceptionNames) hash using `code`.

`def (self, name, message)`

Creates a new exception context.

`def (self, code, name, message)`

Creates a new exception context.

### Serializer.XmlDomException.toString

`def (const self)`

Returns the exception informations as a string.

### Serializer.XmlDomNamedNodeMap.!=

`def (const self, const other)`

Returns `true` if `other` is not equal to this list of attributes; otherwise
returns `false`.

Two lists are considered equal if they contain the same attributes in the
same order.

### Serializer.XmlDomNamedNodeMap.==

`def (const self, const other)`

Returns `true` if `other` is equal to this list of attributes; otherwise
returns `false`.

Two lists are considered equal if they contain the same attributes in the
same order.

### Serializer.XmlDomNamedNodeMap.attributes

`[]`

Internal attributes.

### Serializer.XmlDomNamedNodeMap.contains

`def (const self, const qualifiedName)`

Returns `true` if the list contains an attribute with the given
`qualifiedName`; otherwise returns `false`.

### Serializer.XmlDomNamedNodeMap.containsNS

`def (const self, namespaceUri, const localName)`

Returns `true` if the list contains an attribute with the givens
`namespaceUri` and `localName`; otherwise returns `false`.

### Serializer.XmlDomNamedNodeMap.getNamedItem

`def (const self, const qualifiedName)`

Returns the first attribute with the given `qualifiedName`; otherwise
`null`.

### Serializer.XmlDomNamedNodeMap.getNamedItemNS

`def (const self, namespaceUri, const localName)`

Returns the first attribute with the givens `namespaceUri` and
`localName`; otherwise `null`.

### Serializer.XmlDomNamedNodeMap.in

`def (const self, const qualifiedName)`

Returns `true` if the list contains an attribute with the given
`qualifiedName`; otherwise returns `false`.

`def (const self)`

Returns an `iterator` on each attribute of the list.

### Serializer.XmlDomNamedNodeMap.indexOf

`def (const self, const qualifiedName)`

Returns the index position of the first attribute with the given
`qualifiedName`. Returns `none` if no element matched.

### Serializer.XmlDomNamedNodeMap.indexOfNS

`def (const self, const namespaceUri, const localName)`

Returns the index position of the first attribute with the givens
`namespaceUri` and `localName`. Returns `none` if no element matched.

### Serializer.XmlDomNamedNodeMap.isEmpty

`def (const self)`

Returns `true` if the list is empty; otherwise returns `false`.

### Serializer.XmlDomNamedNodeMap.item

`def (const self, index)`

Returns the attribute at the given `index` in the list or `null` if no
attribute can be found.

### Serializer.XmlDomNamedNodeMap.length

`def (const self)`

Returns the number of attributes in the list.

### Serializer.XmlDomNamedNodeMap.new

`def (self)`

Creates a new attribute list.

### Serializer.XmlDomNamedNodeMap.removeNamedItem

`def (self, const qualifiedName)`

Removes the first attribute with the given `qualifiedName` and returns
it. Returns `null` if no attribute matched.

### Serializer.XmlDomNamedNodeMap.removeNamedItemNS

`def (self, const namespaceUri, const localName)`

Removes the first attribute with the givens `namespaceUri` and
`localName` and returns it. Returns `null` if no attribute matched.

### Serializer.XmlDomNamedNodeMap.setNamedItem

`def (self, attr)`

Sets the attribute `attr` into the list. If an attribute with the same
qualified name is found in the list, the attribute is replaced with the
new value and the previous instance is returned; otherwise the node is
inserted at the end of the list and `null` is returned.

### Serializer.XmlDomNamedNodeMap.setNamedItemNS

`def (self, attr)`

Sets the attribute `attr` into the list. If an attribute with the same
namespace URI and local name is found in the list, the attribute is
replaced with the new value and the previous instance is returned;
otherwise the node is inserted at the end of the list and `null` is
returned.

### Serializer.XmlDomNamedNodeMap.size

`def (const self)`

Returns the number of attributes in the list.

### Serializer.XmlDomNamedNodeMap.toString

`def (const self)`

Returns the string representation of the attribute list.

### Serializer.XmlDomNode.!=

`def (const self, const other)`

Returns `false` if `other` is equal to `self`; otherwise returns `true`.

### Serializer.XmlDomNode.==

`def (const self, const other)`

Returns `true` if `other` is equal to `self`; otherwise returns `false`.

### Serializer.XmlDomNode.appendChild

`def (self, node)`

Appends `node` at the end of this node.

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) on error.

### Serializer.XmlDomNode.checkChild

`def (const self, node)`

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) if `node` can not be a child of
this node.

### Serializer.XmlDomNode.children

`[]`

Internal child node list.

### Serializer.XmlDomNode.cloneNode

`def (self, deep = false)`

Returns a copy of this node. If `deep` is `true`, the copy also includes
the node’s descendants. 

### Serializer.XmlDomNode.contains

`def (const self, const other)`

### Serializer.XmlDomNode.document

`null`

Internal document node.

### Serializer.XmlDomNode.findRecursive

`def (const self, predicate)`

Returns the first node where `predicate` returns `true` for the node. The
nodes are searched recursively in this node's children. If no matching
node can be found `none` is returned.

### Serializer.XmlDomNode.getChildNodes

`def (const self)`

Returns an array containing the children nodes of this node.

### Serializer.XmlDomNode.getFirstChild

`def (const self)`

Returns the first child of this node of this node or `null` id the node
has no children.

### Serializer.XmlDomNode.getLastChild

`def (const self)`

Returns the last child of this node of this node or `null` id the node
has no children.

### Serializer.XmlDomNode.getNextSibling

`def (const self)`

Returns the next sibling in the document tree or `null`.

### Serializer.XmlDomNode.getNodeValue

`def (const self)`

Returns the node's meaningful value.

### Serializer.XmlDomNode.getOwnerDocument

`def (const self)`

Returns the document to which this node belongs.

### Serializer.XmlDomNode.getParentNode

`def (const self)`

Returns the parent node. If this node has no parent, `null` is returned.

### Serializer.XmlDomNode.getPreviousSibling

`def (const self)`

Returns the previous sibling in the document tree or `null`.

### Serializer.XmlDomNode.getRootNode

`def (const self, composed = false)`

Returns the root node of this node. If `composed` is `true`, the root node
may be the first instance of [Serializer.XmlDomDocumentFragment](serializer.xml-dom-stream#SerializerXmlDomDocumentFragment) containing
the node; otherwise the root node is the first node whose parent is `null`.

### Serializer.XmlDomNode.getTextContent

`def (const self)`

Returns the node's text content by concatenating its meaningful value
with the value of each its descendants recursively.

### Serializer.XmlDomNode.hasChildNodes

`def (const self)`

Returns `true` if the node has children; otherwise returns `false`.

### Serializer.XmlDomNode.in

`def (const self, const node)`

Returns `true` if this node contains `node`; otherwise returns
`false`.

`def (const self)`

Returns an iterator on each direct children nodes of this node.

### Serializer.XmlDomNode.indexOfNode

`def (const self, % node)`

Returns the index of `node` in the children of this node, compared by
identity, or `none` if `node` is not a child of this node.

### Serializer.XmlDomNode.insert

`def (self, index, node)`

Inserts the node `node` at the index given by `index`. If `index` is
negative, the position is relative to the end of this node.

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) on error.

### Serializer.XmlDomNode.insertBefore

`def (self, node, child = none)`

Inserts `node` before `child` in this node. If `child` is `none`, the
is inserted as the first child element.

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) on error.

### Serializer.XmlDomNode.isEqualNode

`def (const self, const other)`

Returns `true` is `self` and `other` are equals nodes (i.e `self` and
`other` have the same properties); otherwise returns `false`.

### Serializer.XmlDomNode.isSameNode

`def (const self, const other)`

Returns `true` is `self` and `other` are the same node (i.e `self` is
`other`); otherwise returns `false`.

### Serializer.XmlDomNode.normalize

`def (self)`

Removes empty exclusive Text nodes and concatenates the data of remaining
contiguous exclusive Text nodes into the first of their nodes.

### Serializer.XmlDomNode.parent

`null`

Internal parent node.

### Serializer.XmlDomNode.parentElement

`def (const self)`

Returns the parent node if it is an instance of [Serializer.XmlDomElement](serializer.xml-dom-stream#SerializerXmlDomElement);
otherwise returns `null`.

### Serializer.XmlDomNode.remove

`def (self, index)`

Removes the node at the given `index` from this node.

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) on error.

### Serializer.XmlDomNode.removeChild

`def (self, node)`

Removes `node` from this node.

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) on error.

### Serializer.XmlDomNode.replace

`def (self, index, node)`

Replaces the node at the given `index` with `node` in this node.

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) on error.

### Serializer.XmlDomNode.replaceChild

`def (self, node, child)`

Replaces the `child` node with `node` in this node.

Raises [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException) on error.

### Serializer.XmlDomProcessingInstruction.==

`def (const self, const other)`

Returns `true` if `other` is equal to `self`; otherwise returns `false`.

### Serializer.XmlDomProcessingInstruction.attributes

`none`

Internal attributes list.

### Serializer.XmlDomProcessingInstruction.cloneNode

`def (self, deep = false)`

Returns a copy of this node. If `deep` is `true`, the copy also includes
the node’s descendants. 

### Serializer.XmlDomProcessingInstruction.getAttribute

`def (const self, qualifiedName)`

Returns the attribute with the given `qualifiedName`.

### Serializer.XmlDomProcessingInstruction.getAttributes

`def (const self)`

Returns an instance of [Serializer.XmlAttributes](serializer.xml-stream#SerializerXmlAttributes) containing each
attributes of the processing instruction data or `none` if the data is
not an attribute list.

### Serializer.XmlDomProcessingInstruction.getTarget

`def (const self)`

Returns the target name of the processing instruction.

### Serializer.XmlDomProcessingInstruction.hasAttribute

`def (const self, qualifiedName)`

Returns `true` if this element has an attribute with the given
`qualifiedName`; otherwise returns `false`.

### Serializer.XmlDomProcessingInstruction.new

`def (self, target, data)`

Creates a new processing instruction with the given `name` target name
and `data` attribute list.

### Serializer.XmlDomProcessingInstruction.removeAttribute

`def (self, qualifiedName)`

Removes the attribute with the given `qualifiedName` from this element.

### Serializer.XmlDomProcessingInstruction.setAttribute

`def (self, qualifiedName, value)`

Sets the value of the attribute with the given `qualifiedName` to `value`.
If no attribute was found, a new attribute is created at the end of the
list.

### Serializer.XmlDomProcessingInstruction.setTarget

`def (self, target)`

Sets the target name of the processing instruction.

### Serializer.XmlDomProcessingInstruction.target

`''`

Internal target name.

### Serializer.XmlDomProcessingInstruction.toString

`def (const self)`

Returns the string representation of the processing instruction.

### Serializer.XmlDomStream.Context.currentElement

`none`

Current element.

### Serializer.XmlDomStream.Context.currentParent

`def (const self)`

Returns the current element if any or the document node.

### Serializer.XmlDomStream.Context.document

`none`

Current document node.

### Serializer.XmlDomStream.Context.documentType

`none`

Document's type definition.

### Serializer.XmlDomStream.Context.new

`def (self, stream)`

Creates a new parsing context.

### Serializer.XmlDomStream.Context.onCData

`def (self, content)`

Creates a new [Serializer.XmlDomCData](serializer.xml-dom-stream#SerializerXmlDomCData) node into the context. If the
node was not correctly inserted into the context, an instance of
[Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument) is raised.

### Serializer.XmlDomStream.Context.onCharacters

`def (self, content)`

Creates a new [Serializer.XmlDomCharacterData](serializer.xml-dom-stream#SerializerXmlDomCharacterData) node into the context.
If the node was not correctly inserted into the context, an instance
of [Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument) is raised.

### Serializer.XmlDomStream.Context.onComment

`def (self, content)`

Creates a new [Serializer.XmlDomComment](serializer.xml-dom-stream#SerializerXmlDomComment) node into the context.

### Serializer.XmlDomStream.Context.onDtd

`def (self, content)`

Creates a new [Serializer.XmlDomDtd](serializer.xml-dom-stream#SerializerXmlDomDtd) node into the context. If the
node was not correctly inserted into the context, an instance of
[Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument) is raised.

### Serializer.XmlDomStream.Context.onEndDocument

`def (self)`

Finalize the [Serializer.XmlDomDocument](serializer.xml-dom-stream#SerializerXmlDomDocument) node of the context. If all
the elements were not correctly closed, an instance of
[Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument) is raised.

### Serializer.XmlDomStream.Context.onEndElement

`def (self, namespaceUri, localName, qualifiedName)`

Finalize the last pushed [Serializer.XmlDomElement](serializer.xml-dom-stream#SerializerXmlDomElement) of the context.
If the closed element does not match the last pushed element, an
instance of [Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument) is raised.

### Serializer.XmlDomStream.Context.onProcessingInstruction

`def (self, name, attributes)`

Creates a new [Serializer.XmlDomProcessingInstruction](serializer.xml-dom-stream#SerializerXmlDomProcessingInstruction) node into the
context. If the node can not correctly be inserted into the context,
an instance of [Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument) is raised.

### Serializer.XmlDomStream.Context.onStartDocument

`def (self)`

Creates a new [Serializer.XmlDomDocument](serializer.xml-dom-stream#SerializerXmlDomDocument) node into the context.

### Serializer.XmlDomStream.Context.onStartElement

`def (self, namespaceUri, localName, qualifiedName, attributes)`

Creates a new [Serializer.XmlDomElement](serializer.xml-dom-stream#SerializerXmlDomElement) node and push it in the context.

### Serializer.XmlDomStream.Context.parentElements

`[]`

Parent elements stack.

### Serializer.XmlDomStream.Context.rootElement

`none`

Document's root element.

### Serializer.XmlDomStream.Context.stream

`null`

Internal stream object.

### Serializer.XmlDomStream.context

`null`

Internal context object.

### Serializer.XmlDomStream.new

`def (self, stream)`

Creates a new stream for reading and writing data using `stream`.

### Serializer.XmlDomStream.read

`def (self)`

Reads the content of the stream and return it as an instance of
[Serializer.XmlDomDocument](serializer.xml-dom-stream#SerializerXmlDomDocument). If the content of the stream is not a valid
XML, an instance of [Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument) is raised.

### Serializer.XmlDomStream.write

`def (self, data)`

Writes the XML described by `data` to the stream. The XML will be adapted
to match the configuration sets by [setIndented](setIndented) and
[setAutoClosing](setAutoClosing). Returns `true` if all the data have been correctly
wrote; otherwise returns `false`.  If the content of the `data` is not a
valid XML, an instance of [Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument) is
raised.

### Serializer.XmlDomText.cloneNode

`def (self, deep = false)`

Returns a copy of this node. If `deep` is `true`, the copy also includes
the node’s descendants. 

### Serializer.XmlDomText.splitText

`def (self, offset)`

Splits data at the given `offset` and returns the remainder as
[Serializer.XmlDomText](serializer.xml-dom-stream#SerializerXmlDomText) node. 

### Serializer.XmlDomText.toString

`def (const self)`

Returns the string representation of the text node.

### Serializer.XmlDomText.wholeText

`def (const self)`

Returns the combined data of all direct [Serializer.XmlDomText](serializer.xml-dom-stream#SerializerXmlDomText) node
siblings.

