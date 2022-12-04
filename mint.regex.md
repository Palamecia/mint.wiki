# Module `mint.regex`

## Description

`load mint.regex`

This module provides tools to extend regular expressions capabilities.

## Classes

### RegexMatch

This class provides a context to access match informations.

```mn
if match = RegexMatch(re.match(str)) {
    first = match.capturedText(1)
    second = match.capturedText(2)
}
```

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [capturedText](#RegexMatchcapturedText) | Returns the captured text at position `index`. The text returned for position `0`... |
| `const`  | [count](#RegexMatchcount) | Returns the number of captured texts including the whole match. ```mn
re = /Looking```... |
| `const`  | [length](#RegexMatchlength) | Returns the length of the captured text at position `index` in the original str... |
| `const`  | [new](#RegexMatchnew) | Creates a new context for `match`. If `match` is an empty match, `none` is returned.  |
| `const`  | [position](#RegexMatchposition) | Returns the position of the captured text at position `index` in the original s... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `class` | [Item](#RegexMatchItem) | Internal match item structure.  |
| `final`  | [matches](#RegexMatchmatches) | Internal match items.  |


### RegexMatch.Item

Internal match item structure.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [length](#RegexMatchItemlength) | Match item's length.  |
| `final`  | [matchString](#RegexMatchItemmatchString) | Match item's sub-string.  |
| `const`  | [new](#RegexMatchItemnew) | Creates a new match item with the givens `str` sub-string, `pos` position in text... |
| `final`  | [position](#RegexMatchItemposition) | Match item's position.  |



## Descriptions

### RegexMatch.Item.length

`0`

Match item's length.

### RegexMatch.Item.matchString

`''`

Match item's sub-string.

### RegexMatch.Item.new

`def (self, str, pos, len)`

Creates a new match item with the givens `str` sub-string, `pos`
position in text and `len` length.

### RegexMatch.Item.position

`0`

Match item's position.

### RegexMatch.capturedText

`def (self, index)`

Returns the captured text at position `index`. The text returned for
position `0` is the entire matched string. Each subsequent indexes
returns a string that matched a (capturing) subexpressions of the regexp.

```mn
re = /Looking for (\S+) (and (\S+))/
str = 'Looking for this and that'
if match = RegexMatch(re.match(str)) {
    match.capturedText(0)
    // gives 'Looking for this and that'
    match.capturedText(1)
    // gives 'this'
    match.capturedText(2)
    // gives 'and that'
    match.capturedText(3)
    // gives 'that'
}
```

### RegexMatch.count

`def (self)`

Returns the number of captured texts including the whole match.

```mn
re = /Looking for (\S+) (and (\S+))/
str = 'Looking for this and that'
if match = RegexMatch(re.match(str)) {
    match.count()
    // gives 4
}
```

### RegexMatch.length

`def (self, index)`

Returns the length of the captured text at position `index` in the original
string. If `index` is `0`, the length of the whole match is returned.

```mn
re = /Looking for (\S+) (and (\S+))/
str = 'Looking for this and that'
if match = RegexMatch(re.match(str)) {
    match.length(0)
    // gives 25
    match.length(1)
    // gives 4
    match.length(2)
    // gives 8
    match.length(3)
    // gives 4
}
```

### RegexMatch.matches

`[]`

Internal match items.

### RegexMatch.new

`def (self, match)`

Creates a new context for `match`. If `match` is an empty match, `none`
is returned.

### RegexMatch.position

`def (self, index)`

Returns the position of the captured text at position `index` in the
original string. If `index` is `0`, the position of the whole match is
returned.

```mn
re = /Looking for (\S+) (and (\S+))/
str = 'Looking for this and that'
if match = RegexMatch(re.match(str)) {
    match.position(0)
    // gives 0
    match.position(1)
    // gives 12
    match.position(2)
    // gives 17
    match.position(3)
    // gives 21
}
```

