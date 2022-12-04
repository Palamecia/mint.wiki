# Module `serializer.data-stream`

## Description

`load serializer.data-stream`

This module provides the [Serializer.DataStream](serializer.data-stream#SerializerDataStream) class which allow to
manipulate raw data.

## Packages

* [[Serializer|Package Serializer]]

## Classes

### Serializer.DataStream

This class provides an interface for reading and writing raw data. It is mean
to be used by any code that perform low level operations.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [<<](#SerializerDataStream-1) | Writes the content of `data` to the stream, then returns a reference to the str... |
| `const`  | [>>](#SerializerDataStream-2) | Reads some data from the stream and stores it in `data`, then returns a referen... |
| `const`  | [containsBoolean](#SerializerDataStreamcontainsBoolean) | Returns `true` if the stream contains at least one boolean; otherwise returns `f`... |
| `const`  | [containsInt16](#SerializerDataStreamcontainsInt16) | Returns `true` if the stream contains at least `count` `Serializer.DataStream.int16`... |
| `const`  | [containsInt32](#SerializerDataStreamcontainsInt32) | Returns `true` if the stream contains at least `count` `Serializer.DataStream.int32`... |
| `const`  | [containsInt64](#SerializerDataStreamcontainsInt64) | Returns `true` if the stream contains at least `count` `Serializer.DataStream.int64`... |
| `const`  | [containsInt8](#SerializerDataStreamcontainsInt8) | Returns `true` if the stream contains at least `count` `Serializer.DataStream.int8`... |
| `const`  | [containsNumber](#SerializerDataStreamcontainsNumber) | Returns `true` if the stream contains at least `count` numbers; otherwise returns ``... |
| `const`  | [containsString](#SerializerDataStreamcontainsString) | Returns `true` if the stream contains at least one string; otherwise returns `false`... |
| `const`  | [containsUInt16](#SerializerDataStreamcontainsUInt16) | Returns `true` if the stream contains at least `count` `Serializer.DataStream.uint16`... |
| `const`  | [containsUInt32](#SerializerDataStreamcontainsUInt32) | Returns `true` if the stream contains at least `count` `Serializer.DataStream.uint32`... |
| `const`  | [containsUInt64](#SerializerDataStreamcontainsUInt64) | Returns `true` if the stream contains at least `count` `Serializer.DataStream.uint64`... |
| `const`  | [containsUInt8](#SerializerDataStreamcontainsUInt8) | Returns `true` if the stream contains at least `count` `Serializer.DataStream.uint8`... |
| `@` `const`  | [fromBase64](#SerializerDataStreamfromBase64) | Creates a new stream containing the data of `data` decoded from Base64. Returns ``... |
| `@` `const`  | [fromBase64Url](#SerializerDataStreamfromBase64Url) | Creates a new stream containing the data of `data` decoded from Base64Url. Retu... |
| `@` `const`  | [fromUtf8Bytes](#SerializerDataStreamfromUtf8Bytes) | Creates a new stream containing the `count` first bytes from the `bytes` string. If ``... |
| `const`  | [getBoolean](#SerializerDataStreamgetBoolean) | Returns the next instance of boolean in the stream. If the stream does not co... |
| `const`  | [getInt16](#SerializerDataStreamgetInt16) | Returns the next instance of `Serializer.DataStream.int16` in the stream. If th... |
| `const`  | [getInt32](#SerializerDataStreamgetInt32) | Returns the next instance of `Serializer.DataStream.int32` in the stream. If th... |
| `const`  | [getInt64](#SerializerDataStreamgetInt64) | Returns the next instance of `Serializer.DataStream.int64` in the stream. If th... |
| `const`  | [getInt8](#SerializerDataStreamgetInt8) | Returns the next instance of `Serializer.DataStream.int8` in the stream. If the... |
| `const`  | [getNumber](#SerializerDataStreamgetNumber) | Returns the next instance of number in the stream. If the stream does not con... |
| `const`  | [getSome](#SerializerDataStreamgetSome) | Returns at most `count` bytes from the stream as an instance of `Serializer.Data`... |
| `const`  | [getString](#SerializerDataStreamgetString) | Returns the next instance of string in the stream. If the stream does not con... |
| `const`  | [getUInt16](#SerializerDataStreamgetUInt16) | Returns the next instance of `Serializer.DataStream.uint16` in the stream. If t... |
| `const`  | [getUInt32](#SerializerDataStreamgetUInt32) | Returns the next instance of `Serializer.DataStream.uint32` in the stream. If t... |
| `const`  | [getUInt64](#SerializerDataStreamgetUInt64) | Returns the next instance of `Serializer.DataStream.uint64` in the stream. If t... |
| `const`  | [getUInt8](#SerializerDataStreamgetUInt8) | Returns the next instance of `Serializer.DataStream.uint8` in the stream. If th... |
| `const`  | [isEmpty](#SerializerDataStreamisEmpty) | Returns `true` if the stream has no more data to read; otherwise returns `false`.  |
| `const`  | [new](#SerializerDataStreamnew) | Creates a new empty stream.  |
| `const`  | [read](#SerializerDataStreamread) | Returns this stream. This method is provided to allow the use of the stream i... |
| `const`  | [readBoolean](#SerializerDataStreamreadBoolean) | Returns the next instance of boolean in the stream and move the read cursor t... |
| `const`  | [readInt16](#SerializerDataStreamreadInt16) | Returns the next instance of `Serializer.DataStream.int16` in the stream and mo... |
| `const`  | [readInt32](#SerializerDataStreamreadInt32) | Returns the next instance of `Serializer.DataStream.int32` in the stream and mo... |
| `const`  | [readInt64](#SerializerDataStreamreadInt64) | Returns the next instance of `Serializer.DataStream.int64` in the stream and mo... |
| `const`  | [readInt8](#SerializerDataStreamreadInt8) | Returns the next instance of `Serializer.DataStream.int8` in the stream and mov... |
| `const`  | [readNumber](#SerializerDataStreamreadNumber) | Returns the next instance of number in the stream and move the read cursor to... |
| `const`  | [readSome](#SerializerDataStreamreadSome) | Returns at most `count` bytes from the stream as an instance of `Serializer.Data`... |
| `const`  | [readString](#SerializerDataStreamreadString) | Returns the next instance of string in the stream and move the read cursor to... |
| `const`  | [readUInt16](#SerializerDataStreamreadUInt16) | Returns the next instance of `Serializer.DataStream.uint16` in the stream and m... |
| `const`  | [readUInt32](#SerializerDataStreamreadUInt32) | Returns the next instance of `Serializer.DataStream.uint32` in the stream and m... |
| `const`  | [readUInt64](#SerializerDataStreamreadUInt64) | Returns the next instance of `Serializer.DataStream.uint64` in the stream and m... |
| `const`  | [readUInt8](#SerializerDataStreamreadUInt8) | Returns the next instance of `Serializer.DataStream.uint8` in the stream and mo... |
| `const`  | [remove](#SerializerDataStreamremove) | Moves the read cursor `count` bytes forward. The data before this position can ... |
| `const`  | [size](#SerializerDataStreamsize) | Returns the amount of remaining bytes after the read cursor.  |
| `const`  | [toBase64](#SerializerDataStreamtoBase64) | Returns a string containing the Base64 representation of the following bytes ... |
| `const`  | [toBase64Url](#SerializerDataStreamtoBase64Url) | Returns a string containing the Base64Url representation of the following byt... |
| `final` `const`  | [to_std_vector_uint8_t](#SerializerDataStreamto_std_vector_uint8_t) | Returns the pointer to the internal `std::vector<uint8_t>` instance.  |
| `const`  | [write](#SerializerDataStreamwrite) | Writes the content of `data` to the stream. The data can be an instance of `Seri`... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#SerializerDataStreamd_ptr) | Object data  |
| `@` `const`  | [g_lib](#SerializerDataStreamg_lib) | Global library handle  |



## Functions

* [toDataStream](#toDataStream)

## Descriptions

### Serializer.DataStream.<<

`def (self, data)`

Writes the content of `data` to the stream, then returns a reference to
the stream. The data can be an instance of [int8](mint.int-types#int8), [int16](mint.int-types#int16), [int32](mint.int-types#int32),
[int64](mint.int-types#int64), [uint8](mint.int-types#uint8), [uint16](mint.int-types#uint16), [uint32](mint.int-types#uint32), [uint64](mint.int-types#uint64), number, boolean, string
or `none`; otherwise the data is cast to string to get inserted in the
stream.

### Serializer.DataStream.>>

`def (self, data)`

Reads some data from the stream and stores it in `data`, then returns a
reference to the stream. The amount of data that is read depend on the
type of `data`. If the type is [int8](mint.int-types#int8), [int16](mint.int-types#int16), [int32](mint.int-types#int32),  [int64](mint.int-types#int64),
[uint8](mint.int-types#uint8), [uint16](mint.int-types#uint16), [uint32](mint.int-types#uint32), [uint64](mint.int-types#uint64), number, boolean or string, the
corresponding read function is used; otherwise the stream is passed to
the constructor of the type to get the data to store in `data`.

### Serializer.DataStream.containsBoolean

`def (const self)`

Returns `true` if the stream contains at least one boolean; otherwise
returns `false`.

### Serializer.DataStream.containsInt16

`def (const self, count = 1)`

Returns `true` if the stream contains at least `count` [int16](mint.int-types#int16); otherwise
returns `false`.

### Serializer.DataStream.containsInt32

`def (const self, count = 1)`

Returns `true` if the stream contains at least `count` [int32](mint.int-types#int32); otherwise
returns `false`.

### Serializer.DataStream.containsInt64

`def (const self, count = 1)`

Returns `true` if the stream contains at least `count` [int64](mint.int-types#int64); otherwise
returns `false`.

### Serializer.DataStream.containsInt8

`def (const self, count = 1)`

Returns `true` if the stream contains at least `count` [int8](mint.int-types#int8); otherwise
returns `false`.

### Serializer.DataStream.containsNumber

`def (const self, count = 1)`

Returns `true` if the stream contains at least `count` numbers; otherwise
returns `false`.

### Serializer.DataStream.containsString

`def (const self)`

Returns `true` if the stream contains at least one string; otherwise
returns `false`. A string is detected if the stream contains a byte with
the value `0`.

### Serializer.DataStream.containsUInt16

`def (const self, count = 1)`

Returns `true` if the stream contains at least `count` [uint16](mint.int-types#uint16); otherwise
returns `false`.

### Serializer.DataStream.containsUInt32

`def (const self, count = 1)`

Returns `true` if the stream contains at least `count` [uint32](mint.int-types#uint32); otherwise
returns `false`.

### Serializer.DataStream.containsUInt64

`def (const self, count = 1)`

Returns `true` if the stream contains at least `count` [uint64](mint.int-types#uint64); otherwise
returns `false`.

### Serializer.DataStream.containsUInt8

`def (const self, count = 1)`

Returns `true` if the stream contains at least `count` [uint8](mint.int-types#uint8); otherwise
returns `false`.

### Serializer.DataStream.d_ptr

`null`

Object data

### Serializer.DataStream.fromBase64

`def (data)`

Creates a new stream containing the data of `data` decoded from Base64.
Returns `none` if `data` is not a valid Base64 string.

### Serializer.DataStream.fromBase64Url

`def (data)`

Creates a new stream containing the data of `data` decoded from Base64Url.
Returns `none` if `data` is not a valid Base64Url string.

### Serializer.DataStream.fromUtf8Bytes

`def (bytes, count)`

Creates a new stream containing the `count` first bytes from the `bytes` string. If `count` is more than the
amount of bytes in the string, extra zero bytes are appended.

`def (bytes, from, count)`

Creates a new stream containing the `count` bytes from the `bytes` string starting from the byte at position
`from`. If `count` is more than the amount of bytes in the string, extra zero bytes are appended.

### Serializer.DataStream.g_lib

`lib ('libmint-serializer')`

Global library handle

### Serializer.DataStream.getBoolean

`def (const self)`

Returns the next instance of boolean in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.

### Serializer.DataStream.getInt16

`def (const self)`

Returns the next instance of [int16](mint.int-types#int16) in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.

`def (const self, count)`

Returns an array containing the next `count` instances of [int16](mint.int-types#int16) in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.

### Serializer.DataStream.getInt32

`def (const self)`

Returns the next instance of [int32](mint.int-types#int32) in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.

`def (const self, count)`

Returns an array containing the next `count` instances of [int32](mint.int-types#int32) in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.

### Serializer.DataStream.getInt64

`def (const self)`

Returns the next instance of [int64](mint.int-types#int64) in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.

`def (const self, count)`

Returns an array containing the next `count` instances of [int64](mint.int-types#int64) in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.

### Serializer.DataStream.getInt8

`def (const self)`

Returns the next instance of [int8](mint.int-types#int8) in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.

`def (const self, count)`

Returns an array containing the next `count` instances of [int8](mint.int-types#int8) in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.

### Serializer.DataStream.getNumber

`def (const self)`

Returns the next instance of number in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.

### Serializer.DataStream.getSome

`def (const self, count)`

Returns at most `count` bytes from the stream as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream). The read cursor is not
modified.

`def (const self, from, count)`

Returns at most `count` bytes from the stream starting from the `from` byte after the read cursor as an instance
of [Serializer.DataStream](serializer.data-stream#SerializerDataStream). The read cursor is not modified.

### Serializer.DataStream.getString

`def (const self)`

Returns the next instance of string in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.

`def (const self, from, length = none)`

Returns a string constructed with the data starting from the `from` byte
after the read cursor. If `length` is provided, it is used as a number of
byte to use; otherwise the data is used until the end of the stream. The
constructed string ends at the first byte of value `0` found or where no
more data is available. The read cursor is not modified.

### Serializer.DataStream.getUInt16

`def (const self)`

Returns the next instance of [uint16](mint.int-types#uint16) in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.

`def (const self, count)`

Returns an array containing the next `count` instances of [uint16](mint.int-types#uint16) in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.

### Serializer.DataStream.getUInt32

`def (const self)`

Returns the next instance of [uint32](mint.int-types#uint32) in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.

`def (const self, count)`

Returns an array containing the next `count` instances of [uint32](mint.int-types#uint32) in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.

### Serializer.DataStream.getUInt64

`def (const self)`

Returns the next instance of [uint64](mint.int-types#uint64) in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.

`def (const self, count)`

Returns an array containing the next `count` instances of [uint64](mint.int-types#uint64) in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.

### Serializer.DataStream.getUInt8

`def (const self)`

Returns the next instance of [uint8](mint.int-types#uint8) in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.

`def (const self, count)`

Returns an array containing the next `count` instances of [uint8](mint.int-types#uint8) in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.

### Serializer.DataStream.isEmpty

`def (const self)`

Returns `true` if the stream has no more data to read; otherwise returns
`false`.

### Serializer.DataStream.new

`def (self)`

Creates a new empty stream.

`def (self, other)`

Creates a new stream containing the data of `other`.

If `other` is an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream), this instance is
returned.

If `other` provides a `toDataStream` method, this method is used to
create the returned value; otherwise `other` is sent to the [write](#SerializerDataStreamwrite)
method to insert data in the stream.

### Serializer.DataStream.read

`def (self)`

Returns this stream. This method is provided to allow the use of the stream in a context where a stream is
expected, but no data is needed to be read from it.

### Serializer.DataStream.readBoolean

`def (self)`

Returns the next instance of boolean in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.

### Serializer.DataStream.readInt16

`def (self)`

Returns the next instance of [int16](mint.int-types#int16) in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.

### Serializer.DataStream.readInt32

`def (self)`

Returns the next instance of [int32](mint.int-types#int32) in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.

### Serializer.DataStream.readInt64

`def (self)`

Returns the next instance of [int64](mint.int-types#int64) in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.

### Serializer.DataStream.readInt8

`def (self)`

Returns the next instance of [int8](mint.int-types#int8) in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.

### Serializer.DataStream.readNumber

`def (self)`

Returns the next instance of number in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.

### Serializer.DataStream.readSome

`def (self, count)`

Returns at most `count` bytes from the stream as an instance of [Serializer.DataStream](serializer.data-stream#SerializerDataStream). The read cursor is moved
to the next byte right after the data.

### Serializer.DataStream.readString

`def (self)`

Returns the next instance of string in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.

### Serializer.DataStream.readUInt16

`def (self)`

Returns the next instance of [uint16](mint.int-types#uint16) in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.

### Serializer.DataStream.readUInt32

`def (self)`

Returns the next instance of [uint32](mint.int-types#uint32) in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.

### Serializer.DataStream.readUInt64

`def (self)`

Returns the next instance of [uint64](mint.int-types#uint64) in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.

### Serializer.DataStream.readUInt8

`def (self)`

Returns the next instance of [uint8](mint.int-types#uint8) in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.

### Serializer.DataStream.remove

`def (self, count)`

Moves the read cursor `count` bytes forward. The data before this
position can not be reached anymore.

### Serializer.DataStream.size

`def (const self)`

Returns the amount of remaining bytes after the read cursor.

### Serializer.DataStream.toBase64

`def (const self)`

Returns a string containing the Base64 representation of the following
bytes in the stream. 

### Serializer.DataStream.toBase64Url

`def (const self)`

Returns a string containing the Base64Url representation of the following
bytes in the stream. 

### Serializer.DataStream.to_std_vector_uint8_t

`def (const self)`

Returns the pointer to the internal `std::vector<uint8_t>` instance.

### Serializer.DataStream.write

`def (self, data)`

Writes the content of `data` to the stream. The data can be an instance
of [int8](mint.int-types#int8), [int16](mint.int-types#int16), [int32](mint.int-types#int32), [int64](mint.int-types#int64), [uint8](mint.int-types#uint8), [uint16](mint.int-types#uint16), [uint32](mint.int-types#uint32),
[uint64](mint.int-types#uint64), number, boolean, string or `none`; otherwise the data is cast
to string to get inserted in the stream.

### toDataStream

`def (self)`

Converts `self` to [Serializer.DataStream](serializer.data-stream#SerializerDataStream). If `value` is already a [Serializer.DataStream](serializer.data-stream#SerializerDataStream), the object is returned;
otherwise, if it provides a `toDataStream` method, the result of the method call is returned; otherwise, a new object
is created.

