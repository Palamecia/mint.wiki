# Module `mint.lexical-handler`

## Description

`load mint.lexical-handler`

This module provides the [LexicalHandler](mint.lexical-handler#LexicalHandler) class which provides an interface
to parse a mint script and get callbacks on each token.

## Enums

### LexicalHandler.Token

This enum describes the token types used in the [onToken](onToken) method.

| Constant | Value | Description |
|----------|-------|-------------|
| [Amp](#LexicalHandlerTokenAmp) | `51` | The token is a `&` operator.  |
| [AmpEqual](#LexicalHandlerTokenAmpEqual) | `65` | The token is a `&=` operator.  |
| [As](#LexicalHandlerTokenAs) | `0` | The token is an `as` operator.  |
| [Assert](#LexicalHandlerTokenAssert) | `1` | The token is an `assert` keyword.  |
| [Asterisk](#LexicalHandlerTokenAsterisk) | `87` | The token is a `*` operator.  |
| [AsteriskEqual](#LexicalHandlerTokenAsteriskEqual) | `60` | The token is a `*=` operator.  |
| [Async](#LexicalHandlerTokenAsync) | `2` | The token is an `async` keyword.  |
| [At](#LexicalHandlerTokenAt) | `42` | The token is a `@` operator.  |
| [Await](#LexicalHandlerTokenAwait) | `3` | The token is an `await` keyword.  |
| [BackSlash](#LexicalHandlerTokenBackSlash) | `44` | The token is a `\` operator.  |
| [Break](#LexicalHandlerTokenBreak) | `4` | The token is a `break` keyword.  |
| [Caret](#LexicalHandlerTokenCaret) | `50` | The token is a `^` or `xor` operator.  |
| [CaretEqual](#LexicalHandlerTokenCaretEqual) | `67` | The token is a `^=` operator.  |
| [Case](#LexicalHandlerTokenCase) | `5` | The token is a `case` keyword.  |
| [Catch](#LexicalHandlerTokenCatch) | `6` | The token is a `catch` keyword.  |
| [Class](#LexicalHandlerTokenClass) | `7` | The token is a `class` keyword.  |
| [CloseBrace](#LexicalHandlerTokenCloseBrace) | `104` | The token is a `}` operator.  |
| [CloseBracket](#LexicalHandlerTokenCloseBracket) | `102` | The token is a `]` operator.  |
| [CloseBracketEqual](#LexicalHandlerTokenCloseBracketEqual) | `57` | The token is a `]=` operator.  |
| [CloseParenthesis](#LexicalHandlerTokenCloseParenthesis) | `100` | The token is a `)` operator.  |
| [Colon](#LexicalHandlerTokenColon) | `55` | The token is a `:` operator.  |
| [ColonEqual](#LexicalHandlerTokenColonEqual) | `56` | The token is a `:=` operator.  |
| [Comma](#LexicalHandlerTokenComma) | `46` | The token is a `,` operator.  |
| [Comment](#LexicalHandlerTokenComment) | `40` | The token is a comment.  |
| [Const](#LexicalHandlerTokenConst) | `8` | The token is a `const` keyword.  |
| [Constant](#LexicalHandlerTokenConstant) | `33` | The token is a constant value like `true`, `false`, `null` or `none`.  |
| [Continue](#LexicalHandlerTokenContinue) | `9` | The token is a `continue` keyword.  |
| [DblAmp](#LexicalHandlerTokenDblAmp) | `48` | The token is a `&&` or `and` operator.  |
| [DblAsterisk](#LexicalHandlerTokenDblAsterisk) | `97` | The token is a `**` operator.  |
| [DblDot](#LexicalHandlerTokenDblDot) | `70` | The token is a `..` operator.  |
| [DblEqual](#LexicalHandlerTokenDblEqual) | `72` | The token is a `==` operator.  |
| [DblLeftAngled](#LexicalHandlerTokenDblLeftAngled) | `83` | The token is a `<<` operator.  |
| [DblLeftAngledEqual](#LexicalHandlerTokenDblLeftAngledEqual) | `63` | The token is a `<<=` operator.  |
| [DblMinus](#LexicalHandlerTokenDblMinus) | `96` | The token is a `--` operator.  |
| [DblPipe](#LexicalHandlerTokenDblPipe) | `47` | The token is a `&#124;&#124;` or `or` operator.  |
| [DblPlus](#LexicalHandlerTokenDblPlus) | `95` | The token is a `++` operator.  |
| [DblRightAngled](#LexicalHandlerTokenDblRightAngled) | `84` | The token is a `>>` operator.  |
| [DblRightAngledEqual](#LexicalHandlerTokenDblRightAngledEqual) | `64` | The token is a `>>=` operator.  |
| [Def](#LexicalHandlerTokenDef) | `10` | The token is a `def` keyword.  |
| [Default](#LexicalHandlerTokenDefault) | `11` | The token is a `default` keyword.  |
| [Defined](#LexicalHandlerTokenDefined) | `94` | The token is a `defined` operator.  |
| [Dollar](#LexicalHandlerTokenDollar) | `41` | The token is a `$` operator.  |
| [Dot](#LexicalHandlerTokenDot) | `98` | The token is a `.` operator.  |
| [Elif](#LexicalHandlerTokenElif) | `12` | The token is a `elif` keyword.  |
| [Else](#LexicalHandlerTokenElse) | `13` | The token is a `else` keyword.  |
| [Enum](#LexicalHandlerTokenEnum) | `14` | The token is a `enum` keyword.  |
| [Equal](#LexicalHandlerTokenEqual) | `52` | The token is a `=` operator.  |
| [EqualColon](#LexicalHandlerTokenEqualColon) | `68` | The token is a `=:` operator.  |
| [EqualRightAngled](#LexicalHandlerTokenEqualRightAngled) | `69` | The token is a `=>` operator.  |
| [EqualTilde](#LexicalHandlerTokenEqualTilde) | `77` | The token is a `=~` operator.  |
| [Exclamation](#LexicalHandlerTokenExclamation) | `90` | The token is a `!` or `not` operator.  |
| [ExclamationDblEqual](#LexicalHandlerTokenExclamationDblEqual) | `75` | The token is a `!==` operator.  |
| [ExclamationEqual](#LexicalHandlerTokenExclamationEqual) | `74` | The token is a `!=` operator.  |
| [ExclamationTilde](#LexicalHandlerTokenExclamationTilde) | `78` | The token is a `!~` operator.  |
| [Exit](#LexicalHandlerTokenExit) | `15` | The token is a `exit` keyword.  |
| [FileEnd](#LexicalHandlerTokenFileEnd) | `39` | The token is an end of file.  |
| [Final](#LexicalHandlerTokenFinal) | `16` | The token is a `final` keyword.  |
| [For](#LexicalHandlerTokenFor) | `17` | The token is a `for` keyword.  |
| [If](#LexicalHandlerTokenIf) | `18` | The token is a `if` keyword.  |
| [In](#LexicalHandlerTokenIn) | `19` | The token is a `in` keyword.  |
| [Is](#LexicalHandlerTokenIs) | `76` | The token is a `is` operator.  |
| [LeftAngled](#LexicalHandlerTokenLeftAngled) | `79` | The token is a `<` operator.  |
| [LeftAngledEqual](#LexicalHandlerTokenLeftAngledEqual) | `81` | The token is a `<=` operator.  |
| [Let](#LexicalHandlerTokenLet) | `20` | The token is a `let` keyword.  |
| [Lib](#LexicalHandlerTokenLib) | `21` | The token is a `lib` keyword.  |
| [LineEnd](#LexicalHandlerTokenLineEnd) | `38` | The token is a non escaped end of line.  |
| [Load](#LexicalHandlerTokenLoad) | `22` | The token is a `load` keyword.  |
| [Membersof](#LexicalHandlerTokenMembersof) | `93` | The token is a `membersof` operator.  |
| [Minus](#LexicalHandlerTokenMinus) | `86` | The token is a `-` operator.  |
| [MinusEqual](#LexicalHandlerTokenMinusEqual) | `59` | The token is a `-=` operator.  |
| [MinusRightAngled](#LexicalHandlerTokenMinusRightAngled) | `45` | The token is a `->` operator.  |
| [ModulePath](#LexicalHandlerTokenModulePath) | `105` | The token is a module path element.  |
| [NoLineEnd](#LexicalHandlerTokenNoLineEnd) | `37` | The token is an escaped end of line.  |
| [Number](#LexicalHandlerTokenNumber) | `35` | The token is a number.  |
| [OpenBrace](#LexicalHandlerTokenOpenBrace) | `103` | The token is a `{` operator.  |
| [OpenBracket](#LexicalHandlerTokenOpenBracket) | `101` | The token is a `[` operator.  |
| [OpenParenthesis](#LexicalHandlerTokenOpenParenthesis) | `99` | The token is a `(` operator.  |
| [Override](#LexicalHandlerTokenOverride) | `23` | The token is a `override` keyword.  |
| [Package](#LexicalHandlerTokenPackage) | `24` | The token is a `package` keyword.  |
| [Percent](#LexicalHandlerTokenPercent) | `89` | The token is a `%` operator.  |
| [PercentEqual](#LexicalHandlerTokenPercentEqual) | `62` | The token is a `%=` operator.  |
| [Pipe](#LexicalHandlerTokenPipe) | `49` | The token is a `&#124;` operator.  |
| [PipeEqual](#LexicalHandlerTokenPipeEqual) | `66` | The token is a `&#124;=` operator.  |
| [Plus](#LexicalHandlerTokenPlus) | `85` | The token is a `+` operator.  |
| [PlusEqual](#LexicalHandlerTokenPlusEqual) | `58` | The token is a `+=` operator.  |
| [Print](#LexicalHandlerTokenPrint) | `25` | The token is a `print` keyword.  |
| [Question](#LexicalHandlerTokenQuestion) | `53` | The token is a `?` operator.  |
| [QuestionDot](#LexicalHandlerTokenQuestionDot) | `54` | The token is a `?.` operator.  |
| [Raise](#LexicalHandlerTokenRaise) | `26` | The token is a `raise` keyword.  |
| [Regex](#LexicalHandlerTokenRegex) | `106` | The token is a regular expression literal.  |
| [Return](#LexicalHandlerTokenReturn) | `27` | The token is a `return` keyword.  |
| [RightAngled](#LexicalHandlerTokenRightAngled) | `80` | The token is a `>` operator.  |
| [RightAngledEqual](#LexicalHandlerTokenRightAngledEqual) | `82` | The token is a `>=` operator.  |
| [Sharp](#LexicalHandlerTokenSharp) | `43` | The token is a `#` operator.  |
| [Slash](#LexicalHandlerTokenSlash) | `88` | The token is a `/` operator.  |
| [SlashEqual](#LexicalHandlerTokenSlashEqual) | `61` | The token is a `/=` operator.  |
| [String](#LexicalHandlerTokenString) | `34` | The token is a string literal.  |
| [Switch](#LexicalHandlerTokenSwitch) | `28` | The token is a `switch` keyword.  |
| [Symbol](#LexicalHandlerTokenSymbol) | `36` | The token is a symbol.  |
| [Tilde](#LexicalHandlerTokenTilde) | `91` | The token is a `~` operator.  |
| [TplDot](#LexicalHandlerTokenTplDot) | `71` | The token is a `...` operator.  |
| [TplEqual](#LexicalHandlerTokenTplEqual) | `73` | The token is a `===` operator.  |
| [Try](#LexicalHandlerTokenTry) | `29` | The token is a `try` keyword.  |
| [Typeof](#LexicalHandlerTokenTypeof) | `92` | The token is a `typeof` operator.  |
| [Var](#LexicalHandlerTokenVar) | `32` | The token is a `var` keyword.  |
| [While](#LexicalHandlerTokenWhile) | `30` | The token is a `while` keyword.  |
| [Yield](#LexicalHandlerTokenYield) | `31` | The token is a `yield` keyword.  |

## Classes

### LexicalHandler

This class provides an interface to parse mint scripts using the [parse](#LexicalHandlerparse)
method. Each encountered token will be provided to a callback method like
[onToken](#LexicalHandleronToken).

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `enum` | [Token](#LexicalHandlerToken) | This enum describes the token types used in the `LexicalHandler.Token.onToken` ... |
| `const`  | [new](#LexicalHandlernew) | Creates a new handler.  |
|  | [onComment](#LexicalHandleronComment) | The parser calls this method when it has parsed a line of comment. The `token` ... |
|  | [onCommentBegin](#LexicalHandleronCommentBegin) | The parser calls this method when it has parsed the begin of a comment. The `o`... |
|  | [onCommentEnd](#LexicalHandleronCommentEnd) | The parser calls this method when it has parsed the end of a comment. The `offset`... |
|  | [onModulePathToken](#LexicalHandleronModulePathToken) | The parser calls this method when it has parsed an element of a module path. ... |
|  | [onNewLine](#LexicalHandleronNewLine) | The parser calls this method when it is about to parse a new line. The `lineNu`... |
|  | [onScriptBegin](#LexicalHandleronScriptBegin) | The parser calls this method when it begin the parsing of the script. The par... |
|  | [onScriptEnd](#LexicalHandleronScriptEnd) | The parser calls this method when the parsing reach the end of the script. Th... |
|  | [onSymbolToken](#LexicalHandleronSymbolToken) | The parser calls this method when it has parsed an user defined symbol. The `c`... |
|  | [onToken](#LexicalHandleronToken) | The parser calls this method when it has parsed a token. The `type` parameter i... |
|  | [onWhiteSpace](#LexicalHandleronWhiteSpace) | The parser calls this method when it has parsed blank characters. The `token` p... |
| `const`  | [parse](#LexicalHandlerparse) | Parses the script provided by `stream`. The `stream` parameter must implement the... |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [d_ptr](#LexicalHandlerd_ptr) | Object data.  |
| `@` `const`  | [g_lib](#LexicalHandlerg_lib) | Global library handle.  |



## Descriptions

### LexicalHandler.Token.Amp

`51`

The token is a `&` operator.

### LexicalHandler.Token.AmpEqual

`65`

The token is a `&=` operator.

### LexicalHandler.Token.As

`0`

The token is an `as` operator.

### LexicalHandler.Token.Assert

`1`

The token is an `assert` keyword.

### LexicalHandler.Token.Asterisk

`87`

The token is a `*` operator.

### LexicalHandler.Token.AsteriskEqual

`60`

The token is a `*=` operator.

### LexicalHandler.Token.Async

`2`

The token is an `async` keyword.

### LexicalHandler.Token.At

`42`

The token is a `@` operator.

### LexicalHandler.Token.Await

`3`

The token is an `await` keyword.

### LexicalHandler.Token.BackSlash

`44`

The token is a `\` operator.

### LexicalHandler.Token.Break

`4`

The token is a `break` keyword.

### LexicalHandler.Token.Caret

`50`

The token is a `^` or `xor` operator.

### LexicalHandler.Token.CaretEqual

`67`

The token is a `^=` operator.

### LexicalHandler.Token.Case

`5`

The token is a `case` keyword.

### LexicalHandler.Token.Catch

`6`

The token is a `catch` keyword.

### LexicalHandler.Token.Class

`7`

The token is a `class` keyword.

### LexicalHandler.Token.CloseBrace

`104`

The token is a `}` operator.

### LexicalHandler.Token.CloseBracket

`102`

The token is a `]` operator.

### LexicalHandler.Token.CloseBracketEqual

`57`

The token is a `]=` operator.

### LexicalHandler.Token.CloseParenthesis

`100`

The token is a `)` operator.

### LexicalHandler.Token.Colon

`55`

The token is a `:` operator.

### LexicalHandler.Token.ColonEqual

`56`

The token is a `:=` operator.

### LexicalHandler.Token.Comma

`46`

The token is a `,` operator.

### LexicalHandler.Token.Comment

`40`

The token is a comment.

### LexicalHandler.Token.Const

`8`

The token is a `const` keyword.

### LexicalHandler.Token.Constant

`33`

The token is a constant value like `true`, `false`, `null` or `none`.

### LexicalHandler.Token.Continue

`9`

The token is a `continue` keyword.

### LexicalHandler.Token.DblAmp

`48`

The token is a `&&` or `and` operator.

### LexicalHandler.Token.DblAsterisk

`97`

The token is a `**` operator.

### LexicalHandler.Token.DblDot

`70`

The token is a `..` operator.

### LexicalHandler.Token.DblEqual

`72`

The token is a `==` operator.

### LexicalHandler.Token.DblLeftAngled

`83`

The token is a `<<` operator.

### LexicalHandler.Token.DblLeftAngledEqual

`63`

The token is a `<<=` operator.

### LexicalHandler.Token.DblMinus

`96`

The token is a `--` operator.

### LexicalHandler.Token.DblPipe

`47`

The token is a `||` or `or` operator.

### LexicalHandler.Token.DblPlus

`95`

The token is a `++` operator.

### LexicalHandler.Token.DblRightAngled

`84`

The token is a `>>` operator.

### LexicalHandler.Token.DblRightAngledEqual

`64`

The token is a `>>=` operator.

### LexicalHandler.Token.Def

`10`

The token is a `def` keyword.

### LexicalHandler.Token.Default

`11`

The token is a `default` keyword.

### LexicalHandler.Token.Defined

`94`

The token is a `defined` operator.

### LexicalHandler.Token.Dollar

`41`

The token is a `$` operator.

### LexicalHandler.Token.Dot

`98`

The token is a `.` operator.

### LexicalHandler.Token.Elif

`12`

The token is a `elif` keyword.

### LexicalHandler.Token.Else

`13`

The token is a `else` keyword.

### LexicalHandler.Token.Enum

`14`

The token is a `enum` keyword.

### LexicalHandler.Token.Equal

`52`

The token is a `=` operator.

### LexicalHandler.Token.EqualColon

`68`

The token is a `=:` operator.

### LexicalHandler.Token.EqualRightAngled

`69`

The token is a `=>` operator.

### LexicalHandler.Token.EqualTilde

`77`

The token is a `=~` operator.

### LexicalHandler.Token.Exclamation

`90`

The token is a `!` or `not` operator.

### LexicalHandler.Token.ExclamationDblEqual

`75`

The token is a `!==` operator.

### LexicalHandler.Token.ExclamationEqual

`74`

The token is a `!=` operator.

### LexicalHandler.Token.ExclamationTilde

`78`

The token is a `!~` operator.

### LexicalHandler.Token.Exit

`15`

The token is a `exit` keyword.

### LexicalHandler.Token.FileEnd

`39`

The token is an end of file.

### LexicalHandler.Token.Final

`16`

The token is a `final` keyword.

### LexicalHandler.Token.For

`17`

The token is a `for` keyword.

### LexicalHandler.Token.If

`18`

The token is a `if` keyword.

### LexicalHandler.Token.In

`19`

The token is a `in` keyword.

### LexicalHandler.Token.Is

`76`

The token is a `is` operator.

### LexicalHandler.Token.LeftAngled

`79`

The token is a `<` operator.

### LexicalHandler.Token.LeftAngledEqual

`81`

The token is a `<=` operator.

### LexicalHandler.Token.Let

`20`

The token is a `let` keyword.

### LexicalHandler.Token.Lib

`21`

The token is a `lib` keyword.

### LexicalHandler.Token.LineEnd

`38`

The token is a non escaped end of line.

### LexicalHandler.Token.Load

`22`

The token is a `load` keyword.

### LexicalHandler.Token.Membersof

`93`

The token is a `membersof` operator.

### LexicalHandler.Token.Minus

`86`

The token is a `-` operator.

### LexicalHandler.Token.MinusEqual

`59`

The token is a `-=` operator.

### LexicalHandler.Token.MinusRightAngled

`45`

The token is a `->` operator.

### LexicalHandler.Token.ModulePath

`105`

The token is a module path element.

### LexicalHandler.Token.NoLineEnd

`37`

The token is an escaped end of line.

### LexicalHandler.Token.Number

`35`

The token is a number.

### LexicalHandler.Token.OpenBrace

`103`

The token is a `{` operator.

### LexicalHandler.Token.OpenBracket

`101`

The token is a `[` operator.

### LexicalHandler.Token.OpenParenthesis

`99`

The token is a `(` operator.

### LexicalHandler.Token.Override

`23`

The token is a `override` keyword.

### LexicalHandler.Token.Package

`24`

The token is a `package` keyword.

### LexicalHandler.Token.Percent

`89`

The token is a `%` operator.

### LexicalHandler.Token.PercentEqual

`62`

The token is a `%=` operator.

### LexicalHandler.Token.Pipe

`49`

The token is a `|` operator.

### LexicalHandler.Token.PipeEqual

`66`

The token is a `|=` operator.

### LexicalHandler.Token.Plus

`85`

The token is a `+` operator.

### LexicalHandler.Token.PlusEqual

`58`

The token is a `+=` operator.

### LexicalHandler.Token.Print

`25`

The token is a `print` keyword.

### LexicalHandler.Token.Question

`53`

The token is a `?` operator.

### LexicalHandler.Token.QuestionDot

`54`

The token is a `?.` operator.

### LexicalHandler.Token.Raise

`26`

The token is a `raise` keyword.

### LexicalHandler.Token.Regex

`106`

The token is a regular expression literal.

### LexicalHandler.Token.Return

`27`

The token is a `return` keyword.

### LexicalHandler.Token.RightAngled

`80`

The token is a `>` operator.

### LexicalHandler.Token.RightAngledEqual

`82`

The token is a `>=` operator.

### LexicalHandler.Token.Sharp

`43`

The token is a `#` operator.

### LexicalHandler.Token.Slash

`88`

The token is a `/` operator.

### LexicalHandler.Token.SlashEqual

`61`

The token is a `/=` operator.

### LexicalHandler.Token.String

`34`

The token is a string literal.

### LexicalHandler.Token.Switch

`28`

The token is a `switch` keyword.

### LexicalHandler.Token.Symbol

`36`

The token is a symbol.

### LexicalHandler.Token.Tilde

`91`

The token is a `~` operator.

### LexicalHandler.Token.TplDot

`71`

The token is a `...` operator.

### LexicalHandler.Token.TplEqual

`73`

The token is a `===` operator.

### LexicalHandler.Token.Try

`29`

The token is a `try` keyword.

### LexicalHandler.Token.Typeof

`92`

The token is a `typeof` operator.

### LexicalHandler.Token.Var

`32`

The token is a `var` keyword.

### LexicalHandler.Token.While

`30`

The token is a `while` keyword.

### LexicalHandler.Token.Yield

`31`

The token is a `yield` keyword.

### LexicalHandler.d_ptr

`null`

Object data.

### LexicalHandler.g_lib

`lib ('libmint-mint')`

Global library handle.

### LexicalHandler.new

`def (self)`

Creates a new handler.

### LexicalHandler.onComment

`def (self, token, offset)`

The parser calls this method when it has parsed a line of comment. The
`token` parameter is a string containing the characters that were read.
The `offset` parameter is the position of the token in the script. If the
comment is split into multiple lines, this method is called for each lines
of the comment.

If this method returns `false` the parser stops and reports an error.

### LexicalHandler.onCommentBegin

`def (self, offset)`

The parser calls this method when it has parsed the begin of a comment.
The `offset` parameter is the position of the comment in the script.

If this method returns `false` the parser stops and reports an error.

### LexicalHandler.onCommentEnd

`def (self, offset)`

The parser calls this method when it has parsed the end of a comment.
The `offset` parameter is the position after the comment in the script.

If this method returns `false` the parser stops and reports an error.

### LexicalHandler.onModulePathToken

`def (self, context, token, offset)`

The parser calls this method when it has parsed an element of a module
path. The `context` is an array containing the previous elements of the
module path as strings and the `token` parameter is the current element
being parsed. The `offset` parameter is the position of the token in the
script.

If this method returns `false` the parser stops and reports an error.

### LexicalHandler.onNewLine

`def (self, lineNumber, offset)`

The parser calls this method when it is about to parse a new line. The
`lineNumber` parameter is the number of the next line starting from 1.
The `offset` parameter is the position of the new line in the script.

If this method returns `false` the parser stops and reports an error.

### LexicalHandler.onScriptBegin

`def (self)`

The parser calls this method when it begin the parsing of the script. The
parser calls this method just once, after the call to [parse](#LexicalHandlerparse), and
before any other method in this class are called.

If this method returns `false` the parser stops and reports an error.

### LexicalHandler.onScriptEnd

`def (self)`

The parser calls this method when the parsing reach the end of the script.
The parser calls this method just once and is the last handler function
called.

If this method returns `false` the parser stops and reports an error.

### LexicalHandler.onSymbolToken

`def (self, context, token, offset)`

The parser calls this method when it has parsed an user defined symbol.
The `context` is an array containing the path to the symbol as strings
(e.g. `['System', 'OS']` for `System.OS.getType`) and the `token` parameter
is the current symbol being parsed. The `offset` parameter is the position
of the token in the script.

If this method returns `false` the parser stops and reports an error.

`def (self, context, offset)`

The parser calls this method when it was expecting an user defined symbol
but found nothing. The `context` is an array containing the path to the
expected symbol as strings (e.g. `['System', 'OS']` for `System.OS`.). The
`offset` parameter is the position where the token was expected in the
script.

If this method returns `false` the parser stops and reports an error.

### LexicalHandler.onToken

`def (self, % type, token, offset)`

The parser calls this method when it has parsed a token. The `type`
parameter is a value of [Token](#LexicalHandlerToken) that provides the type of the token
and the `token` parameter is the string representation of the token. The
`offset` parameter is the position of the token in the script.

If this method returns `false` the parser stops and reports an error.

### LexicalHandler.onWhiteSpace

`def (self, token, offset)`

The parser calls this method when it has parsed blank characters. The
`token` parameter is a string containing the characters that were read.
The `offset` parameter is the position of the token in the script.

If this method returns `false` the parser stops and reports an error.

### LexicalHandler.parse

`def (const self, stream)`

Parses the script provided by `stream`. The `stream` parameter must
implement the read part of the [serializer](serializer) interface and provide
a `getChar` method. Returns `true` on success; otherwise returns `false`.

