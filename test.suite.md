# Module

`load test.suite`


This module provides the [[Test.Suite|test.suite#TestSuite]] class which schedule tests.


# Packages

* [[Test|Package Test]]

# Classes

## Test.Suite


This singleton schedule tests implemented in classes derived from [[Test.Case|test.case#TestCase]].


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `-`  | [filter](#TestSuitefilter) | Internal test class filter. |
| `-` `@`  | [g_instance](#TestSuiteg_instance) | Global instance. |
| `+` `@` `const`  | [instance](#TestSuiteinstance) | Return the global Test.Suite instance.  |
| `+` `const`  | [list](#TestSuitelist) | List attached tests on the standard output.  |
| `~` `const`  | [new](#TestSuitenew) | Internal constructor. |
| `+` `const`  | [run](#TestSuiterun) | Run attached Test.Cases.  |


# Descriptions

## Test.Suite.filter

`/.*/`

Internal test class filter.

## Test.Suite.g_instance

`none`

Global instance.

## Test.Suite.instance

`def ()`


Return the global [[Test.Suite|test.suite#TestSuite]] instance.


## Test.Suite.list

`def (self)`


List attached tests on the standard output.


## Test.Suite.new

`none`

Internal constructor.

## Test.Suite.run

`def (self)`


Run attached [[Test.Case|test.case#TestCase]]s.


`def (self, args)`


Loads each modules with a name that match `/test-.*\.mn/` in the
module's directory and run attached [[Test.Case|test.case#TestCase]]s.

The `args` must be an iterator with the same format than the `va_args`
variable from the main module. Extra options can be passed through
this variable.

Options:
```txt
  --filter <pattern>     Apply a filter on the test names. The tests with a name that does not match
                         the pattern are not executed.
  --list                 List the names of all tests instead of running them.
  -h, --help             Print this message and exit.
```


