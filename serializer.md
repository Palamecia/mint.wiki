# Description

This module provides convenient classes for reading and writing data. It also
support many standard formats like plain text, XML, JSON or YAML.

Any class of this module can be used with a `print` statement.

Example :
```mint
load serializer.jsonstream
load system.file

if stream = JsonStream(System.open('./target/path', 'w')) {
	print (stream) {
		{
			'first': true,
			'next': 0.5,
			'last': 'foo'
		}
	}
}
```

A stream class must, at least, provide 2 methods : `read` and `write` . It can
also provides extra methods :
* `readChar` for reading one character after the other
* `readWord` for reading one word after the other
* `readLine` for reading one line after the other
* `readLines` to iterate over each lines

An other stream can be used to construct a stream instance. It allow to create
a stream chain to provide missing features. For example, the [[BufferedStream|serializer.bufferedstream#BufferedStream]]
class add the extra methods to a class which anly provides `read` and `write` .
An instance of this class can then be used to create a bridge between an instance
of [[YamlStream|serializer.yamlstream#YamlStream]] and a custom stream class.

Some other classes can act like a stream like [[System.File|system.file#SystemFile]].


# Enums

* [[XmlSaxStream.Parser.State|serializer.xmlsaxstream#XmlSaxStreamParserState]]

# Classes

* [[BufferedStream|serializer.bufferedstream#BufferedStream]]
* [[DataStream|serializer.datastream#DataStream]]
* [[DocumentStream|serializer.documentstream#DocumentStream]]
* [[DocumentStream.InvalidDocument|serializer.documentstream#DocumentStreamInvalidDocument]]
* [[JsonStream|serializer.jsonstream#JsonStream]]
* [[JsonStream.Parser|serializer.jsonstream#JsonStreamParser]]
* [[StringStream|serializer.stringstream#StringStream]]
* [[TextStream|serializer.textstream#TextStream]]
* [[XmlDomCData|serializer.xmldomstream#XmlDomCData]]
* [[XmlDomComment|serializer.xmldomstream#XmlDomComment]]
* [[XmlDomDocument|serializer.xmldomstream#XmlDomDocument]]
* [[XmlDomDtd|serializer.xmldomstream#XmlDomDtd]]
* [[XmlDomElement|serializer.xmldomstream#XmlDomElement]]
* [[XmlDomProcessingInstruction|serializer.xmldomstream#XmlDomProcessingInstruction]]
* [[XmlDomStream|serializer.xmldomstream#XmlDomStream]]
* [[XmlDomStream.Context|serializer.xmldomstream#XmlDomStreamContext]]
* [[XmlDomStream.SaxToDomHandle|serializer.xmldomstream#XmlDomStreamSaxToDomHandle]]
* [[XmlDomText|serializer.xmldomstream#XmlDomText]]
* [[XmlSaxHandle|serializer.xmlsaxstream#XmlSaxHandle]]
* [[XmlSaxStream|serializer.xmlsaxstream#XmlSaxStream]]
* [[XmlSaxStream.Parser|serializer.xmlsaxstream#XmlSaxStreamParser]]
* [[XmlSaxStream.Writer|serializer.xmlsaxstream#XmlSaxStreamWriter]]
* [[YamlAlias|serializer.yamlstream#YamlAlias]]
* [[YamlComment|serializer.yamlstream#YamlComment]]
* [[YamlDirective|serializer.yamlstream#YamlDirective]]
* [[YamlDocument|serializer.yamlstream#YamlDocument]]
* [[YamlMapping|serializer.yamlstream#YamlMapping]]
* [[YamlScalar|serializer.yamlstream#YamlScalar]]
* [[YamlSequence|serializer.yamlstream#YamlSequence]]
* [[YamlStream|serializer.yamlstream#YamlStream]]
* [[YamlStream.Parser|serializer.yamlstream#YamlStreamParser]]
* [[YamlTag|serializer.yamlstream#YamlTag]]
* [[YamlTag.InvalidTag|serializer.yamlstream#YamlTagInvalidTag]]

