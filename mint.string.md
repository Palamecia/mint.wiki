# Module

`load mint.string`


This module provides a set of functions to perform extra operations on strings.


# Functions

* [is_alnum](#is_alnum)
* [is_alpha](#is_alpha)
* [is_ascii](#is_ascii)
* [is_blank](#is_blank)
* [is_capitalized](#is_capitalized)
* [is_cntrl](#is_cntrl)
* [is_digit](#is_digit)
* [is_graph](#is_graph)
* [is_lower](#is_lower)
* [is_print](#is_print)
* [is_punct](#is_punct)
* [is_space](#is_space)
* [is_upper](#is_upper)
* [is_word](#is_word)
* [ltrim](#ltrim)
* [rtrim](#rtrim)
* [to_capitalized](#to_capitalized)
* [to_lower](#to_lower)
* [to_upper](#to_upper)
* [trim](#trim)

# Descriptions

## is_alnum

`def (str)`


Returns `true` if any character in `str` a decimal digit or a letter; otherwise
returns `false` .


## is_alpha

`def (str)`


Returns `true` if any character in `str` a letter; otherwise returns `false` .


## is_ascii

`def (str)`


Returns `true` if any character in `str` is ASCII; otherwise returns `false` .


## is_blank

`def (str)`


Returns `true` if any character in `str` a blank character; otherwise
returns `false` .


## is_capitalized

`def (str)`


Returns `true` if `str` is capitalized (the first character of each word is
uppercase and remaining characters are lowercase); otherwise returns `false` .


## is_cntrl

`def (str)`


Returns `true` if any character in `str` a control character; otherwise
returns `false` .


## is_digit

`def (str)`


Returns `true` if any character in `str` a decimal digit; otherwise returns
`false` .


## is_graph

`def (str)`


Returns `true` if any character in `str` has a graphical representation;
otherwise returns `false` .


## is_lower

`def (str)`


Returns `true` if any character in `str` is lowercase; otherwise
returns `false` .


## is_print

`def (str)`


Returns `true` if any character in `str` is printable; otherwise returns
`false` .


## is_punct

`def (str)`


Returns `true` if any character in `str` is a punctuation character; otherwise
returns `false` .


## is_space

`def (str)`


Returns `true` if any character in `str` a space character; otherwise
returns `false` .


## is_upper

`def (str)`


Returns `true` if any character in `str` is uppercase; otherwise
returns `false` .


## is_word

`def (str)`


Returns `true` if any character in `str` a decimal digit, a letter, or an
underscore (`'_'` ); otherwise returns `false` .


## ltrim

`def (str)`


Returns a new string after removing any leading whitespaces.


## rtrim

`def (str)`


Returns a new string after removing any trailing whitespaces.


## to_capitalized

`def (str)`


Returns a new string after replacing each first character of each word by
uppercase and remaining characters by lowercase.


## to_lower

`def (str)`


Returns a new string after replacing each character by lowercase.


## to_upper

`def (str)`


Returns a new string after replacing each character by uppercase.


## trim

`def (str)`


Returns a new string after removing any leading and trailing whitespaces.


