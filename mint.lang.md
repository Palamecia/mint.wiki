# Module

`load mint.lang`


This module provides functions to extend the language abilities.


# Functions

* [create_global](#create_global)
* [eval](#eval)
* [exec](#exec)
* [globals](#globals)
* [is_defined](#is_defined)
* [is_main](#is_main)
* [locals](#locals)
* [types](#types)

# Descriptions

## create_global

`def (name, value = none, object = none)`


Creates a new global variable named `name` if no variable with the same name
already exists.

If `value` is given, the variable is initialized with the given value.

If `object` is given, the global variable is added to the object; otherwise
the variable is added to the root package. The given object must be a class,
an object or a package.

Returns `true` if the variable was successfully created; otherwise returns
`false` .


## eval

`def (src, context = none)`


Executes the `src` string as a mint script statement. If `context` is a valid
hash containing variables mapping, the execution context is initialized with
the given variables; otherwise an empty context is created.

Returns statement result.


## exec

`def (src, context = none)`


Executes the `src` string as a mint script part. If `context` is a valid hash
containing variables mapping, the execution context is initialized with the
given variables; otherwise an empty context is created.

Returns `true` on execution success or `false` on error.


## globals

`def (object = none)`


Returns an hash containing each global variables name mapped to its value. If
`object` is given, the variables are the public members of the given object;
otherwise the variables of the root package are used.


## is_defined

`def (expr)`


Returns `true` if `expr` is defined; otherwise returns `false` . This function
allow to apply the `defined` operator to the result of an expression.

Example :
```mint
if is_defined(var = object.getOptionalValue()) {
    // use var
}
```


## is_main

`def ()`


Returns `true` if the current module is the main module; otherwise returns
`false` .


## locals

`def (object = none)`


Returns an hash containing each local variables name mapped to its value. If
`object` is given, the variables are the public members of the given object;
otherwise the variables of the current context are used.


## types

`def (object = none)`


Returns an hash containing each class name mapped to its value. If `object`
is given, the types are the public member class of the given object; otherwise
the types of the root package are used.


