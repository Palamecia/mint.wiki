# Module

`load serializer.datastream`


This module provides the [[DataStream|serializer.datastream#DataStream]] class which allow to manipulate raw
data.


# Classes

## DataStream


This class provides an interface for reading and writing raw data. It is mean
to be used by any code that perform low level operations.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [<<](#DataStream-1) | Writes the content of `data` to the stream, then returns a reference to the s... |
| `+` `const`  | [>>](#DataStream-2) | Reads some data from the stream and stores it in `data` , then returns a refe... |
| `+` `const`  | [containsBoolean](#DataStreamcontainsBoolean) | Returns `true` if the stream contains at least one boolean; otherwise returns... |
| `+` `const`  | [containsInt16](#DataStreamcontainsInt16) | Returns `true` if the stream contains at least `count` int16; otherwise retur... |
| `+` `const`  | [containsInt32](#DataStreamcontainsInt32) | Returns `true` if the stream contains at least `count` int32; otherwise retur... |
| `+` `const`  | [containsInt64](#DataStreamcontainsInt64) | Returns `true` if the stream contains at least `count` int64; otherwise retur... |
| `+` `const`  | [containsInt8](#DataStreamcontainsInt8) | Returns `true` if the stream contains at least `count` int8; otherwise return... |
| `+` `const`  | [containsNumber](#DataStreamcontainsNumber) | Returns `true` if the stream contains at least `count` numbers; otherwise ret... |
| `+` `const`  | [containsString](#DataStreamcontainsString) | Returns `true` if the stream contains at least one string; otherwise returns ... |
| `+` `const`  | [containsUInt16](#DataStreamcontainsUInt16) | Returns `true` if the stream contains at least `count` uint16; otherwise retu... |
| `+` `const`  | [containsUInt32](#DataStreamcontainsUInt32) | Returns `true` if the stream contains at least `count` uint32; otherwise retu... |
| `+` `const`  | [containsUInt64](#DataStreamcontainsUInt64) | Returns `true` if the stream contains at least `count` uint64; otherwise retu... |
| `+` `const`  | [containsUInt8](#DataStreamcontainsUInt8) | Returns `true` if the stream contains at least `count` uint8; otherwise retur... |
| `-` `@` `const`  | [createArray](#DataStreamcreateArray) | Creates a new array initialised with `count` instances of the `type` type.  |
| `-`  | [d_ptr](#DataStreamd_ptr) | Object data |
| `-` `@`  | [g_lib](#DataStreamg_lib) | Global library handle |
| `+` `const`  | [getBoolean](#DataStreamgetBoolean) | Returns the next instance of boolean in the stream. If the stream does not co... |
| `+` `const`  | [getInt16](#DataStreamgetInt16) | Returns the next instance of int16 in the stream. If the stream does not cont... |
| `+` `const`  | [getInt32](#DataStreamgetInt32) | Returns the next instance of int32 in the stream. If the stream does not cont... |
| `+` `const`  | [getInt64](#DataStreamgetInt64) | Returns the next instance of int64 in the stream. If the stream does not cont... |
| `+` `const`  | [getInt8](#DataStreamgetInt8) | Returns the next instance of int8 in the stream. If the stream does not conta... |
| `+` `const`  | [getNumber](#DataStreamgetNumber) | Returns the next instance of number in the stream. If the stream does not con... |
| `+` `const`  | [getString](#DataStreamgetString) | Returns the next instance of string in the stream. If the stream does not con... |
| `+` `const`  | [getUInt16](#DataStreamgetUInt16) | Returns the next instance of uint16 in the stream. If the stream does not con... |
| `+` `const`  | [getUInt32](#DataStreamgetUInt32) | Returns the next instance of uint32 in the stream. If the stream does not con... |
| `+` `const`  | [getUInt64](#DataStreamgetUInt64) | Returns the next instance of uint64 in the stream. If the stream does not con... |
| `+` `const`  | [getUInt8](#DataStreamgetUInt8) | Returns the next instance of uint8 in the stream. If the stream does not cont... |
| `+` `const`  | [isEmpty](#DataStreamisEmpty) | Returns `true` if the stream has no more data to read; otherwise returns `fa`... |
| `+` `const`  | [new](#DataStreamnew) | Creates a new empty stream.  |
| `+` `const`  | [readBoolean](#DataStreamreadBoolean) | Returns the next instance of boolean in the stream and move the read cursor t... |
| `+` `const`  | [readInt16](#DataStreamreadInt16) | Returns the next instance of int16 in the stream and move the read cursor to ... |
| `+` `const`  | [readInt32](#DataStreamreadInt32) | Returns the next instance of int32 in the stream and move the read cursor to ... |
| `+` `const`  | [readInt64](#DataStreamreadInt64) | Returns the next instance of int64 in the stream and move the read cursor to ... |
| `+` `const`  | [readInt8](#DataStreamreadInt8) | Returns the next instance of int8 in the stream and move the read cursor to t... |
| `+` `const`  | [readNumber](#DataStreamreadNumber) | Returns the next instance of number in the stream and move the read cursor to... |
| `+` `const`  | [readString](#DataStreamreadString) | Returns the next instance of string in the stream and move the read cursor to... |
| `+` `const`  | [readUInt16](#DataStreamreadUInt16) | Returns the next instance of uint16 in the stream and move the read cursor to... |
| `+` `const`  | [readUInt32](#DataStreamreadUInt32) | Returns the next instance of uint32 in the stream and move the read cursor to... |
| `+` `const`  | [readUInt64](#DataStreamreadUInt64) | Returns the next instance of uint64 in the stream and move the read cursor to... |
| `+` `const`  | [readUInt8](#DataStreamreadUInt8) | Returns the next instance of uint8 in the stream and move the read cursor to ... |
| `+` `const`  | [remove](#DataStreamremove) | Moves the read cursor `count` bytes forward. The data before this position ca... |
| `+` `const`  | [size](#DataStreamsize) | Returns the amount of remaining bytes after the read cursor.  |
| `+` `const`  | [to_std_vector_uint8_t](#DataStreamto_std_vector_uint8_t) | Returns the pointer to the internal `std::vector<uint8_t>` instance.  |
| `+` `const`  | [write](#DataStreamwrite) | Writes the content of `data` to the stream. The data can be an instance of in... |


# Descriptions

## DataStream.<<

`def (self, data)`


Writes the content of `data` to the stream, then returns a reference to
the stream. The data can be an instance of [[int8|mint.inttypes#int8]], [[int16|mint.inttypes#int16]], [[int32|mint.inttypes#int32]],
[[int64|mint.inttypes#int64]], [[uint8|mint.inttypes#uint8]], [[uint16|mint.inttypes#uint16]], [[uint32|mint.inttypes#uint32]], [[uint64|mint.inttypes#uint64]], number, boolean, string
or `none` ; otherwise the data is cast to string to get inserted in the
stream.


## DataStream.>>

`def (self, data)`


Reads some data from the stream and stores it in `data` , then returns a
reference to the stream. The amount of data that is read depend on the
type of `data` . If the type is [[int8|mint.inttypes#int8]], [[int16|mint.inttypes#int16]], [[int32|mint.inttypes#int32]], [[int64|mint.inttypes#int64]],
[[uint8|mint.inttypes#uint8]], [[uint16|mint.inttypes#uint16]], [[uint32|mint.inttypes#uint32]], [[uint64|mint.inttypes#uint64]], number, boolean or string, the
corresponding read function is used; otherwise the stream is passed to
the constructor of the type to get the data to store in `data` .


## DataStream.containsBoolean

`def (const self)`


Returns `true` if the stream contains at least one boolean; otherwise
returns `false` .


## DataStream.containsInt16

`def (const self, count = 1)`


Returns `true` if the stream contains at least `count` [[int16|mint.inttypes#int16]]; otherwise
returns `false` .


## DataStream.containsInt32

`def (const self, count = 1)`


Returns `true` if the stream contains at least `count` [[int32|mint.inttypes#int32]]; otherwise
returns `false` .


## DataStream.containsInt64

`def (const self, count = 1)`


Returns `true` if the stream contains at least `count` [[int64|mint.inttypes#int64]]; otherwise
returns `false` .


## DataStream.containsInt8

`def (const self, count = 1)`


Returns `true` if the stream contains at least `count` [[int8|mint.inttypes#int8]]; otherwise
returns `false` .


## DataStream.containsNumber

`def (const self, count = 1)`


Returns `true` if the stream contains at least `count` numbers; otherwise
returns `false` .


## DataStream.containsString

`def (const self)`


Returns `true` if the stream contains at least one string; otherwise
returns `false` . A string is detected if the stream contains a byte with
the value `0` .


## DataStream.containsUInt16

`def (const self, count = 1)`


Returns `true` if the stream contains at least `count` [[uint16|mint.inttypes#uint16]]; otherwise
returns `false` .


## DataStream.containsUInt32

`def (const self, count = 1)`


Returns `true` if the stream contains at least `count` [[uint32|mint.inttypes#uint32]]; otherwise
returns `false` .


## DataStream.containsUInt64

`def (const self, count = 1)`


Returns `true` if the stream contains at least `count` [[uint64|mint.inttypes#uint64]]; otherwise
returns `false` .


## DataStream.containsUInt8

`def (const self, count = 1)`


Returns `true` if the stream contains at least `count` [[uint8|mint.inttypes#uint8]]; otherwise
returns `false` .


## DataStream.createArray

`def (type, count)`


Creates a new array initialised with `count` instances of the `type` type.


## DataStream.d_ptr

`null`

Object data

## DataStream.g_lib

`lib ('libmint-serializer')`

Global library handle

## DataStream.getBoolean

`def (const self)`


Returns the next instance of boolean in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.


## DataStream.getInt16

`def (const self)`


Returns the next instance of [[int16|mint.inttypes#int16]] in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.


`def (const self, count)`


Returns an array containing the next `count` instances of [[int16|mint.inttypes#int16]] in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.


## DataStream.getInt32

`def (const self)`


Returns the next instance of [[int32|mint.inttypes#int32]] in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.


`def (const self, count)`


Returns an array containing the next `count` instances of [[int32|mint.inttypes#int32]] in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.


## DataStream.getInt64

`def (const self)`


Returns the next instance of [[int64|mint.inttypes#int64]] in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.


`def (const self, count)`


Returns an array containing the next `count` instances of [[int64|mint.inttypes#int64]] in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.


## DataStream.getInt8

`def (const self)`


Returns the next instance of [[int8|mint.inttypes#int8]] in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.


`def (const self, count)`


Returns an array containing the next `count` instances of [[int8|mint.inttypes#int8]] in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.


## DataStream.getNumber

`def (const self)`


Returns the next instance of number in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.


## DataStream.getString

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


## DataStream.getUInt16

`def (const self)`


Returns the next instance of [[uint16|mint.inttypes#uint16]] in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.


`def (const self, count)`


Returns an array containing the next `count` instances of [[uint16|mint.inttypes#uint16]] in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.


## DataStream.getUInt32

`def (const self)`


Returns the next instance of [[uint32|mint.inttypes#uint32]] in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.


`def (const self, count)`


Returns an array containing the next `count` instances of [[uint32|mint.inttypes#uint32]] in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.


## DataStream.getUInt64

`def (const self)`


Returns the next instance of [[uint64|mint.inttypes#uint64]] in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.


`def (const self, count)`


Returns an array containing the next `count` instances of [[uint64|mint.inttypes#uint64]] in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.


## DataStream.getUInt8

`def (const self)`


Returns the next instance of [[uint8|mint.inttypes#uint8]] in the stream. If the stream does not
contains enough data, `none` is returned instead. The read cursor is not
modified.


`def (const self, count)`


Returns an array containing the next `count` instances of [[uint8|mint.inttypes#uint8]] in the
stream. If the stream does not contains enough data, `none` is returned
instead. The read cursor is not modified.


## DataStream.isEmpty

`def (const self)`


Returns `true` if the stream has no more data to read; otherwise returns
`false` .


## DataStream.new

`def (self)`


Creates a new empty stream.


`def (self, other)`


Creates a new stream containing the data of `other` .

If `other` is an instance of [[DataStream|serializer.datastream#DataStream]], this instance is returned.

If `other` provides a `toDataStream` method, this method is used to
create the returned value; otherwise `other` is sent to the [write](#DataStreamwrite)
methode to insert data in the stream.


## DataStream.readBoolean

`def (self)`


Returns the next instance of boolean in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.


## DataStream.readInt16

`def (self)`


Returns the next instance of [[int16|mint.inttypes#int16]] in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.


## DataStream.readInt32

`def (self)`


Returns the next instance of [[int32|mint.inttypes#int32]] in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.


## DataStream.readInt64

`def (self)`


Returns the next instance of [[int64|mint.inttypes#int64]] in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.


## DataStream.readInt8

`def (self)`


Returns the next instance of [[int8|mint.inttypes#int8]] in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.


## DataStream.readNumber

`def (self)`


Returns the next instance of number in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.


## DataStream.readString

`def (self)`


Returns the next instance of string in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.


## DataStream.readUInt16

`def (self)`


Returns the next instance of [[uint16|mint.inttypes#uint16]] in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.


## DataStream.readUInt32

`def (self)`


Returns the next instance of [[uint32|mint.inttypes#uint32]] in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.


## DataStream.readUInt64

`def (self)`


Returns the next instance of [[uint64|mint.inttypes#uint64]] in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.


## DataStream.readUInt8

`def (self)`


Returns the next instance of [[uint8|mint.inttypes#uint8]] in the stream and move the read
cursor to the next byte right after the data. If the stream does not
contains enough data, `none` is returned instead and the read cursor
is not modified.


## DataStream.remove

`def (self, count)`


Moves the read cursor `count` bytes forward. The data before this
position can not be reached anymore.


## DataStream.size

`def (const self)`


Returns the amount of remaining bytes after the read cursor.


## DataStream.to_std_vector_uint8_t

`def (const self)`


Returns the pointer to the internal `std::vector<uint8_t>` instance.


## DataStream.write

`def (self, data)`


Writes the content of `data` to the stream. The data can be an instance
of [[int8|mint.inttypes#int8]], [[int16|mint.inttypes#int16]], [[int32|mint.inttypes#int32]], [[int64|mint.inttypes#int64]], [[uint8|mint.inttypes#uint8]], [[uint16|mint.inttypes#uint16]], [[uint32|mint.inttypes#uint32]],
[[uint64|mint.inttypes#uint64]], number, boolean, string or `none` ; otherwise the data is cast
to string to get inserted in the stream.


