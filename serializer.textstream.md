# Module

`load serializer.textstream`


This module provides the [[TextStream|serializer.textstream#TextStream]] class which implement a stream
interface for reading and writing text on any kind of object.


# Classes

## TextStream


This class provides an interface to use any object as a stream for reading
and writing text.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [<<](#TextStream-1) | Writes the string `data` to the stream, and returns a reference to the stream... |
| `+` `const`  | [>>](#TextStream-2) | Reads a word from the stream and stores it in `data` , then returns a referen... |
| `-` `const`  | [createInternalStream](#TextStreamcreateInternalStream) | Returns a stream object for stream-like manipulations on the `stream` object.  |
| `+` `const`  | [getCodec](#TextStreamgetCodec) | Returns the codec that is current assigned to the stream. It correspond to th... |
| `+` `const`  | [isEmpty](#TextStreamisEmpty) | Returns `true` if the stream has no more data to read; otherwise returns `fa`... |
| `+` `const`  | [new](#TextStreamnew) | Creates a new stream on the `stream` object. If the object provides all the m... |
| `+` `const`  | [read](#TextStreamread) | Reads all remaining data from the stream, and returns it as a string.  |
| `+` `const`  | [readChar](#TextStreamreadChar) | Reads the next character from the stream, and returns it as a string. Data is... |
| `+` `const`  | [readLine](#TextStreamreadLine) | Reads the next line from the stream, and returns it as a string. Data is read... |
| `+` `const`  | [readLines](#TextStreamreadLines) | Returns an iterator on each remaining lines of the stream.  |
| `+` `const`  | [readWord](#TextStreamreadWord) | Reads a word from the stream, and returns it as a string. Words are separated... |
| `+` `const`  | [setCodec](#TextStreamsetCodec) | Forwards the `codec` to the underling object if supported.  |
| `-`  | [stream](#TextStreamstream) | Internal underling stream. |
| `+` `const`  | [write](#TextStreamwrite) | Writes the content of `data` to the stream. The `write` method of the underli... |


# Descriptions

## TextStream.<<

`def (self, data)`


Writes the string `data` to the stream, and returns a reference to the
stream. The string is first encoded using the assigned codec (the default
is UTF-8) before it is written to the stream.


## TextStream.>>

`def (self, data)`


Reads a word from the stream and stores it in `data` , then returns a
reference to the stream. Words are separated by whitespace (i.e., all
characters for which [[isSpace|mint.string#isSpace]] returns `true` ).

Leading whitespace are skipped.


## TextStream.createInternalStream

`def (self, stream)`


Returns a stream object for stream-like manipulations on the `stream`
object.


## TextStream.getCodec

`def (const self)`


Returns the codec that is current assigned to the stream. It correspond
to the codec of the underling stream or `none` if the underling stream
does not support codec.


## TextStream.isEmpty

`def (const self)`


Returns `true` if the stream has no more data to read; otherwise returns
`false` .


## TextStream.new

`def (self, stream)`


Creates a new stream on the `stream` object.

If the object provides all the methods of a stream object (`readChar` ,
`readWord` , `readLine` , `readLines` , `read` and `write` ), that methods
are directly used by the class.

If the object provides at least `read` and `write` methods, the object
is used through an instance of [[BufferedStream|serializer.bufferedstream#BufferedStream]]. The `read` method can
also be replaced by a `readString` and a `readDataStream` or `readUInt8`
method.

If the object does not provides any of that methods, it is used through
an instance of [[StringStream|serializer.stringstream#StringStream]].


## TextStream.read

`def (self)`


Reads all remaining data from the stream, and returns it as a string.


## TextStream.readChar

`def (self)`


Reads the next character from the stream, and returns it as a string.
Data is read until a valid character is read or if the end of stream
is detected.


## TextStream.readLine

`def (self)`


Reads the next line from the stream, and returns it as a string.
Data is read until a `'\n'` character is read or if the end of
stream is detected.


## TextStream.readLines

`def (self)`


Returns an iterator on each remaining lines of the stream.


## TextStream.readWord

`def (self)`


Reads a word from the stream, and returns it as a string. Words are
separated by whitespace (i.e., all characters for which [[isSpace|mint.string#isSpace]]
returns `true` ).

Leading whitespace are skipped.


## TextStream.setCodec

`def (self, codec)`


Forwards the `codec` to the underling object if supported.


## TextStream.stream

`null`

Internal underling stream.

## TextStream.write

`def (self, data)`


Writes the content of `data` to the stream.

The `write` method of the underling object is used to write the data.


