# Module

`load test.case`


This module provides the [[Test.Case|test.case#TestCase]] class which is a base class to implement test cases.


# Packages

* [[Test|Package Test]]

# Classes

## Test.Case


[[Test.Case|test.case#TestCase]] provide a base class to implement test cases. Any member of a class
derived from [[Test.Case|test.case#TestCase]] that starts with `'test'` is automatically added to the
test case. This class also provide methods to test values such as [expectEqual](#TestCaseexpectEqual).

Example :
```mint
 load test.case

class MyTestCase : Test.Case {
    def testAddOneAndOne(self) {
        self.expectEqual(2, 1 + 1, '1 + 1 is not 2')
    }
}
```


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `~`  | [discover](#TestCasediscover) | Initialize the set of test members to call and return the amount of tests fou... |
| `+`  | [expectDefined](#TestCaseexpectDefined) | Test for defined `value` . If given value is not defined, the test fail. If ... |
| `+`  | [expectEqual](#TestCaseexpectEqual) | Test for equality between `expected` and `result` . If given values are not e... |
| `+`  | [expectIsNotSame](#TestCaseexpectIsNotSame) | Test for address inequality between `expected` and `result` . If given addres... |
| `+`  | [expectIsSame](#TestCaseexpectIsSame) | Test for address equality between `expected` and `result` . If given address ... |
| `+`  | [expectNotDefined](#TestCaseexpectNotDefined) | Test for undefined `value` . If given value is defined, the test fail. If `m`... |
| `+`  | [expectNotEqual](#TestCaseexpectNotEqual) | Test for inequality between `expected` and `result` . If given values are equ... |
| `-`  | [failed](#TestCasefailed) |  |
| `-`  | [failuresCount](#TestCasefailuresCount) |  |
| `-`  | [found](#TestCasefound) |  |
| `-` `@`  | [g_lib](#TestCaseg_lib) |  |
| `-`  | [getTestName](#TestCasegetTestName) |  |
| `-`  | [printValue](#TestCaseprintValue) |  |
| `~`  | [run](#TestCaserun) | Run test members. To initialize the set of test members to run, discover must... |
| `~`  | [showSummary](#TestCaseshowSummary) | Print the summary of failed tests on standard output.  |


# Descriptions

## Test.Case.discover

`def (self)`


Initialize the set of test members to call and return the amount of tests found.


## Test.Case.expectDefined

`def (self, value, message = none)`


Test for defined `value` . If given value is not defined, the test fail.
If `message` is given, the message is printed on the standard output.


## Test.Case.expectEqual

`def (self, expected, result, message = none)`


Test for equality between `expected` and `result` . If given values are not equal,
the test fail. If `message` is given, the message is printed on the standard output.


## Test.Case.expectIsNotSame

`def (self, expected, result, message = none)`


Test for address inequality between `expected` and `result` . If given address are
equal, the test fail. If `message` is given, the message is printed on the standard
output.


## Test.Case.expectIsSame

`def (self, expected, result, message = none)`


Test for address equality between `expected` and `result` . If given address are not
equal, the test fail. If `message` is given, the message is printed on the standard
output.


## Test.Case.expectNotDefined

`def (self, value, message = none)`


Test for undefined `value` . If given value is defined, the test fail.
If `message` is given, the message is printed on the standard output.


## Test.Case.expectNotEqual

`def (self, expected, result, message = none)`


Test for inequality between `expected` and `result` . If given values are equal,
the test fail. If `message` is given, the message is printed on the standard output.


## Test.Case.failed

`[]`



## Test.Case.failuresCount

`0`



## Test.Case.found

`[]`



## Test.Case.g_lib

`lib ('libmint-test')`



## Test.Case.getTestName

`def (self, test)`



## Test.Case.printValue

`def (self, value)`



## Test.Case.run

`def (self)`


Run test members. To initialize the set of test members to run, [discover](#TestCasediscover) must be
called first. This member should be called using [[Test.Suite.run|test.suite#TestSuiterun]].


## Test.Case.showSummary

`def (self)`


Print the summary of failed tests on standard output.


