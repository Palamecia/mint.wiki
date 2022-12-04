# Package `Serializer`

## Description

The `Serializer` package provides convenient classes for reading and writing data.
It also support many standard formats like plain text, XML, JSON or YAML.

Any class of this package can be used with a `print` statement.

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

## Classes

* [Serializer.BufferedStream](serializer.buffered-stream#SerializerBufferedStream)
* [Serializer.DataStream](serializer.data-stream#SerializerDataStream)
* [Serializer.DocumentStream](serializer.document-stream#SerializerDocumentStream)
* [Serializer.JsonStream](serializer.json-stream#SerializerJsonStream)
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
* [Serializer.XmlDomText](serializer.xml-dom-stream#SerializerXmlDomText)
* [Serializer.XmlSaxHandle](serializer.xml-sax-stream#SerializerXmlSaxHandle)
* [Serializer.XmlSaxStream](serializer.xml-sax-stream#SerializerXmlSaxStream)
* [Serializer.XmlStream](serializer.xml-stream#SerializerXmlStream)
* [Serializer.YamlAlias](serializer.yaml-stream#SerializerYamlAlias)
* [Serializer.YamlComment](serializer.yaml-stream#SerializerYamlComment)
* [Serializer.YamlDirective](serializer.yaml-stream#SerializerYamlDirective)
* [Serializer.YamlDocument](serializer.yaml-stream#SerializerYamlDocument)
* [Serializer.YamlMapping](serializer.yaml-stream#SerializerYamlMapping)
* [Serializer.YamlScalar](serializer.yaml-stream#SerializerYamlScalar)
* [Serializer.YamlSequence](serializer.yaml-stream#SerializerYamlSequence)
* [Serializer.YamlStream](serializer.yaml-stream#SerializerYamlStream)
* [Serializer.YamlTag](serializer.yaml-stream#SerializerYamlTag)

