# Module `test.suite`

## Description

`load test.suite`

This module provides the [Test.Suite](test.suite#TestSuite) class which schedule tests.

## Packages

* [[Test|Package Test]]

## Classes

### Test.Suite

This singleton schedule tests implemented in classes derived from [Test.Case](test.case#TestCase).

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [list](#TestSuitelist) | List attached tests on the standard output.  |
| `const`  | [run](#TestSuiterun) | Run attached `Test.Suite.Test.Case`s.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [filter](#TestSuitefilter) | Internal test class filter.  |



## Descriptions

### Test.Suite.filter

`/.*/`

Internal test class filter.

### Test.Suite.list

`def (self)`

List attached tests on the standard output.

### Test.Suite.run

`def (self)`

Run attached [Test.Case](test.case#TestCase)s.

`def (self, args)`

Loads each modules with a name that match `/test-.*\.mn/` in the
module's directory and run attached [Test.Case](test.case#TestCase)s.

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

