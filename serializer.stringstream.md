# Module

`load serializer.stringstream`


This module provides the [[StringStream|serializer.stringstream#StringStream]] class which allow to use a string
object as a stream.


# Classes

## StringStream


This class provides an interface to use an instance of string as a stream.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [<<](#StringStream-1) | Writes the string `data` to the stream, and returns a reference to the stream.  |
| `+` `const`  | [>>](#StringStream-2) | Reads a word from the stream and stores it in `data` , then returns a referen... |
| `+` `const`  | [isEmpty](#StringStreamisEmpty) | Returns `true` if the current edited string has no more data to read; otherwi... |
| `+` `const`  | [new](#StringStreamnew) | Creates a new stream on the `str` object. If the object is an instance of str... |
| `-`  | [pos](#StringStreampos) | Internal read index. |
| `+` `const`  | [read](#StringStreamread) | Returns all remaining data from the string.  |
| `+` `const`  | [readChar](#StringStreamreadChar) | Returns the next character of the string and move the read index to the next ... |
| `+` `const`  | [readLine](#StringStreamreadLine) | Returns the next line from the string and move the read index to the next ele... |
| `+` `const`  | [readLines](#StringStreamreadLines) | Returns an iterator on each remaining lines of the string.  |
| `-` `const`  | [readUntil](#StringStreamreadUntil) | Reads data from the string until `delim` is found, and returns it. The read i... |
| `+` `const`  | [readWord](#StringStreamreadWord) | Returns the next word of the string and move the read index to the next eleme... |
| `-`  | [str](#StringStreamstr) | Internal string object. |
| `+` `const`  | [toString](#StringStreamtoString) | Returns the whole edited string.  |
| `+` `const`  | [write](#StringStreamwrite) | Appends `data` to the end of the string.  |


# Descriptions

## StringStream.<<

`def (self, data)`


Writes the string `data` to the stream, and returns a reference to the
stream.


## StringStream.>>

`def (self, data)`


Reads a word from the stream and stores it in `data` , then returns a
reference to the stream. Words are separated by whitespace (i.e., all
characters for which [[isSpace|mint.string#isSpace]] returns `true` ).

Leading whitespace are skipped.


## StringStream.isEmpty

`def (const self)`


Returns `true` if the current edited string has no more data to read;
otherwise returns `false` .


## StringStream.new

`def (self, str)`


Creates a new stream on the `str` object. If the object is an instance
of string, it will be directly used to be updated on write operations;
otherwise the object is cast to string using the `toString` method. The
writed data can then only be retrived by read operations.


## StringStream.pos

`0`

Internal read index.

## StringStream.read

`def (self)`


Returns all remaining data from the string.


## StringStream.readChar

`def (self)`


Returns the next character of the string and move the read index to the
next element.


## StringStream.readLine

`def (self)`


Returns the next line from the string and move the read index to the
next element. Data is read until a `'\n'` character is read or if the
end of stream is detected.


## StringStream.readLines

`def (self)`


Returns an iterator on each remaining lines of the string.


## StringStream.readUntil

`def (self, delim)`


Reads data from the string until `delim` is found, and returns it. The
read index of the stream is then moved to the first character
identified by `delim` .


## StringStream.readWord

`def (self)`


Returns the next word of the string and move the read index to the
next element. Words are separated by whitespace (i.e., all characters
for which [[isSpace|mint.string#isSpace]] returns `true` ).

Leading whitespace are skipped.


## StringStream.str

`null`

Internal string object.

## StringStream.toString

`def (const self)`


Returns the whole edited string.


## StringStream.write

`def (self, data)`


Appends `data` to the end of the string.


