# Module

`load network.serializers.text`


This module provides the [Network.TextSerializer](network.serializers.text#NetworkTextSerializer) class which implement the
serializer interface for plain text messages.


# Packages

* [[Network|Package Network]]

# Classes

## Network.TextSerializer


This class provides a serializer for plain text messages. The message
end is detected by finding a byte with a value of `0` .


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [appendMessage](#NetworkTextSerializerappendMessage) | Appends the message object provided by `message` to the serializer's buffer. ... |
| `+` `const`  | [containsMessage](#NetworkTextSerializercontainsMessage) | Returns `true` if a message can be constructed from the data in the serialize... |
| `+` `const`  | [new](#NetworkTextSerializernew) | Creates a new serializer.  |
| `+` `const`  | [nextMessage](#NetworkTextSerializernextMessage) | Returns the next message object in the serializer's buffer as a string or `n`... |
| `+` `const`  | [read](#NetworkTextSerializerread) | Returns the serializer's buffer as an instance of DataStream or `none` if the... |
| `+` `const`  | [remove](#NetworkTextSerializerremove) | Removes the `count` first bytes from the begining of the serializer's buffer.  |
| `-`  | [stream](#NetworkTextSerializerstream) | Internal buffer. |
| `+` `const`  | [write](#NetworkTextSerializerwrite) | Appends the data provided by `data` to the serializer's buffer. The `data` pa... |


# Descriptions

## Network.TextSerializer.appendMessage

`def (self, message)`


Appends the message object provided by `message` to the serializer's
buffer. The `message` parameter must be a string or castable to string.


## Network.TextSerializer.containsMessage

`def (const self)`


Returns `true` if a message can be constructed from the data in the
serializer's buffer (i.e. at least one byte with a value of `0` was
found); otherwise returns `false` .


## Network.TextSerializer.new

`def (self)`


Creates a new serializer.


## Network.TextSerializer.nextMessage

`def (self)`


Returns the next message object in the serializer's buffer as a string
or `none` if no message object can be constructed from the data in the
buffer. The data used to create the message is then removed from the
buffer.


## Network.TextSerializer.read

`def (self)`


Returns the serializer's buffer as an instance of [DataStream](serializer.datastream#DataStream) or
`none` if the buffer is empty.


## Network.TextSerializer.remove

`def (self, count)`


Removes the `count` first bytes from the begining of the serializer's
buffer.


## Network.TextSerializer.stream

`null`

Internal buffer.

## Network.TextSerializer.write

`def (self, data)`


Appends the data provided by `data` to the serializer's buffer. The
`data` parameter must be an instance of [DataStream](serializer.datastream#DataStream).


