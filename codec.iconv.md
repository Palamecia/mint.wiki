# Module

`load codec.iconv`


This module provides the [[Codec.Iconv|codec.iconv#CodecIconv]] class which provide a codec to convert
text using the iconv backend.


# Packages

* [[Codec|Package Codec]]

# Enums

## Codec.Iconv.State


State of a byte conversion. This type is used by the
[[Codec.Iconv.decodeChar|codec.iconv#CodecIconvdecodeChar]], [[Codec.Iconv.decode|codec.iconv#CodecIconvdecode]] and
[[Codec.Iconv.encode|codec.iconv#CodecIconvencode]] methods to make the conversion.


| Constant | Value | Description |
|----------|-------|-------------|
| [Invalid](#CodecIconvStateInvalid) | `1` | Invalid byte sequence. |
| [NeedMore](#CodecIconvStateNeedMore) | `2` | Conversion need more bytes. |
| [Success](#CodecIconvStateSuccess) | `0` | Conversion succed. |


# Classes

## Codec.Iconv


This class use the iconv backend to convert text from and to others encodings.

Example :
```mint
load system.file
load codec.iconv

if file = System.open(path) {

    file.setCodec(Codec.Iconv('ISO-8859-1'))

    /// ...
}
```


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `class` | [InvalidByteSequence](#CodecIconvInvalidByteSequence) | This class provides the context of an invalid byte sequence exception.  |
| `+` `enum` | [State](#CodecIconvState) | State of a byte conversion. This type is used by the Codec.Iconv.decodeChar, ... |
| `-`  | [d_ptr](#CodecIconvd_ptr) | Object data. |
| `+` `const`  | [decode](#CodecIconvdecode) | Returns whole content decoded from the source encoding to UTF-8. The `stream`... |
| `+` `const`  | [decodeChar](#CodecIconvdecodeChar) | Returns one character decoded from the source encoding to UTF-8. The `read_c`... |
| `+` `const`  | [decodeLine](#CodecIconvdecodeLine) | Returns one line decoded from the source encoding to UTF-8. The `read_callba`... |
| `+` `const`  | [decodeLines](#CodecIconvdecodeLines) | Returns each line decoded from the source encoding to UTF-8. The `read_callb`... |
| `+` `const`  | [decodeWord](#CodecIconvdecodeWord) | Returns one word decoded from the source encoding to UTF-8. The `read_callba`... |
| `+` `const`  | [encode](#CodecIconvencode) | Returns an instance of DataStream containing the `buffer` encoded to the sour... |
| `-` `@`  | [g_lib](#CodecIconvg_lib) | Global library handle. |
| `+` `const`  | [new](#CodecIconvnew) | Create a new instance of the codec. The `encoding` parameter must be a valid ... |

## Codec.Iconv.InvalidByteSequence


This class provides the context of an invalid byte sequence exception.


### Inherits

* [[Exception|exception.exception#Exception]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [new](#CodecIconvInvalidByteSequencenew) | Create a new instance of the exception for the given `stream` byte sequence.  |
| `+` `const`  | [show](#CodecIconvInvalidByteSequenceshow) | Show the exception context.  |
| `-`  | [stream](#CodecIconvInvalidByteSequencestream) | Internal byte sequence. |


# Descriptions

## Codec.Iconv.InvalidByteSequence.new

`def (self, stream)`


Create a new instance of the exception for the given `stream` byte
sequence.


## Codec.Iconv.InvalidByteSequence.show

`def (self)`


Show the exception context.


## Codec.Iconv.InvalidByteSequence.stream

`null`

Internal byte sequence.

## Codec.Iconv.State.Invalid

`1`

Invalid byte sequence.

## Codec.Iconv.State.NeedMore

`2`

Conversion need more bytes.

## Codec.Iconv.State.Success

`0`

Conversion succed.

## Codec.Iconv.d_ptr

`null`

Object data.

## Codec.Iconv.decode

`def (self, stream)`


Returns whole content decoded from the source encoding to UTF-8. The
`stream` parameter must be an instance of [[DataStream|serializer.datastream#DataStream]] containing the
source. If the byte sequence can not be decoded with the source
encoding, an instance of [InvalidByteSequence](#CodecIconvInvalidByteSequence) is raised.


## Codec.Iconv.decodeChar

`def (self, read_callback)`


Returns one character decoded from the source encoding to UTF-8. The
`read_callback` parameter must be a function that provide the next byte
of the source. If the byte sequence can not be decoded with the source
encoding, an instance of [InvalidByteSequence](#CodecIconvInvalidByteSequence) is raised.


## Codec.Iconv.decodeLine

`def (self, read_callback)`


Returns one line decoded from the source encoding to UTF-8. The
`read_callback` parameter must be a function that provide the next byte
of the source. If the byte sequence can not be decoded with the source
encoding, an instance of [InvalidByteSequence](#CodecIconvInvalidByteSequence) is raised.


## Codec.Iconv.decodeLines

`def (self, read_callback)`


Returns each line decoded from the source encoding to UTF-8. The
`read_callback` parameter must be function that provide the next byte
of the source. If the byte sequence can not be decoded with the source
encoding, an instance of [InvalidByteSequence](#CodecIconvInvalidByteSequence) is raised.


## Codec.Iconv.decodeWord

`def (self, read_callback)`


Returns one word decoded from the source encoding to UTF-8. The
`read_callback` parameter must be a function that provide the next byte
of the source. If the byte sequence can not be decoded with the source
encoding, an instance of [InvalidByteSequence](#CodecIconvInvalidByteSequence) is raised.


## Codec.Iconv.encode

`def (self, buffer)`


Returns an instance of [[DataStream|serializer.datastream#DataStream]] containing the `buffer` encoded to
the source encoding. If the buffer can not be encoded to the target
encoding, an instance of [InvalidByteSequence](#CodecIconvInvalidByteSequence) is raised.


## Codec.Iconv.g_lib

`lib ('libmint-codec')`

Global library handle.

## Codec.Iconv.new

`def (self, encoding)`


Create a new instance of the codec. The `encoding` parameter must be a
valid encoding name supported by [iconv]().


