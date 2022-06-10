# Module

`load mint.commandlineparser`


This module provides tools to parse the script's command line arguments.


# Enums

## CommandLineParser.Action


This enum describe the action to apply to a target variable to treat an
argument.


| Constant | Value | Description |
|----------|-------|-------------|
| [Call](#CommandLineParserActionCall) | `1` | Use the call operator of the target variable with the value as parameter. |
| [Flag](#CommandLineParserActionFlag) | `2` | Set the value of the target variable to `true` . |
| [Store](#CommandLineParserActionStore) | `0` | Store the value to the target variable. |

## CommandLineParser.Argument.Type


This enum describe an argument type.


| Constant | Value | Description |
|----------|-------|-------------|
| [Option](#CommandLineParserArgumentTypeOption) | `0` | The argument is an option. |
| [Positionnal](#CommandLineParserArgumentTypePositionnal) | `1` | The argument is positionnal. |


# Classes

## CommandLineParser


This class provides a way to parse the script's command line parameters from
a simple description of the expected arguments. It can also generate an help
message from the description.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `enum` | [Action](#CommandLineParserAction) | This enum describe the action to apply to a target variable to treat an argum... |
| `-` `class` | [Argument](#CommandLineParserArgument) | This class describe an argument.  |
| `+` `const`  | [addArgument](#CommandLineParseraddArgument) | Adds an option argument to look for while parsing. The `name` parameter must ... |
| `#` `const`  | [addInternalArgument](#CommandLineParseraddInternalArgument) | Adds a builtin option argument to look for while parsing. The `name` paramete... |
| `+` `const`  | [addPositionnalArgument](#CommandLineParseraddPositionnalArgument) | Adds a positionnal argument to look for while parsing. The `name` parameter m... |
| `-`  | [arguments](#CommandLineParserarguments) | Internal arguments list. |
| `-`  | [description](#CommandLineParserdescription) | Internal description value. |
| `+` `const`  | [getScript](#CommandLineParsergetScript) | Returns the current script's path as an instance of System.File. This method ... |
| `-`  | [internalArguments](#CommandLineParserinternalArguments) | Internal builtin arguments list. |
| `+` `const`  | [new](#CommandLineParsernew) | Creates a new parser.  |
| `+`  | [onError](#CommandLineParseronError) | Prints the `error_message` on the error output and exit the program with erro... |
| `-`  | [options](#CommandLineParseroptions) | Internal options access. |
| `+` `const`  | [parse](#CommandLineParserparse) | Parses the command line arguments given by `args` . The `args` parameter must... |
| `-`  | [positionnalArguments](#CommandLineParserpositionnalArguments) | Internal positionnal arguments list. |
| `-`  | [script](#CommandLineParserscript) | Internal script file. |
| `+` `const`  | [setDescription](#CommandLineParsersetDescription) | Sets the script's description to `description` . If provided, the `--help` ar... |
| `+` `const`  | [setVersion](#CommandLineParsersetVersion) | Sets the script's version to `version` . If provided, the `--version` argumen... |
| `+` `const`  | [showHelp](#CommandLineParsershowHelp) | Prints the help message on the printer described by `printer` .  |
| `+` `const`  | [showVersion](#CommandLineParsershowVersion) | Prints the version message on the printer described by `printer` .  |
| `-`  | [version](#CommandLineParserversion) | Internal version value. |

## CommandLineParser.Argument


This class describe an argument.


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `enum` | [Type](#CommandLineParserArgumentType) | This enum describe an argument type.  |
| `+` `const`  | [getAction](#CommandLineParserArgumentgetAction) | Returns the action to apply to the target variable for this argument.  |
| `+` `const`  | [getDescription](#CommandLineParserArgumentgetDescription) | Returns the description message for this argument.  |
| `+` `const`  | [getHelp](#CommandLineParserArgumentgetHelp) | Returns the help message for this argument.  |
| `+` `const`  | [getParameter](#CommandLineParserArgumentgetParameter) | Returns the parameter list for this argument.  |
| `+` `const`  | [getTarget](#CommandLineParserArgumentgetTarget) | Returns the target variable for this argument.  |
| `+`  | [name](#CommandLineParserArgumentname) | Argument name(s). |
| `+`  | [options](#CommandLineParserArgumentoptions) | Argument options |
| `+` `const`  | [set](#CommandLineParserArgumentset) | Sets the value of the argument. Provided values are given as extra arguments.  |
| `+`  | [type](#CommandLineParserArgumenttype) | Argument type. |


# Descriptions

## CommandLineParser.Action.Call

`1`

Use the call operator of the target variable with the value as parameter.

## CommandLineParser.Action.Flag

`2`

Set the value of the target variable to `true` .

## CommandLineParser.Action.Store

`0`

Store the value to the target variable.

## CommandLineParser.Argument.Type.Option

`0`

The argument is an option.

## CommandLineParser.Argument.Type.Positionnal

`1`

The argument is positionnal.

## CommandLineParser.Argument.getAction

`def (const self)`


Returns the action to apply to the target variable for this argument.


## CommandLineParser.Argument.getDescription

`def (const self)`


Returns the description message for this argument.


## CommandLineParser.Argument.getHelp

`def (const self)`


Returns the help message for this argument.


## CommandLineParser.Argument.getParameter

`def (const self)`


Returns the parameter list for this argument.


## CommandLineParser.Argument.getTarget

`def (const self)`


Returns the target variable for this argument.


## CommandLineParser.Argument.name

`none`

Argument name(s).

## CommandLineParser.Argument.options

`{}`

Argument options

## CommandLineParser.Argument.set

`def (self, ...)`


Sets the value of the argument. Provided values are given as extra
arguments.


## CommandLineParser.Argument.type

`none`

Argument type.

## CommandLineParser.addArgument

`def (self, name, options)`


Adds an option argument to look for while parsing.

The `name` parameter must be a string containing the name expected by the
script in the command line parameter for the given argument. It can also
be an array of string if several names can be used for this argument (i.e.
arguments with a short and long name).

The `options` parameter must be an hash containing the following values :
* **description** (default: `''` ) : Provides the description used by the
help message for this argument.
* **target** (default: `none` ) : Provides the target variable for this
argument.
* **action** (default: *depend on target type*) : Provides the
[[CommandLineParser.Action|mint.commandlineparser#CommandLineParserAction]] to apply to the target variable for this
argument.
* **parameter** (default: `[]` ) : Provides the parameter list for this
argument as an array of string.


## CommandLineParser.addInternalArgument

`def (self, name, options)`


Adds a builtin option argument to look for while parsing.

The `name` parameter must be a string containing the name expected by the
script in the command line parameter for the given argument. It can also
be an array of string if several names can be used for this argument (i.e.
arguments with a short and long name).

The `options` parameter must be an hash containing the following values :
* **description** (default: `''` ) : Provides the description used by the
help message for this argument.
* **target** (default: `none` ) : Provides the target variable for this
argument.
* **action** (default: *depend on target type*) : Provides the
[[CommandLineParser.Action|mint.commandlineparser#CommandLineParserAction]] to apply to the target variable for this
argument.
* **parameter** (default: `[]` ) : Provides the parameter list for this
argument as an array of string.


## CommandLineParser.addPositionnalArgument

`def (self, name, options)`


Adds a positionnal argument to look for while parsing.

The `name` parameter must be a string containing the name of the given
argument.

The `options` parameter must be an hash containing the following values :
* **description** (default: `''` ) : Provides the description used by the
help message for this argument.
* **target** (default: `none` ) : Provides the target variable for this
argument.
* **action** (default: *depend on target type*) : Provides the
[[CommandLineParser.Action|mint.commandlineparser#CommandLineParserAction]] to apply to the target variable for this
argument.


## CommandLineParser.arguments

`[]`

Internal arguments list.

## CommandLineParser.description

`none`

Internal description value.

## CommandLineParser.getScript

`def (const self)`


Returns the current script's path as an instance of [[System.File|system.file#SystemFile]]. This
method must be called after [parse](#CommandLineParserparse) in order to be initialized.


## CommandLineParser.internalArguments

`[]`

Internal builtin arguments list.

## CommandLineParser.new

`def (self)`


Creates a new parser.


## CommandLineParser.onError

`def (const self, error_message)`


Prints the `error_message` on the error output and exit the program with
error code [[ExitStatus.Failure|mint.lang#ExitStatusFailure]].


## CommandLineParser.options

`{}`

Internal options access.

## CommandLineParser.parse

`def (const self, args)`


Parses the command line arguments given by `args` . The `args` parameter
must be the `va_args` variable of the main module or an iterator
containing the same values.

On invalid argument, the [onError](#CommandLineParseronError) method is called.


## CommandLineParser.positionnalArguments

`[]`

Internal positionnal arguments list.

## CommandLineParser.script

`null`

Internal script file.

## CommandLineParser.setDescription

`def (self, description)`


Sets the script's description to `description` . If provided, the `--help`
argument will include this description.


## CommandLineParser.setVersion

`def (self, version)`


Sets the script's version to `version` . If provided, the `--version`
argument is enabled.


## CommandLineParser.showHelp

`def (self, printer = System.stdout)`


Prints the help message on the printer described by `printer` .


## CommandLineParser.showVersion

`def (self, printer = System.stdout)`


Prints the version message on the printer described by `printer` .


## CommandLineParser.version

`none`

Internal version value.

