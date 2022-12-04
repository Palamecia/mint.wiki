# Module `system.terminal`

## Description

`load system.terminal`

This module provides tools to manage the terminal I/O.

## Packages

* [[System|Package System]]

## Classes

### System.Terminal

This class provides an interface to interact with a terminal for command
line scripts.

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [<<](#SystemTerminal-1) | Writes `data` to `System.Terminal.System.stdin`, and returns a reference to the s... |
| `const`  | [>>](#SystemTerminal-2) | Reads a all remaining data in `System.Terminal.System.stdin` and stores it in `data`... |
| `const`  | [blink](#SystemTerminalblink) | Changes the current printer style to blink.  |
| `const`  | [blue](#SystemTerminalblue) | Changes the current printer foreground color to blue.  |
| `const`  | [bold](#SystemTerminalbold) | Changes the current printer style to bold.  |
| `const`  | [clearLine](#SystemTerminalclearLine) | Clears the current line.  |
| `const`  | [clearToEndOfLine](#SystemTerminalclearToEndOfLine) | Clears from the terminal's cursor position to the end of the line.  |
| `const`  | [concealed](#SystemTerminalconcealed) | Changes the current printer style to concealed.  |
| `const`  | [crossed](#SystemTerminalcrossed) | Changes the current printer style to crossed.  |
| `const`  | [cyan](#SystemTerminalcyan) | Changes the current printer foreground color to cyan.  |
| `const`  | [dark](#SystemTerminaldark) | Changes the current printer style to dark.  |
| `const`  | [delete](#SystemTerminaldelete) | Flushes any buffered data.  |
| `const`  | [editLine](#SystemTerminaleditLine) | Starts an interactive edition of a line of text on the terminal. Returns the ... |
| `@` `const`  | [getCursorColumn](#SystemTerminalgetCursorColumn) | Returns the terminal's cursor current column number.  |
| `@` `const`  | [getCursorRow](#SystemTerminalgetCursorRow) | Returns the terminal's cursor current row number.  |
| `const`  | [getHandle](#SystemTerminalgetHandle) | Returns the handle used by `System.Terminal.System.Poller`.  |
| `@` `const`  | [getHeight](#SystemTerminalgetHeight) | Returns the terminal height in number of rows.  |
| `@` `const`  | [getWidth](#SystemTerminalgetWidth) | Returns the terminal width in number of columns.  |
| `const`  | [green](#SystemTerminalgreen) | Changes the current printer foreground color to green.  |
| `const`  | [grey](#SystemTerminalgrey) | Changes the current printer foreground color to grey.  |
| `@` `const`  | [isTerminal](#SystemTerminalisTerminal) | Returns `true` if the stream described by `stream` is a terminal; otherwise returns ``... |
| `const`  | [italic](#SystemTerminalitalic) | Changes the current printer style to italic.  |
| `const`  | [magenta](#SystemTerminalmagenta) | Changes the current printer foreground color to magenta.  |
| `@` `const`  | [moveCursorDown](#SystemTerminalmoveCursorDown) | Moves the terminal's cursor position `count` rows down.  |
| `@` `const`  | [moveCursorLeft](#SystemTerminalmoveCursorLeft) | Moves the terminal's cursor position `count` columns left.  |
| `@` `const`  | [moveCursorRight](#SystemTerminalmoveCursorRight) | Moves the terminal's cursor position `count` columns right.  |
| `@` `const`  | [moveCursorToStartOfLine](#SystemTerminalmoveCursorToStartOfLine) | Moves the terminal's cursor position to the begin of the current line.  |
| `@` `const`  | [moveCursorUp](#SystemTerminalmoveCursorUp) | Moves the terminal's cursor position `count` rows up.  |
| `const`  | [new](#SystemTerminalnew) | Creates a new terminal context instance.  |
| `const`  | [onBlue](#SystemTerminalonBlue) | Changes the current printer background color to blue.  |
| `const`  | [onCyan](#SystemTerminalonCyan) | Changes the current printer background color to cyan.  |
| `const`  | [onGreen](#SystemTerminalonGreen) | Changes the current printer background color to green.  |
| `const`  | [onGrey](#SystemTerminalonGrey) | Changes the current printer background color to grey.  |
| `const`  | [onMagenta](#SystemTerminalonMagenta) | Changes the current printer background color to magenta.  |
| `const`  | [onRed](#SystemTerminalonRed) | Changes the current printer background color to red.  |
| `const`  | [onWhite](#SystemTerminalonWhite) | Changes the current printer background color to white.  |
| `const`  | [onYellow](#SystemTerminalonYellow) | Changes the current printer background color to yellow.  |
| `const`  | [read](#SystemTerminalread) | Reads all remaining data from `System.Terminal.System.stdin`, and returns it as a ... |
| `const`  | [readChar](#SystemTerminalreadChar) | Reads the next character from `System.Terminal.System.stdin`, and returns it as a ... |
| `const`  | [readLine](#SystemTerminalreadLine) | Reads the next line from `System.Terminal.System.stdin`, and returns it as a st... |
| `const`  | [readWord](#SystemTerminalreadWord) | Reads a word from `System.Terminal.System.stdin`, and returns it as a string. W... |
| `const`  | [red](#SystemTerminalred) | Changes the current printer foreground color to red.  |
| `const`  | [reset](#SystemTerminalreset) | Resets the current printer background and foreground colors and style to defa... |
| `const`  | [reverse](#SystemTerminalreverse) | Changes the current printer style to reverse.  |
| `const`  | [setBraceMatcher](#SystemTerminalsetBraceMatcher) | Sets the callback function used to detect matching barces when calling `System`... |
| `const`  | [setCompletionGenerator](#SystemTerminalsetCompletionGenerator) | Sets the callback function used to update the completion list when calling `Sy`... |
| `@` `const`  | [setCursorPos](#SystemTerminalsetCursorPos) | Sets the terminal's cursor position to `row` and `column`.  |
| `const`  | [setHighlighter](#SystemTerminalsetHighlighter) | Sets the callback function used to highlight the input when calling `System.Te`... |
| `const`  | [setPrompt](#SystemTerminalsetPrompt) | Sets the callback function used to generate a prompt when calling `System.Term`... |
| `const`  | [underline](#SystemTerminalunderline) | Changes the current printer style to underline.  |
| `const`  | [wait](#SystemTerminalwait) | Waits until data is available on `System.Terminal.System.stdin`. If `timeout` is ... |
| `const`  | [white](#SystemTerminalwhite) | Changes the current printer foreground color to white.  |
| `const`  | [write](#SystemTerminalwrite) | Writes the content of `data` to `System.Terminal.System.stdout`. Returns an iterator... |
| `const`  | [writeError](#SystemTerminalwriteError) | Writes the content of `data` to `System.Terminal.System.stderr`. Returns an iterator... |
| `const`  | [yellow](#SystemTerminalyellow) | Changes the current printer foreground color to yellow.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [clone](#SystemTerminalclone) | Disable object copy.  |
| `final`  | [d_ptr](#SystemTerminald_ptr) | Object data.  |
| `@` `const`  | [g_lib](#SystemTerminalg_lib) | Global library handle.  |



## Constants

* [System.IO](#SystemIO)
* [System.stderr](#Systemstderr)
* [System.stdin](#Systemstdin)
* [System.stdout](#Systemstdout)

## Descriptions

### System.IO

`System.Terminal ()`

Global terminal instance

### System.Terminal.<<

`def (const self, data)`

Writes `data` to [System.stdin](system.terminal#Systemstdin), and returns a reference to the
stream.

### System.Terminal.>>

`def (const self, data)`

Reads a all remaining data in [System.stdin](system.terminal#Systemstdin) and stores it in `data`,
then returns a reference to the terminal.

### System.Terminal.blink

`def (const self)`

Changes the current printer style to blink.

### System.Terminal.blue

`def (const self)`

Changes the current printer foreground color to blue.

### System.Terminal.bold

`def (const self)`

Changes the current printer style to bold.

### System.Terminal.clearLine

`def (const self)`

Clears the current line.

### System.Terminal.clearToEndOfLine

`def (const self)`

Clears from the terminal's cursor position to the end of the line.

### System.Terminal.clone

`none`

Disable object copy.

### System.Terminal.concealed

`def (const self)`

Changes the current printer style to concealed.

### System.Terminal.crossed

`def (const self)`

Changes the current printer style to crossed.

### System.Terminal.cyan

`def (const self)`

Changes the current printer foreground color to cyan.

### System.Terminal.d_ptr

`null`

Object data.

### System.Terminal.dark

`def (const self)`

Changes the current printer style to dark.

### System.Terminal.delete

`def (self)`

Flushes any buffered data.

### System.Terminal.editLine

`def (const self)`

Starts an interactive edition of a line of text on the terminal. Returns
the whole text if validated using enter; otherwise returns `none`.

### System.Terminal.g_lib

`lib ('libmint-system')`

Global library handle.

### System.Terminal.getCursorColumn

`def ()`

Returns the terminal's cursor current column number.

### System.Terminal.getCursorRow

`def ()`

Returns the terminal's cursor current row number.

### System.Terminal.getHandle

`def (const self)`

Returns the handle used by [System.Poller](system.poller#SystemPoller).

### System.Terminal.getHeight

`def ()`

Returns the terminal height in number of rows.

### System.Terminal.getWidth

`def ()`

Returns the terminal width in number of columns.

### System.Terminal.green

`def (const self)`

Changes the current printer foreground color to green.

### System.Terminal.grey

`def (const self)`

Changes the current printer foreground color to grey.

### System.Terminal.isTerminal

`def (stream)`

Returns `true` if the stream described by `stream` is a terminal;
otherwise returns `false`.

### System.Terminal.italic

`def (const self)`

Changes the current printer style to italic.

### System.Terminal.magenta

`def (const self)`

Changes the current printer foreground color to magenta.

### System.Terminal.moveCursorDown

`def (count = 1)`

Moves the terminal's cursor position `count` rows down.

### System.Terminal.moveCursorLeft

`def (count = 1)`

Moves the terminal's cursor position `count` columns left.

### System.Terminal.moveCursorRight

`def (count = 1)`

Moves the terminal's cursor position `count` columns right.

### System.Terminal.moveCursorToStartOfLine

`def ()`

Moves the terminal's cursor position to the begin of the current line.

### System.Terminal.moveCursorUp

`def (count = 1)`

Moves the terminal's cursor position `count` rows up.

### System.Terminal.new

`def (self)`

Creates a new terminal context instance.

### System.Terminal.onBlue

`def (const self)`

Changes the current printer background color to blue.

### System.Terminal.onCyan

`def (const self)`

Changes the current printer background color to cyan.

### System.Terminal.onGreen

`def (const self)`

Changes the current printer background color to green.

### System.Terminal.onGrey

`def (const self)`

Changes the current printer background color to grey.

### System.Terminal.onMagenta

`def (const self)`

Changes the current printer background color to magenta.

### System.Terminal.onRed

`def (const self)`

Changes the current printer background color to red.

### System.Terminal.onWhite

`def (const self)`

Changes the current printer background color to white.

### System.Terminal.onYellow

`def (const self)`

Changes the current printer background color to yellow.

### System.Terminal.read

`def (const self, delim = '\n')`

Reads all remaining data from [System.stdin](system.terminal#Systemstdin), and returns it as a
string.

### System.Terminal.readChar

`def (const self)`

Reads the next character from [System.stdin](system.terminal#Systemstdin), and returns it as a
string. Data is read until a valid character is read or if the end
of input is detected.

### System.Terminal.readLine

`def (const self)`

Reads the next line from [System.stdin](system.terminal#Systemstdin), and returns it as a string.
Data is read until a `'\n'` character is read or if the end of
input is detected.

### System.Terminal.readWord

`def (const self)`

Reads a word from [System.stdin](system.terminal#Systemstdin), and returns it as a string. Words
are separated by whitespace (i.e., all characters for which [isSpace](mint.string#isSpace)
returns `true`).

Leading whitespace are skipped.

### System.Terminal.red

`def (const self)`

Changes the current printer foreground color to red.

### System.Terminal.reset

`def (const self)`

Resets the current printer background and foreground colors and style
to default.

### System.Terminal.reverse

`def (const self)`

Changes the current printer style to reverse.

### System.Terminal.setBraceMatcher

`def (self, matcher)`

Sets the callback function used to detect matching barces when
calling [editLine](#SystemTerminaleditLine). The `matcher` parameter must be a function
taking the edited string and the current cursor position (as a string
index) and returning an iterator containing `true` if the edited text
is balanced or `false` otherwise and the offset of the matching brace.
It can also be a string containing each opening brace directly
followed by its clossing brace. Each braces in this string must be
an ASCII character.

### System.Terminal.setCompletionGenerator

`def (self, completer)`

Sets the callback function used to update the completion list when
calling [editLine](#SystemTerminaleditLine). The `completer` parameter must be a function
taking the edited string and the current cursor position (as a string
index) and returning an iterator of iterators containing the completion
token and its start position in the input string.

### System.Terminal.setCursorPos

`def (row, column)`

Sets the terminal's cursor position to `row` and `column`.

### System.Terminal.setHighlighter

`def (self, highlighter)`

Sets the callback function used to highlight the input when calling
[editLine](#SystemTerminaleditLine). The `highlighter` parameter must be a function
taking the edited string and the current cursor position (as a string
index) and returning the highlighted string. Highlight should be done
using ANSI escape codes.

### System.Terminal.setPrompt

`def (self, prompt)`

Sets the callback function used to generate a prompt when calling
[editLine](#SystemTerminaleditLine). The `prompt` parameter must be a function taking
the current input row count as parameter. It can also be a prompt
message as a string value.

### System.Terminal.underline

`def (const self)`

Changes the current printer style to underline.

### System.Terminal.wait

`def (const self, timeout = none)`

Waits until data is available on [System.stdin](system.terminal#Systemstdin). If `timeout` is given,
the wait stop after `timeout` milliseconds if [System.stdin](system.terminal#Systemstdin) still
have no data to read.

Returns `true` if data is available on [System.stdin](system.terminal#Systemstdin); otherwise
returns `false` if the wait timed out.

After a call to this method, the event is reseted.

### System.Terminal.white

`def (const self)`

Changes the current printer foreground color to white.

### System.Terminal.write

`def (const self, data)`

Writes the content of `data` to [System.stdout](system.terminal#Systemstdout). Returns an iterator
containing `true` and the amount of sent data in bytes if the data
was successfully sent to the peer; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Terminal.writeError

`def (const self, data)`

Writes the content of `data` to [System.stderr](system.terminal#Systemstderr). Returns an iterator
containing `true` and the amount of sent data in bytes if the data
was successfully sent to the peer; otherwise returns `false`.

Raises [Exception.SystemError](exception.system#ExceptionSystemError) on error.

### System.Terminal.yellow

`def (const self)`

Changes the current printer foreground color to yellow.

### System.stderr

`2`

File descriptor for standard error output

### System.stdin

`0`

File descriptor for standard input

### System.stdout

`1`

File descriptor for standard output

