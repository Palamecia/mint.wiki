# Module

`load serializer.yamlstream`



# Classes

## YamlStream



### Inherits

* [[DocumentStream|serializer.documentstream#DocumentStream]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [<<](#YamlStream-1) |  |
| `+` `class` | [InvalidDocument](#YamlStreamInvalidDocument) |  |
| `-` `class` | [Parser](#YamlStreamParser) |  |
| `+`  | [read](#YamlStreamread) |  |
| `+`  | [write](#YamlStreamwrite) |  |

## YamlStream.InvalidDocument



### Inherits

* [[Exception|exception.exception#Exception]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [column](#YamlStreamInvalidDocumentcolumn) |  |
| `-`  | [error](#YamlStreamInvalidDocumenterror) |  |
| `+`  | [getColumnNumber](#YamlStreamInvalidDocumentgetColumnNumber) |  |
| `+`  | [getError](#YamlStreamInvalidDocumentgetError) |  |
| `+`  | [getLineNumber](#YamlStreamInvalidDocumentgetLineNumber) |  |
| `-`  | [line](#YamlStreamInvalidDocumentline) |  |
| `+`  | [new](#YamlStreamInvalidDocumentnew) |  |
| `+`  | [show](#YamlStreamInvalidDocumentshow) |  |

## YamlStream.Parser



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `class` | [YamlAlias](#YamlStreamParserYamlAlias) |  |
| `+` `class` | [YamlComment](#YamlStreamParserYamlComment) |  |
| `+` `class` | [YamlDirective](#YamlStreamParserYamlDirective) |  |
| `+` `class` | [YamlDocument](#YamlStreamParserYamlDocument) |  |
| `+` `class` | [YamlMapping](#YamlStreamParserYamlMapping) |  |
| `+` `class` | [YamlScalar](#YamlStreamParserYamlScalar) |  |
| `+` `class` | [YamlSequence](#YamlStreamParserYamlSequence) |  |
| `+` `class` | [YamlTag](#YamlStreamParserYamlTag) |  |
| `-`  | [discardToken](#YamlStreamParserdiscardToken) |  |
| `-`  | [getColumnNumber](#YamlStreamParsergetColumnNumber) |  |
| `-`  | [getLineNumber](#YamlStreamParsergetLineNumber) |  |
| `+`  | [new](#YamlStreamParsernew) |  |
| `-`  | [nextChar](#YamlStreamParsernextChar) |  |
| `-`  | [nextToken](#YamlStreamParsernextToken) |  |
| `+`  | [parse](#YamlStreamParserparse) |  |
| `-`  | [parseBlockString](#YamlStreamParserparseBlockString) |  |
| `-`  | [parseDocument](#YamlStreamParserparseDocument) |  |
| `-`  | [parseDoubleQuotedString](#YamlStreamParserparseDoubleQuotedString) |  |
| `-`  | [parseInlineMapping](#YamlStreamParserparseInlineMapping) |  |
| `-`  | [parseInlineSequence](#YamlStreamParserparseInlineSequence) |  |
| `-`  | [parseMapping](#YamlStreamParserparseMapping) |  |
| `-`  | [parseMergedMapping](#YamlStreamParserparseMergedMapping) |  |
| `-`  | [parseNewLine](#YamlStreamParserparseNewLine) |  |
| `-`  | [parseNode](#YamlStreamParserparseNode) |  |
| `-`  | [parseSequence](#YamlStreamParserparseSequence) |  |
| `-`  | [parseSingleQuotedString](#YamlStreamParserparseSingleQuotedString) |  |
| `-`  | [parseStream](#YamlStreamParserparseStream) |  |
| `-`  | [parseUnquotedString](#YamlStreamParserparseUnquotedString) |  |
| `-`  | [readUntil](#YamlStreamParserreadUntil) |  |
| `-`  | [yamlToScalar](#YamlStreamParseryamlToScalar) |  |

## YamlStream.Parser.YamlAlias



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [anchor](#YamlStreamParserYamlAliasanchor) |  |
| `+`  | [data](#YamlStreamParserYamlAliasdata) |  |
| `-`  | [document](#YamlStreamParserYamlAliasdocument) |  |
| `+`  | [new](#YamlStreamParserYamlAliasnew) |  |
| `+`  | [toString](#YamlStreamParserYamlAliastoString) |  |

## YamlStream.Parser.YamlComment



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [content](#YamlStreamParserYamlCommentcontent) |  |
| `+`  | [new](#YamlStreamParserYamlCommentnew) |  |
| `+`  | [toString](#YamlStreamParserYamlCommenttoString) |  |

## YamlStream.Parser.YamlDirective



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [comment](#YamlStreamParserYamlDirectivecomment) |  |
| `+`  | [getComment](#YamlStreamParserYamlDirectivegetComment) |  |
| `+`  | [getName](#YamlStreamParserYamlDirectivegetName) |  |
| `+`  | [getParameters](#YamlStreamParserYamlDirectivegetParameters) |  |
| `-`  | [name](#YamlStreamParserYamlDirectivename) |  |
| `+`  | [new](#YamlStreamParserYamlDirectivenew) |  |
| `-`  | [parameters](#YamlStreamParserYamlDirectiveparameters) |  |
| `+`  | [setComment](#YamlStreamParserYamlDirectivesetComment) |  |
| `+`  | [toString](#YamlStreamParserYamlDirectivetoString) |  |

## YamlStream.Parser.YamlDocument



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [aliases](#YamlStreamParserYamlDocumentaliases) |  |
| `+`  | [append](#YamlStreamParserYamlDocumentappend) |  |
| `-`  | [comments](#YamlStreamParserYamlDocumentcomments) |  |
| `+`  | [data](#YamlStreamParserYamlDocumentdata) |  |
| `+`  | [getAlias](#YamlStreamParserYamlDocumentgetAlias) |  |
| `+`  | [getRootNode](#YamlStreamParserYamlDocumentgetRootNode) |  |
| `+`  | [isEmpty](#YamlStreamParserYamlDocumentisEmpty) |  |
| `+`  | [remove](#YamlStreamParserYamlDocumentremove) |  |
| `-`  | [root](#YamlStreamParserYamlDocumentroot) |  |
| `+`  | [setAlias](#YamlStreamParserYamlDocumentsetAlias) |  |
| `+`  | [setRootNode](#YamlStreamParserYamlDocumentsetRootNode) |  |
| `+`  | [toString](#YamlStreamParserYamlDocumenttoString) |  |

## YamlStream.Parser.YamlMapping



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [children](#YamlStreamParserYamlMappingchildren) |  |
| `+`  | [data](#YamlStreamParserYamlMappingdata) |  |
| `+`  | [in](#YamlStreamParserYamlMappingin) |  |
| `+`  | [insert](#YamlStreamParserYamlMappinginsert) |  |
| `+`  | [isEmpty](#YamlStreamParserYamlMappingisEmpty) |  |
| `+`  | [remove](#YamlStreamParserYamlMappingremove) |  |
| `+`  | [size](#YamlStreamParserYamlMappingsize) |  |
| `+`  | [toString](#YamlStreamParserYamlMappingtoString) |  |

## YamlStream.Parser.YamlScalar



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [data](#YamlStreamParserYamlScalardata) |  |
| `+`  | [new](#YamlStreamParserYamlScalarnew) |  |
| `-`  | [tag](#YamlStreamParserYamlScalartag) |  |
| `+`  | [toString](#YamlStreamParserYamlScalartoString) |  |
| `-`  | [value](#YamlStreamParserYamlScalarvalue) |  |

## YamlStream.Parser.YamlSequence



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [append](#YamlStreamParserYamlSequenceappend) |  |
| `-`  | [children](#YamlStreamParserYamlSequencechildren) |  |
| `+`  | [data](#YamlStreamParserYamlSequencedata) |  |
| `+`  | [in](#YamlStreamParserYamlSequencein) |  |
| `+`  | [insert](#YamlStreamParserYamlSequenceinsert) |  |
| `+`  | [isEmpty](#YamlStreamParserYamlSequenceisEmpty) |  |
| `+`  | [remove](#YamlStreamParserYamlSequenceremove) |  |
| `+`  | [size](#YamlStreamParserYamlSequencesize) |  |
| `+`  | [toString](#YamlStreamParserYamlSequencetoString) |  |

## YamlStream.Parser.YamlTag



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [convert](#YamlStreamParserYamlTagconvert) |  |
| `-`  | [name](#YamlStreamParserYamlTagname) |  |
| `+`  | [new](#YamlStreamParserYamlTagnew) |  |
| `+`  | [toString](#YamlStreamParserYamlTagtoString) |  |


# Descriptions

## YamlStream.<<

`def (self, data)`



## YamlStream.InvalidDocument.column

`0`



## YamlStream.InvalidDocument.error

`''`



## YamlStream.InvalidDocument.getColumnNumber

`def (self)`



## YamlStream.InvalidDocument.getError

`def (self)`



## YamlStream.InvalidDocument.getLineNumber

`def (self)`



## YamlStream.InvalidDocument.line

`1`



## YamlStream.InvalidDocument.new

`def (self, line, column, error)`



## YamlStream.InvalidDocument.show

`def (self)`



## YamlStream.Parser.YamlAlias.anchor

`''`



## YamlStream.Parser.YamlAlias.data

`def (self)`



## YamlStream.Parser.YamlAlias.document

`null`



## YamlStream.Parser.YamlAlias.new

`def (self, document, anchor)`



## YamlStream.Parser.YamlAlias.toString

`def (self)`



## YamlStream.Parser.YamlComment.content

`''`



## YamlStream.Parser.YamlComment.new

`def (self, content)`



## YamlStream.Parser.YamlComment.toString

`def (self, level = 0)`



## YamlStream.Parser.YamlDirective.comment

`none`



## YamlStream.Parser.YamlDirective.getComment

`def (self)`



## YamlStream.Parser.YamlDirective.getName

`def (self)`



## YamlStream.Parser.YamlDirective.getParameters

`def (self)`



## YamlStream.Parser.YamlDirective.name

`''`



## YamlStream.Parser.YamlDirective.new

`def (self, name, parameters)`



## YamlStream.Parser.YamlDirective.parameters

`[]`



## YamlStream.Parser.YamlDirective.setComment

`def (self, comment)`



## YamlStream.Parser.YamlDirective.toString

`def (self)`



## YamlStream.Parser.YamlDocument.aliases

`{}`



## YamlStream.Parser.YamlDocument.append

`def (self, node)`



## YamlStream.Parser.YamlDocument.comments

`[]`



## YamlStream.Parser.YamlDocument.data

`def (self)`



## YamlStream.Parser.YamlDocument.getAlias

`def (self, anchor)`



## YamlStream.Parser.YamlDocument.getRootNode

`def (self)`



## YamlStream.Parser.YamlDocument.isEmpty

`def (self)`



## YamlStream.Parser.YamlDocument.remove

`def (self, node)`



## YamlStream.Parser.YamlDocument.root

`none`



## YamlStream.Parser.YamlDocument.setAlias

`def (self, anchor, node)`



## YamlStream.Parser.YamlDocument.setRootNode

`def (self, node)`



## YamlStream.Parser.YamlDocument.toString

`def (self)`



## YamlStream.Parser.YamlMapping.children

`{}`



## YamlStream.Parser.YamlMapping.data

`def (self)`



## YamlStream.Parser.YamlMapping.in

`def (self, key)`



`def (self)`



## YamlStream.Parser.YamlMapping.insert

`def (self, key, node)`



## YamlStream.Parser.YamlMapping.isEmpty

`def (self)`



## YamlStream.Parser.YamlMapping.remove

`def (self, key)`



## YamlStream.Parser.YamlMapping.size

`def (self)`



## YamlStream.Parser.YamlMapping.toString

`def (self, level = 0)`



## YamlStream.Parser.YamlScalar.data

`def (self)`



## YamlStream.Parser.YamlScalar.new

`def (self, value, tag = none)`



## YamlStream.Parser.YamlScalar.tag

`none`



## YamlStream.Parser.YamlScalar.toString

`def (self)`



## YamlStream.Parser.YamlScalar.value

`none`



## YamlStream.Parser.YamlSequence.append

`def (self, node)`



## YamlStream.Parser.YamlSequence.children

`[]`



## YamlStream.Parser.YamlSequence.data

`def (self)`



## YamlStream.Parser.YamlSequence.in

`def (self, node)`



`def (self)`



## YamlStream.Parser.YamlSequence.insert

`def (self, index, node)`



## YamlStream.Parser.YamlSequence.isEmpty

`def (self)`



## YamlStream.Parser.YamlSequence.remove

`def (self, node)`



## YamlStream.Parser.YamlSequence.size

`def (self)`



## YamlStream.Parser.YamlSequence.toString

`def (self, level = 0)`



## YamlStream.Parser.YamlTag.convert

`def (self, identifier)`



## YamlStream.Parser.YamlTag.name

`''`



## YamlStream.Parser.YamlTag.new

`def (self, name)`



## YamlStream.Parser.YamlTag.toString

`def (self)`



## YamlStream.Parser.discardToken

`def (self)`



## YamlStream.Parser.getColumnNumber

`def (self)`



## YamlStream.Parser.getLineNumber

`def (self)`



## YamlStream.Parser.new

`def (self, stream)`



## YamlStream.Parser.nextChar

`def (self)`



## YamlStream.Parser.nextToken

`def (self)`



## YamlStream.Parser.parse

`def (self)`



## YamlStream.Parser.parseBlockString

`def (self, token, level, keep_newline, keep_extra_newline, chomp_extra_newline)`



## YamlStream.Parser.parseDocument

`def (self, token)`



## YamlStream.Parser.parseDoubleQuotedString

`def (self)`



## YamlStream.Parser.parseInlineMapping

`def (self, inserter)`



## YamlStream.Parser.parseInlineSequence

`def (self, inserter)`



## YamlStream.Parser.parseMapping

`def (self, identifier, level, inserter)`



## YamlStream.Parser.parseMergedMapping

`def (self, token, level, inserter, mapping)`



## YamlStream.Parser.parseNewLine

`def (self, token, level, inserter)`



## YamlStream.Parser.parseNode

`def (self, token, level, inserter)`



## YamlStream.Parser.parseSequence

`def (self, level, inserter)`



## YamlStream.Parser.parseSingleQuotedString

`def (self)`



## YamlStream.Parser.parseStream

`def (self)`



## YamlStream.Parser.parseUnquotedString

`def (self, token, level)`



## YamlStream.Parser.readUntil

`def (self, delim)`



## YamlStream.Parser.yamlToScalar

`def (self, identifier, tag = none)`



## YamlStream.read

`def (self)`



## YamlStream.write

`def (self, data)`



