# Module

`load test.suite`



# Packages

* [[Test|Package Test]]

# Classes

## Test.Suite


This singleton schedule tests implemented in classes derived from [[Test.Case|test.case#Test.Case]].


| Modifiers | Member |
|-----------|--------|
| `-` `@`  | [g_instance](#Test.Suite.g_instance) |
|  | [instance](#Test.Suite.instance) |
| `~`  | [new](#Test.Suite.new) |
|  | [run](#Test.Suite.run) |


# Descriptions

## Test.Suite.g_instance

`none`



## Test.Suite.instance

`def ()`


Return the global [[Test.Suite|test.suite#Test.Suite]] instance.


## Test.Suite.new

`none`



## Test.Suite.run

`def (self)`


Run attached [[Test.Case|test.case#Test.Case]]s.


