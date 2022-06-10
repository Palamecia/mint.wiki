# Module

`load system.terminal`


This module provides tools to manage the terminal I/O.


# Packages

* [[System|Package System]]

# Classes

## System.Terminal


This class provides an interface to interact with a terminal for command
line scripts.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `const`  | [<<](#SystemTerminal-1) | Writes `data` to System.stdin, and returns a reference to the stream.  |
| `+` `const`  | [>>](#SystemTerminal-2) | Reads a all remaining data in System.stdin and stores it in `data` , then ret... |
| `+` `const`  | [blink](#SystemTerminalblink) | Changes the current printer style to blink.  |
| `+` `const`  | [blue](#SystemTerminalblue) | Changes the current printer foreground color to blue.  |
| `+` `const`  | [bold](#SystemTerminalbold) | Changes the current printer style to bold.  |
| `+` `const`  | [concealed](#SystemTerminalconcealed) | Changes the current printer style to concealed.  |
| `+` `const`  | [crossed](#SystemTerminalcrossed) | Changes the current printer style to crossed.  |
| `+` `const`  | [cyan](#SystemTerminalcyan) | Changes the current printer foreground color to cyan.  |
| `+` `const`  | [dark](#SystemTerminaldark) | Changes the current printer style to dark.  |
| `+` `const`  | [delete](#SystemTerminaldelete) | Flushes any buffered data.  |
| `-` `@`  | [g_lib](#SystemTerminalg_lib) | Global library handle. |
| `+` `const`  | [green](#SystemTerminalgreen) | Changes the current printer foreground color to green.  |
| `+` `const`  | [grey](#SystemTerminalgrey) | Changes the current printer foreground color to grey.  |
| `+` `@` `const`  | [isTerminal](#SystemTerminalisTerminal) | Returns `true` if the stream described by `stream` is a terminal; otherwise r... |
| `+` `const`  | [italic](#SystemTerminalitalic) | Changes the current printer style to italic.  |
| `+` `const`  | [magenta](#SystemTerminalmagenta) | Changes the current printer foreground color to magenta.  |
| `~` `const`  | [new](#SystemTerminalnew) | Internal constructor. |
| `+` `const`  | [onBlue](#SystemTerminalonBlue) | Changes the current printer background color to blue.  |
| `+` `const`  | [onCyan](#SystemTerminalonCyan) | Changes the current printer background color to cyan.  |
| `+` `const`  | [onGreen](#SystemTerminalonGreen) | Changes the current printer background color to green.  |
| `+` `const`  | [onGrey](#SystemTerminalonGrey) | Changes the current printer background color to grey.  |
| `+` `const`  | [onMagenta](#SystemTerminalonMagenta) | Changes the current printer background color to magenta.  |
| `+` `const`  | [onRed](#SystemTerminalonRed) | Changes the current printer background color to red.  |
| `+` `const`  | [onWhite](#SystemTerminalonWhite) | Changes the current printer background color to white.  |
| `+` `const`  | [onYellow](#SystemTerminalonYellow) | Changes the current printer background color to yellow.  |
| `+` `const`  | [read](#SystemTerminalread) | Reads all remaining data from System.stdin, and returns it as a string.  |
| `+` `const`  | [readChar](#SystemTerminalreadChar) | Reads the next character from System.stdin, and returns it as a string. Data ... |
| `+` `const`  | [readLine](#SystemTerminalreadLine) | Reads the next line from System.stdin, and returns it as a string. Data is re... |
| `+` `const`  | [readWord](#SystemTerminalreadWord) | Reads a word from System.stdin, and returns it as a string. Words are separat... |
| `+` `const`  | [red](#SystemTerminalred) | Changes the current printer foreground color to red.  |
| `+` `const`  | [reset](#SystemTerminalreset) | Resets the current printer background and foreground colors and style to defa... |
| `+` `const`  | [reverse](#SystemTerminalreverse) | Changes the current printer style to reverse.  |
| `+` `const`  | [underline](#SystemTerminalunderline) | Changes the current printer style to underline.  |
| `+` `const`  | [white](#SystemTerminalwhite) | Changes the current printer foreground color to white.  |
| `+` `const`  | [write](#SystemTerminalwrite) | Writes the content of `data` to System.stdout. Returns the number of bytes th... |
| `+` `const`  | [writeError](#SystemTerminalwriteError) | Writes the content of `data` to System.stderr. Returns the number of bytes th... |
| `+` `const`  | [yellow](#SystemTerminalyellow) | Changes the current printer foreground color to yellow.  |


# Constants

* [System.IO](#SystemIO)
* [System.stderr](#Systemstderr)
* [System.stdin](#Systemstdin)
* [System.stdout](#Systemstdout)

# Descriptions

## System.IO

`System.Terminal ()`

Global terminal instance

## System.Terminal.<<

`def (self, data)`


Writes `data` to [[System.stdin|system.terminal#Systemstdin]], and returns a reference to the
stream.


## System.Terminal.>>

`def (self, data)`


Reads a all remaining data in [[System.stdin|system.terminal#Systemstdin]] and stores it in `data` ,
then returns a reference to the terminal.


## System.Terminal.blink

`def (self)`


Changes the current printer style to blink.


## System.Terminal.blue

`def (self)`


Changes the current printer foreground color to blue.


## System.Terminal.bold

`def (self)`


Changes the current printer style to bold.


## System.Terminal.concealed

`def (self)`


Changes the current printer style to concealed.


## System.Terminal.crossed

`def (self)`


Changes the current printer style to crossed.


## System.Terminal.cyan

`def (self)`


Changes the current printer foreground color to cyan.


## System.Terminal.dark

`def (self)`


Changes the current printer style to dark.


## System.Terminal.delete

`def (self)`


Flushes any buffered data.


## System.Terminal.g_lib

`lib ('libmint-system')`

Global library handle.

## System.Terminal.green

`def (self)`


Changes the current printer foreground color to green.


## System.Terminal.grey

`def (self)`


Changes the current printer foreground color to grey.


## System.Terminal.isTerminal

`def (stream)`


Returns `true` if the stream described by `stream` is a terminal;
otherwise returns `false` .


## System.Terminal.italic

`def (self)`


Changes the current printer style to italic.


## System.Terminal.magenta

`def (self)`


Changes the current printer foreground color to magenta.


## System.Terminal.new

`none`

Internal constructor.

## System.Terminal.onBlue

`def (self)`


Changes the current printer background color to blue.


## System.Terminal.onCyan

`def (self)`


Changes the current printer background color to cyan.


## System.Terminal.onGreen

`def (self)`


Changes the current printer background color to green.


## System.Terminal.onGrey

`def (self)`


Changes the current printer background color to grey.


## System.Terminal.onMagenta

`def (self)`


Changes the current printer background color to magenta.


## System.Terminal.onRed

`def (self)`


Changes the current printer background color to red.


## System.Terminal.onWhite

`def (self)`


Changes the current printer background color to white.


## System.Terminal.onYellow

`def (self)`


Changes the current printer background color to yellow.


## System.Terminal.read

`def (self, delim = '\n')`


Reads all remaining data from [[System.stdin|system.terminal#Systemstdin]], and returns it as a
string.


## System.Terminal.readChar

`def (self)`


Reads the next character from [[System.stdin|system.terminal#Systemstdin]], and returns it as a
string. Data is read until a valid character is read or if the end
of input is detected.


## System.Terminal.readLine

`def (self)`


Reads the next line from [[System.stdin|system.terminal#Systemstdin]], and returns it as a string.
Data is read until a `'\n'` character is read or if the end of
input is detected.


## System.Terminal.readWord

`def (self)`


Reads a word from [[System.stdin|system.terminal#Systemstdin]], and returns it as a string. Words
are separated by whitespace (i.e., all characters for which [[isSpace|mint.string#isSpace]]
returns `true` ).

Leading whitespace are skipped.


## System.Terminal.red

`def (self)`


Changes the current printer foreground color to red.


## System.Terminal.reset

`def (self)`


Resets the current printer background and foreground colors and style
to default.


## System.Terminal.reverse

`def (self)`


Changes the current printer style to reverse.


## System.Terminal.underline

`def (self)`


Changes the current printer style to underline.


## System.Terminal.white

`def (self)`


Changes the current printer foreground color to white.


## System.Terminal.write

`def (self, data)`


Writes the content of `data` to [[System.stdout|system.terminal#Systemstdout]]. Returns the number
of bytes that were actually written.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.Terminal.writeError

`def (self, data)`


Writes the content of `data` to [[System.stderr|system.terminal#Systemstderr]]. Returns the number
of bytes that were actually written.

An instance of [[SystemError|exception.system#SystemError]] is raised on error.


## System.Terminal.yellow

`def (self)`


Changes the current printer foreground color to yellow.


## System.stderr

`2`

File descriptor for standard error output

## System.stdin

`0`

File descriptor for standard input

## System.stdout

`1`

File descriptor for standard output

