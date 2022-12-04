# Module `system.uri`

## Description

`load system.uri`

This module provides tools to works with Uniform Resource Identifiers (URI).

## Packages

* [[System|Package System]]

## Classes

### System.Url

This class manage an Uniform Resource Locator.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [escapeString](#SystemUrlescapeString) | Returns the content of `str` with special characters escaped to be inserted in ... |
| `@` `const`  | [fromFilePath](#SystemUrlfromFilePath) | Creates a new URL for a local file path.  |
| `const`  | [getFragment](#SystemUrlgetFragment) | Returns the fragment of the URL if it is defined; otherwise `none` is returned.  |
| `const`  | [getHost](#SystemUrlgetHost) | Returns the host of the URL if it is defined; otherwise `none` is returned.  |
| `const`  | [getParams](#SystemUrlgetParams) | Returns the parameters of the URL.  |
| `const`  | [getPassword](#SystemUrlgetPassword) | Returns the password of the URL if it is defined; otherwise `none` is returned.  |
| `const`  | [getPath](#SystemUrlgetPath) | Returns the path of the URL.  |
| `const`  | [getPort](#SystemUrlgetPort) | Returns the port of the URL if it is defined; otherwise `none` is returned.  |
| `const`  | [getQuery](#SystemUrlgetQuery) | Returns the query string of the URL if it is defined; otherwise `none` is retur... |
| `const`  | [getScheme](#SystemUrlgetScheme) | Returns the scheme part of the URL.  |
| `const`  | [getUserName](#SystemUrlgetUserName) | Returns the user name of the URL if it is defined; otherwise `none` is returned.  |
| `const`  | [isLocalFile](#SystemUrlisLocalFile) | Returns `true` if this URL is pointing to a local file path; otherwise returns ``... |
| `const`  | [new](#SystemUrlnew) | Creates a new URL for the ressource identified by `url`. The `desc` parameter is ... |
| `const`  | [setPath](#SystemUrlsetPath) | Sets the path of the URL to `path`.  |
| `const`  | [setScheme](#SystemUrlsetScheme) | Sets the scheme part of the URL to `scheme`.  |
| `const`  | [toFile](#SystemUrltoFile) | Returns the ressource identified by the URL as an instance of `System.Url.Syst`... |
| `const`  | [toString](#SystemUrltoString) | Returns a string representation of the URL.  |
| `@` `const`  | [unescapeString](#SystemUrlunescapeString) | Returns the content of `str` with special characters unescaped to be extracted ... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `class` | [Parser](#SystemUrlParser) | This class provides a parser to extract informations from an URL string.  |
| `@` `const`  | [ReDriveLetterPath](#SystemUrlReDriveLetterPath) |  |
| `final`  | [fragment](#SystemUrlfragment) |  |
| `final`  | [host](#SystemUrlhost) |  |
| `final`  | [params](#SystemUrlparams) |  |
| `final`  | [password](#SystemUrlpassword) |  |
| `final`  | [path](#SystemUrlpath) |  |
| `final`  | [port](#SystemUrlport) |  |
| `final`  | [query](#SystemUrlquery) |  |
| `final`  | [scheme](#SystemUrlscheme) |  |
| `final`  | [user](#SystemUrluser) |  |


### System.Url.Parser

This class provides a parser to extract informations from an URL string.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [fragment](#SystemUrlParserfragment) |  |
| `final`  | [host](#SystemUrlParserhost) |  |
| `final`  | [params](#SystemUrlParserparams) |  |
| `const`  | [parse](#SystemUrlParserparse) | Setups the object properties using the URL string given by `url`. Returns `true` ... |
| `const`  | [parsePath](#SystemUrlParserparsePath) |  |
| `const`  | [parseQuery](#SystemUrlParserparseQuery) |  |
| `final`  | [password](#SystemUrlParserpassword) |  |
| `final`  | [path](#SystemUrlParserpath) |  |
| `final`  | [port](#SystemUrlParserport) |  |
| `final`  | [query](#SystemUrlParserquery) |  |
| `final`  | [scheme](#SystemUrlParserscheme) |  |
| `@` `const`  | [unescapeString](#SystemUrlParserunescapeString) | Returns the content of `str` with escape sequences replaced by the correspondin... |
| `final`  | [user](#SystemUrlParseruser) |  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `@` `const`  | [ReNetloc](#SystemUrlParserReNetloc) |  |
| `@` `const`  | [ReUrl](#SystemUrlParserReUrl) |  |


### System.Urn

This class manage an Uniform Resource Name.



## Functions

* [toUrl](#toUrl)

## Descriptions

### System.Url.Parser.ReNetloc

`/^(?:([a-zA-Z0-9\+\-\.]*)(?::([a-zA-Z0-9\+\-\.]*))?@)?([a-zA-Z0-9\+\-\.]*)(?::([a-zA-Z0-9\+\-\.]*))?$/`

### System.Url.Parser.ReUrl

`/^(?:([a-zA-Z][a-zA-Z0-9\+\-\.]*):(?:\/\/)?)?([a-zA-Z0-9\+\-\.%_~!\$&'\(\)\*,;=:@\/]+)(?:\?([a-zA-Z0-9\+\-\.%_~!\$&'\(\)\*,;=:@\/\?]+))?(?:#([a-zA-Z0-9\+\-\.%_~!\$&'\(\)\*,;=:@\/\?]+))?$/`

### System.Url.Parser.fragment

`none`

### System.Url.Parser.host

`none`

### System.Url.Parser.params

`none`

### System.Url.Parser.parse

`def (self, url)`

Setups the object properties using the URL string given by `url`.
Returns `true` on success; otherwise returns `false`.

### System.Url.Parser.parsePath

`def (self, path)`

### System.Url.Parser.parseQuery

`def (self, query)`

### System.Url.Parser.password

`none`

### System.Url.Parser.path

`none`

### System.Url.Parser.port

`none`

### System.Url.Parser.query

`none`

### System.Url.Parser.scheme

`none`

### System.Url.Parser.unescapeString

`def (str)`

Returns the content of `str` with escape sequences replaced by the
corresponding character.

### System.Url.Parser.user

`none`

### System.Url.ReDriveLetterPath

`/^\/[a-zA-Z]:/`

### System.Url.escapeString

`def (const str)`

Returns the content of `str` with special characters escaped to be
inserted in an URL string.

### System.Url.fragment

`none`

### System.Url.fromFilePath

`def (const filePath)`

Creates a new URL for a local file path.

### System.Url.getFragment

`def (const self)`

Returns the fragment of the URL if it is defined; otherwise `none`
is returned.

### System.Url.getHost

`def (const self)`

Returns the host of the URL if it is defined; otherwise `none` is
returned.

### System.Url.getParams

`def (const self)`

Returns the parameters of the URL.

### System.Url.getPassword

`def (const self)`

Returns the password of the URL if it is defined; otherwise `none`
is returned.

### System.Url.getPath

`def (const self)`

Returns the path of the URL.

### System.Url.getPort

`def (const self)`

Returns the port of the URL if it is defined; otherwise `none` is
returned.

### System.Url.getQuery

`def (const self)`

Returns the query string of the URL if it is defined; otherwise `none`
is returned.

### System.Url.getScheme

`def (const self)`

Returns the scheme part of the URL.

### System.Url.getUserName

`def (const self)`

Returns the user name of the URL if it is defined; otherwise `none`
is returned.

### System.Url.host

`none`

### System.Url.isLocalFile

`def (const self)`

Returns `true` if this URL is pointing to a local file path; otherwise
returns `false`. A URL is a local file path if the scheme is "file".

### System.Url.new

`def (self, url)`

Creates a new URL for the ressource identified by `url`.

The `desc` parameter is used as a string and parsed to retrieve the ressource informations. The string must
be a valid URL.

Raises [Exception.ValueError](exception.exception#ExceptionValueError) on error.

### System.Url.params

`none`

### System.Url.password

`none`

### System.Url.path

`none`

### System.Url.port

`none`

### System.Url.query

`none`

### System.Url.scheme

`none`

### System.Url.setPath

`def (self, path)`

Sets the path of the URL to `path`.

### System.Url.setScheme

`def (self, scheme)`

Sets the scheme part of the URL to `scheme`.

### System.Url.toFile

`def (const self)`

Returns the ressource identified by the URL as an instance of
[System.File](system.file#SystemFile) or `none` if this URL is not pointing to a local file.

### System.Url.toString

`def (const self)`

Returns a string representation of the URL.

### System.Url.unescapeString

`def (const str)`

Returns the content of `str` with special characters unescaped to be
extracted from an URL string.

### System.Url.user

`none`

### toUrl

`def (self)`

Converts `self` to [System.Url](system.uri#SystemUrl). If `value` is already a [System.Url](system.uri#SystemUrl), the object is returned; otherwise, if it
provides a `toUrl` method, the result of the method call is returned; otherwise, a new object is created.

