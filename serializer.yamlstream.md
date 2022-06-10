# Module

`load serializer.yamlstream`


This module provides the [[YamlStream|serializer.yamlstream#YamlStream]] class which allow to read and write YAML
documents.


# Classes

## YamlAlias


This class represents a YAML *alias*. An *alias* node is denoted by the `*`
indicator. The alias refers to the most recent preceding node having the same
anchor.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [anchor](#YamlAliasanchor) | Internal anchor. |
| `+` `const`  | [data](#YamlAliasdata) | Returns the data of the referenced node.  |
| `-`  | [document](#YamlAliasdocument) | Internal document. |
| `+` `const`  | [new](#YamlAliasnew) | Creates a new alias node. The `document` parameter must be the instance of Ya... |
| `+` `const`  | [node](#YamlAliasnode) | Returns the referenced node.  |
| `+` `const`  | [toString](#YamlAliastoString) | Returns the string representation of the alias.  |

## YamlComment


This class represents a YAML *comment*.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [content](#YamlCommentcontent) | Internal content text. |
| `+` `const`  | [new](#YamlCommentnew) | Creates a new comment for the content described by `content` . If the `conte`... |
| `+` `const`  | [toString](#YamlCommenttoString) | Returns the string representation of the comment.  |

## YamlDirective


This class represents a YAML directive. Each document may be associated with
a set of directives. A directive has a name and an optional sequence of
parameters.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [comment](#YamlDirectivecomment) | Internal comment. |
| `+` `const`  | [getComment](#YamlDirectivegetComment) | Returns the comment associated to the directive or `none` if no comment were ... |
| `+` `const`  | [getName](#YamlDirectivegetName) | Returns the name of the directive.  |
| `+` `const`  | [getParameters](#YamlDirectivegetParameters) | Returns the parameters sequence of the directive.  |
| `-`  | [name](#YamlDirectivename) | Internal directive name. |
| `+` `const`  | [new](#YamlDirectivenew) | Creates a new directive with the given `name` name and `parameters` parameter... |
| `-`  | [parameters](#YamlDirectiveparameters) | Internal parameters set. |
| `+` `const`  | [setComment](#YamlDirectivesetComment) | Sets the comment associated to the directive.  |
| `+` `const`  | [toString](#YamlDirectivetoString) | Returns the string representation of the processing instruction.  |

## YamlDocument


This class represents a YAML document. A YAML document starts with the
sequence `---` and ends with an optional sequence `...` or with the begining
of the next document or the end of the stream. Each document is completely
independent from the rest.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [aliases](#YamlDocumentaliases) | Internal aliases. |
| `+` `const`  | [append](#YamlDocumentappend) | Appends `node` at the end of the document.  |
| `-`  | [comments](#YamlDocumentcomments) | Internal comment. |
| `+` `const`  | [data](#YamlDocumentdata) | Returns the content of the document as a sequence of hashes and arrays corres... |
| `+` `const`  | [getAlias](#YamlDocumentgetAlias) | Returns the alias target of the `anchor` anchor.  |
| `+` `const`  | [getRootNode](#YamlDocumentgetRootNode) | Returns the root node of the document.  |
| `+` `const`  | [isEmpty](#YamlDocumentisEmpty) | Returns `true` if the document is empty; otherwise returns `false` .  |
| `+` `const`  | [remove](#YamlDocumentremove) | Removes `node` from the document.  |
| `-`  | [root](#YamlDocumentroot) | Internal root node. |
| `+` `const`  | [setAlias](#YamlDocumentsetAlias) | Sets the alias target of the `anchor` anchor to `node` .  |
| `+` `const`  | [setRootNode](#YamlDocumentsetRootNode) | Sets the root node of the document.  |
| `+` `const`  | [toString](#YamlDocumenttoString) | Returns the string representation of the document.  |

## YamlMapping


This class represents a YAML mapping. The content of a *mapping* node is an
unordered set of *key/value* node pairs, with the restriction that each of
the keys is unique. YAML places no further restrictions on the nodes. In
particular, keys may be arbitrary nodes, the same node may be used as the
value of several key/value pairs and a mapping could even contain itself as
a key or a value.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [children](#YamlMappingchildren) | Internal child node mapping. |
| `+` `const`  | [clear](#YamlMappingclear) | Resets the mapping.  |
| `+` `const`  | [data](#YamlMappingdata) | Returns the content of the mapping as a sequence of hashes and arrays corresp... |
| `+` `const`  | [in](#YamlMappingin) | Returns `true` if the mapping contains `key` ; otherwise returns `false` .  |
| `+` `const`  | [insert](#YamlMappinginsert) | Inserts the node `node` with the key given by `key` . If `key` is already con... |
| `+` `const`  | [isEmpty](#YamlMappingisEmpty) | Returns `true` if the mapping is empty; otherwise returns `false` .  |
| `+` `const`  | [new](#YamlMappingnew) | Creates a new empty mapping node.  |
| `+` `const`  | [remove](#YamlMappingremove) | Removes `key` and the associated value from the document.  |
| `+` `const`  | [size](#YamlMappingsize) | Returns the number of elements in the mapping.  |
| `+` `const`  | [toHash](#YamlMappingtoHash) | Returns the content of the mapping as a sequence of hashes and arrays corresp... |
| `+` `const`  | [toString](#YamlMappingtoString) | Returns the string representation of the mapping for the indentation level gi... |

## YamlScalar


This class represents a YAML scalar. The content of a *scalar* node is an
opaque datum that can be presented as a series of zero or more Unicode
characters.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [!=](#YamlScalar-1) | Returns `false` if `other` is the same node than `self` ; otherwise returns ... |
| `+` `const`  | [==](#YamlScalar-2) | Returns `true` if `other` is the same node than `self` ; otherwise returns ``... |
| `+` `const`  | [data](#YamlScalardata) | Returns the content of the scalar as an instance of string, number, boolean, ... |
| `+` `const`  | [getTag](#YamlScalargetTag) | Returns the YamlTag of the node.  |
| `+` `const`  | [new](#YamlScalarnew) | Creates a new empty scalar node.  |
| `+` `const`  | [setTag](#YamlScalarsetTag) | Sets the YamlTag of the node.  |
| `-`  | [tag](#YamlScalartag) | Internal tag. |
| `+` `const`  | [toCanonicalForm](#YamlScalartoCanonicalForm) | Returns the string representation of the scalar in its *canonical form*.  |
| `+` `const`  | [toString](#YamlScalartoString) | Returns the string representation of the scalar.  |
| `-`  | [value](#YamlScalarvalue) | Internal value. |

## YamlSequence


This class represents a YAML *sequence*. The content of a sequence node is
an ordered series of zero or more nodes. In particular, a sequence may
contain the same node more than once. It could even contain itself.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [append](#YamlSequenceappend) | Appends `node` at the end of the sequence.  |
| `-`  | [children](#YamlSequencechildren) | Internal child node sequence. |
| `+` `const`  | [clear](#YamlSequenceclear) | Resets the sequence.  |
| `+` `const`  | [data](#YamlSequencedata) | Returns the content of the sequence as a sequence of hashes and arrays corres... |
| `+` `const`  | [in](#YamlSequencein) | Returns `true` if the sequence contains `node` ; otherwise returns `false` .  |
| `+` `const`  | [indexOf](#YamlSequenceindexOf) | Returns the index of the node `node` if contained in the sequence; otherwise ... |
| `+` `const`  | [insert](#YamlSequenceinsert) | Inserts the node `node` at the index given by `index` . If `index` is negativ... |
| `+` `const`  | [isEmpty](#YamlSequenceisEmpty) | Returns `true` if the sequence is empty; otherwise returns `false` .  |
| `+` `const`  | [lastIndexOf](#YamlSequencelastIndexOf) | Returns the index of the node `node` if contained in the sequence; otherwise ... |
| `+` `const`  | [new](#YamlSequencenew) | Creates a new empty sequence node.  |
| `+` `const`  | [remove](#YamlSequenceremove) | Removes `node` from the sequence.  |
| `+` `const`  | [size](#YamlSequencesize) | Returns the number of nodes in the sequence.  |
| `+` `const`  | [toArray](#YamlSequencetoArray) | Returns the content of the sequence as a sequence of hashes and arrays corres... |
| `+` `const`  | [toString](#YamlSequencetoString) | Returns the string representation of the sequence for the indentation level g... |

## YamlStream


This class class provides a way to read and write YAML documents.


### Inherits

* [[DocumentStream|serializer.documentstream#DocumentStream]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [<<](#YamlStream-1) | Writes the content of `data` to the stream using the write function, then ret... |
| `+` `const`  | [>>](#YamlStream-2) | Reads an object from the stream and stores it in `data` , then returns a refe... |
| `-` `class` | [Parser](#YamlStreamParser) | This class provides a parser to convert a YAML stream to objects.  |
| `+` `const`  | [read](#YamlStreamread) | Reads the content of the stream and return it as an instance of YamlDocument.... |
| `+` `const`  | [write](#YamlStreamwrite) | Writes the content of `data` to the stream.  |

## YamlStream.Parser


This class provides a parser to convert a YAML stream to objects.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [c](#YamlStreamParserc) | Internal last read character. |
| `-` `const`  | [discardToken](#YamlStreamParserdiscardToken) | Discards the last token that was read. The same token will then be returned b... |
| `-`  | [discarded](#YamlStreamParserdiscarded) | Internal discarded state. |
| `-`  | [document](#YamlStreamParserdocument) | Internal current document node. |
| `-` `const`  | [getColumnNumber](#YamlStreamParsergetColumnNumber) | Returns the input stream current column number.  |
| `-` `const`  | [getLineNumber](#YamlStreamParsergetLineNumber) | Returns the input stream current line number.  |
| `+` `const`  | [new](#YamlStreamParsernew) | Creates a new parser on the stream given by `stream` .  |
| `-` `const`  | [nextChar](#YamlStreamParsernextChar) | Returns the next character of the stream.  |
| `-` `const`  | [nextToken](#YamlStreamParsernextToken) | Returns the next token of the stream. A token is a character that does not ma... |
| `+` `const`  | [parse](#YamlStreamParserparse) | Returns an instance of YamlDocument corresponding to the next YAML document i... |
| `-` `const`  | [parseBlockString](#YamlStreamParserparseBlockString) | Reads the content of a YAML block string. An instance of DocumentStream.Inval... |
| `-` `const`  | [parseDocument](#YamlStreamParserparseDocument) | Reads the content of a document. Returns an instance of YamlDocument correspo... |
| `-` `const`  | [parseDoubleQuotedString](#YamlStreamParserparseDoubleQuotedString) | Reads the content of a YAML double quoted string. An instance of DocumentStre... |
| `-` `const`  | [parseInlineMapping](#YamlStreamParserparseInlineMapping) | Reads the content of a YAML inline mapping. An instance of DocumentStream.Inv... |
| `-` `const`  | [parseInlineSequence](#YamlStreamParserparseInlineSequence) | Reads the content of a YAML inline sequence. An instance of DocumentStream.In... |
| `-` `const`  | [parseMapping](#YamlStreamParserparseMapping) | Reads the content of a YAML mapping. An instance of DocumentStream.InvalidDoc... |
| `-` `const`  | [parseMergedMapping](#YamlStreamParserparseMergedMapping) | Reads the content of a YAML merged mapping. An instance of DocumentStream.Inv... |
| `-` `const`  | [parseNewLine](#YamlStreamParserparseNewLine) | Reads the content of a new line. An instance of DocumentStream.InvalidDocumen... |
| `-` `const`  | [parseNode](#YamlStreamParserparseNode) | Reads the content of a YAML node. An instance of DocumentStream.InvalidDocume... |
| `-` `const`  | [parseSequence](#YamlStreamParserparseSequence) | Reads the content of a YAML sequence. An instance of DocumentStream.InvalidDo... |
| `-` `const`  | [parseSingleQuotedString](#YamlStreamParserparseSingleQuotedString) | Reads the content of a YAML single quoted string. An instance of DocumentStre... |
| `-` `const`  | [parseStream](#YamlStreamParserparseStream) | Begins the parsin of the stream. Returns an instance of YamlDirective corresp... |
| `-` `const`  | [parseUnquotedString](#YamlStreamParserparseUnquotedString) | Reads the content of a YAML unquoted string. An instance of DocumentStream.In... |
| `-` `const`  | [readUntil](#YamlStreamParserreadUntil) | Reads data from the stream until `delim` is found, and returns it. The read i... |
| `-`  | [stream](#YamlStreamParserstream) | Internal stream object. |
| `-` `const`  | [yamlToScalar](#YamlStreamParseryamlToScalar) | Converts an identifier to an instance of YamlScalar.  |

## YamlTag


This class represents a YAML *tag*. The *tag* property identifies the type
of the native data structure presented by the node. A tag is denoted by the
`!` indicator.

Default available tags are `null` , `bool` , `int` , `float` , `str` , `map` ,
`seq` , `binary` and `timestamp` .


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `class` | [InvalidTag](#YamlTagInvalidTag) | This class provides the context of an invalid tag exception.  |
| `+` `const`  | [convert](#YamlTagconvert) | Returns the data of the value identified `identifier` converted using the des... |
| `-` `@`  | [g_converters](#YamlTagg_converters) | Internal conversion functions. |
| `+` `const`  | [getName](#YamlTaggetName) | Returns the name of the tag.  |
| `-`  | [name](#YamlTagname) | Internal type name. |
| `+` `const`  | [new](#YamlTagnew) | Creates a new tag property for the type described by `type` . If the `type` p... |
| `+` `@` `const`  | [registerType](#YamlTagregisterType) | Register a custom tag name identified by `type_name` . The `converter` must b... |
| `+` `const`  | [toString](#YamlTagtoString) | Returns the string representation of the tag.  |

## YamlTag.InvalidTag


This class provides the context of an invalid tag exception.


### Inherits

* [[Exception|exception.exception#Exception]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [getTag](#YamlTagInvalidTaggetTag) | Returns the tag that raised the error.  |
| `+` `const`  | [new](#YamlTagInvalidTagnew) | Create a new instance of the exception for the given `tag` .  |
| `+` `const`  | [show](#YamlTagInvalidTagshow) | Show the exception context.  |
| `-`  | [tag](#YamlTagInvalidTagtag) | Internal tag. |


# Descriptions

## YamlAlias.anchor

`''`

Internal anchor.

## YamlAlias.data

`def (const self)`


Returns the data of the referenced node.


## YamlAlias.document

`null`

Internal document.

## YamlAlias.new

`def (self, document, anchor)`


Creates a new alias node. The `document` parameter must be the instance
of [[YamlDocument|serializer.yamlstream#YamlDocument]] that contains the anchor. The `anchor` parameter must
be the anchor used by the alias.


## YamlAlias.node

`def (const self)`


Returns the referenced node.


## YamlAlias.toString

`def (const self)`


Returns the string representation of the alias.


## YamlComment.content

`''`

Internal content text.

## YamlComment.new

`def (self, content)`


Creates a new comment for the content described by `content` .

If the `content` parameter is an instance of [[YamlComment|serializer.yamlstream#YamlComment]], this instance
is returned; otherwise `content` is cast to string to get the text of the
comment.


## YamlComment.toString

`def (const self, level = 0)`


Returns the string representation of the comment.


## YamlDirective.comment

`none`

Internal comment.

## YamlDirective.getComment

`def (const self)`


Returns the comment associated to the directive or `none` if no comment
were specified.


## YamlDirective.getName

`def (const self)`


Returns the name of the directive.


## YamlDirective.getParameters

`def (const self)`


Returns the parameters sequence of the directive.


## YamlDirective.name

`''`

Internal directive name.

## YamlDirective.new

`def (self, name, parameters)`


Creates a new directive with the given `name` name and `parameters`
parameters sequence.


## YamlDirective.parameters

`[]`

Internal parameters set.

## YamlDirective.setComment

`def (self, comment)`


Sets the comment associated to the directive.


## YamlDirective.toString

`def (const self)`


Returns the string representation of the processing instruction.


## YamlDocument.aliases

`{}`

Internal aliases.

## YamlDocument.append

`def (self, node)`


Appends `node` at the end of the document.


## YamlDocument.comments

`[]`

Internal comment.

## YamlDocument.data

`def (const self)`


Returns the content of the document as a sequence of hashes and arrays
corresponding to the YAML mappings and sequences.


## YamlDocument.getAlias

`def (const self, anchor)`


Returns the alias target of the `anchor` anchor.


## YamlDocument.getRootNode

`def (const self)`


Returns the root node of the document.


## YamlDocument.isEmpty

`def (const self)`


Returns `true` if the document is empty; otherwise returns `false` .


## YamlDocument.remove

`def (self, node)`


Removes `node` from the document.


## YamlDocument.root

`none`

Internal root node.

## YamlDocument.setAlias

`def (self, anchor, node)`


Sets the alias target of the `anchor` anchor to `node` .


## YamlDocument.setRootNode

`def (self, node)`


Sets the root node of the document.


## YamlDocument.toString

`def (const self)`


Returns the string representation of the document.


## YamlMapping.children

`{}`

Internal child node mapping.

## YamlMapping.clear

`def (self)`


Resets the mapping.


## YamlMapping.data

`def (const self)`


Returns the content of the mapping as a sequence of hashes and arrays
corresponding to the YAML mappings and sequences.


## YamlMapping.in

`def (const self, const key)`


Returns `true` if the mapping contains `key` ; otherwise returns
`false` .


`def (const self)`


Returns an iterator on each elements in the mapping.


## YamlMapping.insert

`def (self, key, node)`


Inserts the node `node` with the key given by `key` . If `key` is
already contained in the mapping, the associated value is updated.


## YamlMapping.isEmpty

`def (const self)`


Returns `true` if the mapping is empty; otherwise returns `false` .


## YamlMapping.new

`def (self)`


Creates a new empty mapping node.


`def (self, content)`


Creates a new mapping node for the mapping given by `content` .


## YamlMapping.remove

`def (self, key)`


Removes `key` and the associated value from the document.


## YamlMapping.size

`def (const self)`


Returns the number of elements in the mapping.


## YamlMapping.toHash

`def (const self)`


Returns the content of the mapping as a sequence of hashes and arrays
corresponding to the YAML mappings and sequences.


## YamlMapping.toString

`def (const self, level = 0)`


Returns the string representation of the mapping for the indentation
level given by `level` .


## YamlScalar.!=

`def (const self, const other)`


Returns `false` if `other` is the same node than `self` ; otherwise
returns `true` .


## YamlScalar.==

`def (const self, const other)`


Returns `true` if `other` is the same node than `self` ; otherwise returns
`false` .


## YamlScalar.data

`def (const self)`


Returns the content of the scalar as an instance of string, number,
boolean, [[System.Date|system.date#SystemDate]] or `null` corresponding to the YAML value. If an
instance of [[YamlTag|serializer.yamlstream#YamlTag]] is associated to the node, this instance is used
to convert the value to the expected type.


## YamlScalar.getTag

`def (const self)`


Returns the [[YamlTag|serializer.yamlstream#YamlTag]] of the node.


## YamlScalar.new

`def (self)`


Creates a new empty scalar node.


`def (self, value, tag = none)`


Creates a new scalar node for the value given by `value` . If `tag` is a
valid [[YamlTag|serializer.yamlstream#YamlTag]] instance, this tag is used to convert the value to the
expected type.


## YamlScalar.setTag

`def (const self, tag)`


Sets the [[YamlTag|serializer.yamlstream#YamlTag]] of the node.


## YamlScalar.tag

`none`

Internal tag.

## YamlScalar.toCanonicalForm

`def (const self)`


Returns the string representation of the scalar in its *canonical form*.


## YamlScalar.toString

`def (const self)`


Returns the string representation of the scalar.


## YamlScalar.value

`none`

Internal value.

## YamlSequence.append

`def (self, node)`


Appends `node` at the end of the sequence.


## YamlSequence.children

`[]`

Internal child node sequence.

## YamlSequence.clear

`def (self)`


Resets the sequence.


## YamlSequence.data

`def (const self)`


Returns the content of the sequence as a sequence of hashes and arrays
corresponding to the YAML mappings and sequences.


## YamlSequence.in

`def (const self, const node)`


Returns `true` if the sequence contains `node` ; otherwise returns
`false` .


`def (const self)`


Returns an iterator on each nodes of the sequence.


## YamlSequence.indexOf

`def (const self, node)`


Returns the index of the node `node` if contained in the sequence;
otherwise returns `none` . Searching forward from index position `0` .


`def (const self, node, from)`


Returns the index of the node `node` if contained in the sequence;
otherwise returns `none` . Searching forward from index position `from` .


## YamlSequence.insert

`def (self, index, node)`


Inserts the node `node` at the index given by `index` . If `index` is
negative, the position is relative to the end of the sequence.


## YamlSequence.isEmpty

`def (const self)`


Returns `true` if the sequence is empty; otherwise returns `false` .


## YamlSequence.lastIndexOf

`def (const self, node)`


Returns the index of the node `node` if contained in the sequence;
otherwise returns `none` . Searching backward from the end of the
sequence.


`def (const self, node, from)`


Returns the index of the node `node` if contained in the sequence;
otherwise returns `none` . Searching backward from index position `from` .


## YamlSequence.new

`def (self)`


Creates a new empty sequence node.


`def (self, content)`


Creates a new sequence node for the sequence given by `content` .


## YamlSequence.remove

`def (self, node)`


Removes `node` from the sequence.


## YamlSequence.size

`def (const self)`


Returns the number of nodes in the sequence.


## YamlSequence.toArray

`def (const self)`


Returns the content of the sequence as a sequence of hashes and arrays
corresponding to the YAML mappings and sequences.


## YamlSequence.toString

`def (const self, level = 0)`


Returns the string representation of the sequence for the indentation
level given by `level` .


## YamlStream.<<

`def (self, data)`


Writes the content of `data` to the stream using the [write](#YamlStreamwrite)
function, then returns a reference to the stream.


## YamlStream.>>

`def (self, data)`


Reads an object from the stream and stores it in `data` , then returns a
reference to the stream.


## YamlStream.Parser.c

`none`

Internal last read character.

## YamlStream.Parser.discardToken

`def (self)`


Discards the last token that was read. The same token will then be
returned by the next call to [nextToken](#YamlStreamParsernextToken).


## YamlStream.Parser.discarded

`false`

Internal discarded state.

## YamlStream.Parser.document

`none`

Internal current document node.

## YamlStream.Parser.getColumnNumber

`def (const self)`


Returns the input stream current column number.


## YamlStream.Parser.getLineNumber

`def (const self)`


Returns the input stream current line number.


## YamlStream.Parser.new

`def (self, stream)`


Creates a new parser on the stream given by `stream` .


## YamlStream.Parser.nextChar

`def (self)`


Returns the next character of the stream.


## YamlStream.Parser.nextToken

`def (self)`


Returns the next token of the stream. A token is a character that does
not match the `/\s/` regex.


## YamlStream.Parser.parse

`def (self)`


Returns an instance of [[YamlDocument|serializer.yamlstream#YamlDocument]] corresponding to the next YAML
document in the stream or `none` if no more document is available.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.parseBlockString

`def (self, token, level, keep_newline, keep_extra_newline, chomp_extra_newline)`


Reads the content of a YAML block string.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.parseDocument

`def (self, token)`


Reads the content of a document. Returns an instance of [[YamlDocument|serializer.yamlstream#YamlDocument]]
corresponding to the YAML document or `none` if no document is
available.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.parseDoubleQuotedString

`def (self)`


Reads the content of a YAML double quoted string.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.parseInlineMapping

`def (self, inserter)`


Reads the content of a YAML inline mapping.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.parseInlineSequence

`def (self, inserter)`


Reads the content of a YAML inline sequence.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.parseMapping

`def (self, identifier, level, inserter)`


Reads the content of a YAML mapping.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.parseMergedMapping

`def (self, token, level, inserter, mapping)`


Reads the content of a YAML merged mapping.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.parseNewLine

`def (self, token, level, inserter)`


Reads the content of a new line.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.parseNode

`def (self, token, level, inserter)`


Reads the content of a YAML node.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.parseSequence

`def (self, level, inserter)`


Reads the content of a YAML sequence.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.parseSingleQuotedString

`def (self)`


Reads the content of a YAML single quoted string.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.parseStream

`def (self)`


Begins the parsin of the stream. Returns an instance of [[YamlDirective|serializer.yamlstream#YamlDirective]]
corresponding to the next directive or an instance of [[YamlDocument|serializer.yamlstream#YamlDocument]]
corresponding to the next YAML document in the stream or `none` if no
more document is available.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.parseUnquotedString

`def (self, token, level)`


Reads the content of a YAML unquoted string.

An instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised on error.


## YamlStream.Parser.readUntil

`def (self, delim)`


Reads data from the stream until `delim` is found, and returns it.
The read index of the stream is then moved to the first character
identified by `delim` .


## YamlStream.Parser.stream

`null`

Internal stream object.

## YamlStream.Parser.yamlToScalar

`def (self, identifier, tag = none)`


Converts an identifier to an instance of [[YamlScalar|serializer.yamlstream#YamlScalar]].


## YamlStream.read

`def (self)`


Reads the content of the stream and return it as an instance of
[[YamlDocument|serializer.yamlstream#YamlDocument]]. If the content of the stream is not a valid YAML, an
instance of [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]] is raised.


## YamlStream.write

`def (self, data)`


Writes the content of `data` to the stream.


## YamlTag.InvalidTag.getTag

`def (const self)`


Returns the tag that raised the error.


## YamlTag.InvalidTag.new

`def (self, tag)`


Create a new instance of the exception for the given `tag` .


## YamlTag.InvalidTag.show

`def (self)`


Show the exception context.


## YamlTag.InvalidTag.tag

`null`

Internal tag.

## YamlTag.convert

`def (self, identifier)`


Returns the data of the value identified `identifier` converted using
the described type. If the described type is not a valid YAML type, an
instance of [[YamlTag.InvalidTag|serializer.yamlstream#YamlTagInvalidTag]] is raised.


## YamlTag.g_converters

`none`

Internal conversion functions.

## YamlTag.getName

`def (const self)`


Returns the name of the tag.


## YamlTag.name

`''`

Internal type name.

## YamlTag.new

`def (self, type)`


Creates a new tag property for the type described by `type` .

If the `type` parameter is an instance of [[YamlTag|serializer.yamlstream#YamlTag]], this instance is
returned; otherwise `type` is cast to string to get the type name.


## YamlTag.registerType

`def (type_name, converter)`


Register a custom tag name identified by `type_name` . The `converter`
must be a function taking one string parameter to convert it into target
data type.


## YamlTag.toString

`def (const self)`


Returns the string representation of the tag.


