# Module

`load mint.regex`


This module provides tools to extend regular expressions capabilities.


# Classes

## RegexMatch


This class provides a context to access match informations.

Example :
```mint
if match = RegexMatch(re.match(str)) {
    first = match.capturedText(1)
    second = match.capturedText(2)
}
```


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-` `class` | [Item](#RegexMatchItem) |  |
| `+`  | [capturedText](#RegexMatchcapturedText) | Returns the captured text at position `index` . The text returned for positio... |
| `+`  | [count](#RegexMatchcount) | Returns the number of captured texts including the whole match. Example : ``... |
| `+`  | [length](#RegexMatchlength) | Returns the length of the captured text at position `index` in the original s... |
| `-`  | [matches](#RegexMatchmatches) |  |
| `+`  | [new](#RegexMatchnew) | Creates a new context for `match` . If `match` is an empty match, `none` is r... |
| `+`  | [position](#RegexMatchposition) | Returns the position of the captured text at position `index` in the original... |

## RegexMatch.Item



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [length](#RegexMatchItemlength) |  |
| `+`  | [matchString](#RegexMatchItemmatchString) |  |
| `+`  | [new](#RegexMatchItemnew) |  |
| `+`  | [position](#RegexMatchItemposition) |  |


# Descriptions

## RegexMatch.Item.length

`0`



## RegexMatch.Item.matchString

`''`



## RegexMatch.Item.new

`def (self, str, pos, len)`



## RegexMatch.Item.position

`0`



## RegexMatch.capturedText

`def (self, index)`


Returns the captured text at position `index` . The text returned for
position `0` is the entire matched string. Each subsequent indexes
returns a string that matched a (capturing) subexpression of the regexp.

Example :
```mint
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


## RegexMatch.count

`def (self)`


Returns the number of captured texts including the whole match.

Example :
```mint
re = /Looking for (\S+) (and (\S+))/
str = 'Looking for this and that'
if match = RegexMatch(re.match(str)) {
    match.count()
    // gives 4
}
```


## RegexMatch.length

`def (self, index)`


Returns the length of the captured text at position `index` in the original
string. If `index` is `0` , the length of the whole match is returned.

Example :
```mint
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


## RegexMatch.matches

`[]`



## RegexMatch.new

`def (self, match)`


Creates a new context for `match` . If `match` is an empty match, `none`
is returned.


## RegexMatch.position

`def (self, index)`


Returns the position of the captured text at position `index` in the
original string. If `index` is `0` , the position of the whole match is
returned.

Example :
```mint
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


