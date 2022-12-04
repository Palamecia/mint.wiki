# Module `serializer`

## Description

This module provides convenient classes for reading and writing data. It also
support many standard formats like plain text, XML, JSON or YAML.

Any class of this module can be used with a `print` statement.

```mn
load serializer.json-stream
load system.file

if stream = Serializer.JsonStream(System.open('./target/path', 'w')) {
	print (stream) {
		{
			'first': true,
			'next': 0.5,
			'last': 'foo'
		}
	}
}
```

A stream class must, at least, provide 2 methods: `read` and `write`.

It can also provides extra methods depending on the stream kind.

For byte based stream the class can provide the following methods:
* `readSome` for reading up to a specified amount of bytes

For text based stream the class can provide the following methods:
* `readChar` for reading one character after the other
* `readWord` for reading one word after the other
* `readUntil` for reading text until a separator
* `readLine` for reading one line after the other
* `readLines` to iterate over each lines

An other stream can be used to construct a stream instance. It allow to create a stream chain to provide missing
features. For example, the [Serializer.BufferedStream](serializer.buffered-stream#SerializerBufferedStream) class add buffering to a classes where reading may be expensive.
The [Serializer.TextStream](serializer.text-stream#SerializerTextStream) class provides a text based interface to byte based streams. An instance of this class can
 then be used to create a bridge between an instance of [Serializer.YamlStream](serializer.yaml-stream#SerializerYamlStream) and a custom stream class.

Some other classes can act like a stream like [System.File](system.file#SystemFile).

## Packages

* [[Serializer|Package Serializer]]

## Enums

* [Serializer.XmlDomException.Code](serializer.xml-dom-stream#SerializerXmlDomExceptionCode)
* [Serializer.XmlStream.ReadElementTextBehavior](serializer.xml-stream#SerializerXmlStreamReadElementTextBehavior)
* [Serializer.XmlStream.Reader.State](serializer.xml-stream#SerializerXmlStreamReaderState)
* [Serializer.XmlStream.TokenType](serializer.xml-stream#SerializerXmlStreamTokenType)

## Classes

* [Serializer.BufferedStream](serializer.buffered-stream#SerializerBufferedStream)
* [Serializer.DataStream](serializer.data-stream#SerializerDataStream)
* [Serializer.DocumentStream](serializer.document-stream#SerializerDocumentStream)
* [Serializer.DocumentStream.InvalidDocument](serializer.document-stream#SerializerDocumentStreamInvalidDocument)
* [Serializer.JsonStream](serializer.json-stream#SerializerJsonStream)
* [Serializer.JsonStream.Parser](serializer.json-stream#SerializerJsonStreamParser)
* [Serializer.StringStream](serializer.string-stream#SerializerStringStream)
* [Serializer.TextStream](serializer.text-stream#SerializerTextStream)
* [Serializer.XmlAttribute](serializer.xml-stream#SerializerXmlAttribute)
* [Serializer.XmlAttributes](serializer.xml-stream#SerializerXmlAttributes)
* [Serializer.XmlDomAttribute](serializer.xml-dom-stream#SerializerXmlDomAttribute)
* [Serializer.XmlDomCData](serializer.xml-dom-stream#SerializerXmlDomCData)
* [Serializer.XmlDomCharacterData](serializer.xml-dom-stream#SerializerXmlDomCharacterData)
* [Serializer.XmlDomComment](serializer.xml-dom-stream#SerializerXmlDomComment)
* [Serializer.XmlDomDocument](serializer.xml-dom-stream#SerializerXmlDomDocument)
* [Serializer.XmlDomDocumentFragment](serializer.xml-dom-stream#SerializerXmlDomDocumentFragment)
* [Serializer.XmlDomDtd](serializer.xml-dom-stream#SerializerXmlDomDtd)
* [Serializer.XmlDomElement](serializer.xml-dom-stream#SerializerXmlDomElement)
* [Serializer.XmlDomException](serializer.xml-dom-stream#SerializerXmlDomException)
* [Serializer.XmlDomNamedNodeMap](serializer.xml-dom-stream#SerializerXmlDomNamedNodeMap)
* [Serializer.XmlDomNode](serializer.xml-dom-stream#SerializerXmlDomNode)
* [Serializer.XmlDomProcessingInstruction](serializer.xml-dom-stream#SerializerXmlDomProcessingInstruction)
* [Serializer.XmlDomStream](serializer.xml-dom-stream#SerializerXmlDomStream)
* [Serializer.XmlDomStream.Context](serializer.xml-dom-stream#SerializerXmlDomStreamContext)
* [Serializer.XmlDomText](serializer.xml-dom-stream#SerializerXmlDomText)
* [Serializer.XmlSaxHandle](serializer.xml-sax-stream#SerializerXmlSaxHandle)
* [Serializer.XmlSaxStream](serializer.xml-sax-stream#SerializerXmlSaxStream)
* [Serializer.XmlStream](serializer.xml-stream#SerializerXmlStream)
* [Serializer.XmlStream.Reader](serializer.xml-stream#SerializerXmlStreamReader)
* [Serializer.XmlStream.Reader.Attribute](serializer.xml-stream#SerializerXmlStreamReaderAttribute)
* [Serializer.XmlStream.Reader.NamespaceDeclaration](serializer.xml-stream#SerializerXmlStreamReaderNamespaceDeclaration)
* [Serializer.XmlStream.Reader.Tag](serializer.xml-stream#SerializerXmlStreamReaderTag)
* [Serializer.XmlStream.Writer](serializer.xml-stream#SerializerXmlStreamWriter)
* [Serializer.YamlAlias](serializer.yaml-stream#SerializerYamlAlias)
* [Serializer.YamlComment](serializer.yaml-stream#SerializerYamlComment)
* [Serializer.YamlDirective](serializer.yaml-stream#SerializerYamlDirective)
* [Serializer.YamlDocument](serializer.yaml-stream#SerializerYamlDocument)
* [Serializer.YamlMapping](serializer.yaml-stream#SerializerYamlMapping)
* [Serializer.YamlScalar](serializer.yaml-stream#SerializerYamlScalar)
* [Serializer.YamlSequence](serializer.yaml-stream#SerializerYamlSequence)
* [Serializer.YamlStream](serializer.yaml-stream#SerializerYamlStream)
* [Serializer.YamlStream.Parser](serializer.yaml-stream#SerializerYamlStreamParser)
* [Serializer.YamlTag](serializer.yaml-stream#SerializerYamlTag)
* [Serializer.YamlTag.InvalidTag](serializer.yaml-stream#SerializerYamlTagInvalidTag)

## Functions

* [toDataStream](serializer.data-stream#toDataStream)

