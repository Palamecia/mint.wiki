# Module

`load network.serializers.data`


This module provides the [Network.DataSerializer](network.serializers.data#NetworkDataSerializer) class which implement the
serializer interface for fixed length messages.


# Packages

* [[Network|Package Network]]

# Classes

## Network.DataSerializer


This class provides a serializer for fixed length messages. The message
length is passed to the constructor. This class can not be passed to an
instance of [Network.Channel](network.channel#NetworkChannel) as is but must be used with a decorator.

**Example**:
```mint
channel = Network.Channel(endpoint, def { return Network.DataSerializer(1024) })
```


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [appendMessage](#NetworkDataSerializerappendMessage) | Appends the message object provided by `message` to the serializer's buffer. ... |
| `+` `const`  | [containsMessage](#NetworkDataSerializercontainsMessage) | Returns `true` if the serializer's buffer contains at least the configured am... |
| `-`  | [length](#NetworkDataSerializerlength) | Internal fixed length. |
| `+` `const`  | [new](#NetworkDataSerializernew) | Creates a new serializer for messages of fixed length `length` .  |
| `+` `const`  | [nextMessage](#NetworkDataSerializernextMessage) | Returns the next message in the serializer's buffer as an array of uint8 with... |
| `+` `const`  | [read](#NetworkDataSerializerread) | Returns the serializer's buffer as an instance of DataStream or `none` if the... |
| `+` `const`  | [remove](#NetworkDataSerializerremove) | Removes the `count` first bytes from the begining of the serializer's buffer.  |
| `-`  | [stream](#NetworkDataSerializerstream) | Internal buffer. |
| `+` `const`  | [write](#NetworkDataSerializerwrite) | Appends the data provided by `data` to the serializer's buffer. The `data` pa... |


# Descriptions

## Network.DataSerializer.appendMessage

`def (self, message)`


Appends the message object provided by `message` to the serializer's
buffer. The `message` parameter must convert to a byte sequence with
a length equal to the fixed length configured for this serializer.


## Network.DataSerializer.containsMessage

`def (const self)`


Returns `true` if the serializer's buffer contains at least the
configured amount of bytes; otherwise returns `false` .


## Network.DataSerializer.length

`0`

Internal fixed length.

## Network.DataSerializer.new

`def (self, length)`


Creates a new serializer for messages of fixed length `length` .


## Network.DataSerializer.nextMessage

`def (self)`


Returns the next message in the serializer's buffer as an array of
[uint8](mint.inttypes#uint8) with a length equal to the fixed length configured for this
serializer or `none` if the buffer contains less than this configured
amount of bytes. The data used to create the message is then removed
from the buffer.


## Network.DataSerializer.read

`def (self)`


Returns the serializer's buffer as an instance of [DataStream](serializer.datastream#DataStream) or
`none` if the buffer is empty.


## Network.DataSerializer.remove

`def (self, count)`


Removes the `count` first bytes from the begining of the serializer's
buffer.


## Network.DataSerializer.stream

`null`

Internal buffer.

## Network.DataSerializer.write

`def (self, data)`


Appends the data provided by `data` to the serializer's buffer. The
`data` parameter must be an instance of [DataStream](serializer.datastream#DataStream).


