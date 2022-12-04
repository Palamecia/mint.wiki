# Module `mint.lang`

## Description

`load mint.lang`

This module provides functions to extend the language abilities.

## Enums

### ExitStatus

This enum provides standard values to use with the `exit` keyword.

| Constant | Value | Description |
|----------|-------|-------------|
| [Failure](#ExitStatusFailure) | `1` | Unsuccessful execution of the script.  |
| [Success](#ExitStatusSuccess) | `0` | Successful execution of the script.  |

## Functions

* [addModuleSearchPath](#addModuleSearchPath)
* [addScriptSearchPath](#addScriptSearchPath)
* [atError](#atError)
* [atExit](#atExit)
* [eval](#eval)
* [exec](#exec)
* [getModuleSearchPaths](#getModuleSearchPaths)
* [getScriptSearchPaths](#getScriptSearchPaths)
* [globals](#globals)
* [isDefined](#isDefined)
* [isMain](#isMain)
* [loadModule](#loadModule)
* [locals](#locals)
* [mainModuleFilePath](#mainModuleFilePath)
* [mainModulePath](#mainModulePath)
* [modulesList](#modulesList)
* [reloadModuleSearchPaths](#reloadModuleSearchPaths)
* [reloadScriptSearchPaths](#reloadScriptSearchPaths)
* [removeModuleSearchPath](#removeModuleSearchPath)
* [removeScriptSearchPath](#removeScriptSearchPath)
* [toFilePath](#toFilePath)
* [toModulePath](#toModulePath)
* [toScriptPath](#toScriptPath)
* [types](#types)

## Descriptions

### ExitStatus.Failure

`1`

Unsuccessful execution of the script.

### ExitStatus.Success

`0`

Successful execution of the script.

### addModuleSearchPath

`def (path)`

Adds `path` to the list of directories used by the `load` keyword to search
modules.

### addScriptSearchPath

`def (path)`

Adds `path` to the list of directories used to search scripts.

### atError

`def (callback)`

Adds `callback` function to be called when the script crash. The function will take two parameters corresponding to
the error message and the state of the call stack when crash occurred as returned by [stacktrace](mint.stacktrace#stacktrace).

```mn
atError(def (message, callstack) {
    print {
        'Exited with error %s\n' % message
        'The call stack is:\n'
        for let frame in callstack {
            '  %s\n' % frame.toString()
        }
    }
})
```

### atExit

`def (callback)`

Adds `callback` function to be called when the script exits. The function will
take one parameter corresponding to the exit code.

```mn
atExit(def (code) {
    print('Exited with code %d\n' % code)
})
```

### eval

`def (src, context = none)`

Executes the `src` string as a mint script statement. If `context` is a valid
hash containing variables mapping, the execution context is initialized with
the given variables; otherwise an empty context is created.

Returns statement result.

### exec

`def (src, context = none)`

Executes the `src` string as a mint script part. If `context` is a valid hash
containing variables mapping, the execution context is initialized with the
given variables; otherwise an empty context is created.

Returns `true` on execution success or `false` on error.

### getModuleSearchPaths

`def ()`

Returns an array of strings containing the path of each directory used by the
`load` keyword to search modules.

### getScriptSearchPaths

`def ()`

Returns an array of strings containing the path of each directory used to
search scripts.

### globals

`def (object = none)`

Returns an hash containing each global variables name mapped to its value. If
`object` is given, the variables are the public members of the given object;
otherwise the variables of the root package are used.

### isDefined

`def (expr)`

Returns `true` if `expr` is defined; otherwise returns `false`. This function
allow to apply the `defined` operator to the result of an expression.

### isMain

`def ()`

Returns `true` if the current module is the main module; otherwise returns
`false`.

### loadModule

`def (const modulePath)`

Loads the module with the path given by `modulePath`.

### locals

`def (object = none)`

Returns an hash containing each local variables name mapped to its value. If
`object` is given, the variables are the public members of the given object;
otherwise the variables of the current context are used.

### mainModuleFilePath

`def ()`

Returns the file path of the main module.

### mainModulePath

`def ()`

Returns the module path of the main module.

### modulesList

`def (const modulePath = none)`

Returns an array of strings containing the path of each module found under
the module path given by `modulePath`. If the given module path is a full
path to a loadable module, the array will only contains the given module. If
it is path to a module directory, the array will contains the path to each
module found under the directory recursively. If the path is empty, the array
will contains the full list of modules installed on the system.

### reloadModuleSearchPaths

`def ()`

Reloads the list of directories used by the `load` keyword to search modules
from default paths and `MINT_LIBRARY_PATH`.

### reloadScriptSearchPaths

`def ()`

Reloads the list of directories used to search scripts from default paths and
`MINT_SCRIPT_PATH`.

### removeModuleSearchPath

`def (path)`

Removes `path` from the list of directories used by the `load` keyword to
search modules.

### removeScriptSearchPath

`def (path)`

Removes `path` from the list of directories used to search scripts.

### toFilePath

`def (const modulePath)`

Returns the file path of the module identified by `modulePath` or `none` if the
module does not exists.

### toModulePath

`def (const filePath)`

Returns the module path of the file identified by `filePath` or `none` if the
file is not a module (i.e. is not a mint script or is not located in an
accessible location).

### toScriptPath

`def (const filePath)`

Returns the file path of the mint script identified by `filePath` or `none` if the
script does not exists.

### types

`def (object = none)`

Returns an hash containing each class name mapped to its value. If `object`
is given, the types are the public member class of the given object; otherwise
the types of the root package are used.

