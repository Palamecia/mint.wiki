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
| [invalid](#CodecIconvStateinvalid) | `1` | Invalid byte sequence. |
| [need_more](#CodecIconvStateneed_more) | `2` | Conversion need more bytes. |
| [success](#CodecIconvStatesuccess) | `0` | Conversion succed. |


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
| `+` `class` | [InvalideByteSequence](#CodecIconvInvalideByteSequence) | This class provides the context of an invalid byte sequence exception.  |
| `+` `enum` | [State](#CodecIconvState) | State of a byte conversion. This type is used by the Codec.Iconv.decodeChar|c... |
| `+`  | [decode](#CodecIconvdecode) | Returns whole content decoded from the source encoding to UTF-8. The `stream`... |
| `+`  | [decodeChar](#CodecIconvdecodeChar) | Returns one character decoded from the source encoding to UTF-8. The `read_c`... |
| `+`  | [decodeLine](#CodecIconvdecodeLine) | Returns one line decoded from the source encoding to UTF-8. The `read_callba`... |
| `+`  | [decodeLines](#CodecIconvdecodeLines) | Returns each line decoded from the source encoding to UTF-8. The `read_callb`... |
| `+`  | [decodeWord](#CodecIconvdecodeWord) | Returns one word decoded from the source encoding to UTF-8. The `read_callba`... |
| `+`  | [encode](#CodecIconvencode) | Returns an instance of DataStream containing the `buffer` encoded to the sour... |
| `-` `@`  | [g_lib](#CodecIconvg_lib) |  |
| `-`  | [iconv](#CodecIconviconv) |  |
| `+`  | [new](#CodecIconvnew) | Create a new instance of the codec. The `encoding` parameter must be a valid ... |

## Codec.Iconv.InvalideByteSequence


This class provides the context of an invalid byte sequence exception.


### Inherits

* [[Exception|exception.exception#Exception]]

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [new](#CodecIconvInvalideByteSequencenew) | Create a new instance of the exception for the given `stream` byte sequence.  |
| `+`  | [show](#CodecIconvInvalideByteSequenceshow) | Show the exception context.  |
| `-`  | [stream](#CodecIconvInvalideByteSequencestream) |  |


# Descriptions

## Codec.Iconv.InvalideByteSequence.new

`def (self, stream)`


Create a new instance of the exception for the given `stream` byte
sequence.


## Codec.Iconv.InvalideByteSequence.show

`def (self)`


Show the exception context.


## Codec.Iconv.InvalideByteSequence.stream

`null`



## Codec.Iconv.State.invalid

`1`

Invalid byte sequence.

## Codec.Iconv.State.need_more

`2`

Conversion need more bytes.

## Codec.Iconv.State.success

`0`

Conversion succed.

## Codec.Iconv.decode

`def (self, stream)`


Returns whole content decoded from the source encoding to UTF-8. The
`stream` parameter must be an instance of [[DataStream|serializer.datastream#DataStream]] containing the
source. If the byte sequence can not be decoded with the source
encoding, an instance of [InvalideByteSequence](#CodecIconvInvalideByteSequence) is raised.


## Codec.Iconv.decodeChar

`def (self, read_callback)`


Returns one character decoded from the source encoding to UTF-8. The
`read_callback` parameter must be a function that provide the next byte
of the source. If the byte sequence can not be decoded with the source
encoding, an instance of [InvalideByteSequence](#CodecIconvInvalideByteSequence) is raised.


## Codec.Iconv.decodeLine

`def (self, read_callback)`


Returns one line decoded from the source encoding to UTF-8. The
`read_callback` parameter must be a function that provide the next byte
of the source. If the byte sequence can not be decoded with the source
encoding, an instance of [InvalideByteSequence](#CodecIconvInvalideByteSequence) is raised.


## Codec.Iconv.decodeLines

`def (self, read_callback)`


Returns each line decoded from the source encoding to UTF-8. The
`read_callback` parameter must be function that provide the next byte
of the source. If the byte sequence can not be decoded with the source
encoding, an instance of [InvalideByteSequence](#CodecIconvInvalideByteSequence) is raised.


## Codec.Iconv.decodeWord

`def (self, read_callback)`


Returns one word decoded from the source encoding to UTF-8. The
`read_callback` parameter must be a function that provide the next byte
of the source. If the byte sequence can not be decoded with the source
encoding, an instance of [InvalideByteSequence](#CodecIconvInvalideByteSequence) is raised.


## Codec.Iconv.encode

`def (self, buffer)`


Returns an instance of [[DataStream|serializer.datastream#DataStream]] containing the `buffer` encoded to
the source encoding. If the buffer can not be encoded to the target
encoding, an instance of [InvalideByteSequence](#CodecIconvInvalideByteSequence) is raised.


## Codec.Iconv.g_lib

`lib ('libmint-codec')`



## Codec.Iconv.iconv

`null`



## Codec.Iconv.new

`def (self, encoding)`


Create a new instance of the codec. The `encoding` parameter must be a
valid encoding name supported by [iconv]().


