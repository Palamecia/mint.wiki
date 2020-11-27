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
| `-` `@`  | [g_instance](#TestSuiteg_instance) |  |
| `+` `@`  | [instance](#TestSuiteinstance) | Return the global Test.Suite instance.  |
| `~`  | [new](#TestSuitenew) |  |
| `+`  | [run](#TestSuiterun) | Run attached Test.Cases.  |


# Descriptions

## Test.Suite.g_instance

`none`



## Test.Suite.instance

`def ()`


Return the global [[Test.Suite|test.suite#TestSuite]] instance.


## Test.Suite.new

`none`



## Test.Suite.run

`def (self)`


Run attached [[Test.Case|test.case#TestCase]]s.


