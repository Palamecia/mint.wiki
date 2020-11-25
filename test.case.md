# Module

`load test.case`



# Packages

* [[Test|Package Test]]

# Classes

## Test.Case


[[Test.Case|test.case#Test.Case]] provide a base class to implement test cases. Any member of a class
derived from [[Test.Case|test.case#Test.Case]] that starts with `'test'` is automatically added to the
test case. This class also provide methods to test values such as [expectEqual](#Test.Case.expectEqual).

Example :
```mint
 load test.case

class MyTestCase : Test.Case {
    def testAddOneAndOne(self) {
        self.expectEqual(2, 1 + 1, '1 + 1 is not 2')
    }
}
```


| Modifiers | Member |
|-----------|--------|
|  | [discover](#Test.Case.discover) |
|  | [expectDefined](#Test.Case.expectDefined) |
|  | [expectEqual](#Test.Case.expectEqual) |
|  | [expectIsNotSame](#Test.Case.expectIsNotSame) |
|  | [expectIsSame](#Test.Case.expectIsSame) |
|  | [expectNotDefined](#Test.Case.expectNotDefined) |
|  | [expectNotEqual](#Test.Case.expectNotEqual) |
| `-`  | [failuresCount](#Test.Case.failuresCount) |
| `-`  | [found](#Test.Case.found) |
|  | [printValue](#Test.Case.printValue) |
|  | [run](#Test.Case.run) |
|  | [showSummary](#Test.Case.showSummary) |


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



## Test.Case.expectIsSame

`def (self, expected, result, message = none)`



## Test.Case.expectNotDefined

`def (self, value, message = none)`


Test for undefined `value` . If given value is defined, the test fail.
If `message` is given, the message is printed on the standard output.


## Test.Case.expectNotEqual

`def (self, expected, result, message = none)`


Test for inequality between `expected` and `result` . If given values are equal,
the test fail. If `message` is given, the message is printed on the standard output.


## Test.Case.failuresCount

`0`



## Test.Case.found

`[]`



## Test.Case.printValue

`def (self, value)`



## Test.Case.run

`def (self)`


Run test members. To initialize the set of test members to run, [discover](#Test.Case.run.discover) must be
called first. This member should be called using [[Test.Suite.run|test.suite#Test.Suite.run]].


## Test.Case.showSummary

`def (self)`


Print the summary of failed tests on standard output.


