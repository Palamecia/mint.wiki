# Module

`load test.case`

# Members

| Access modifiers | Member |
|-|-|
| package | [discover](#discover) |
| | [expectEqual](#expectEqual) |
| | [expectNotEqual](#expectNotEqual) |
| package | [run](#run) |

# Description

[[Test.Case]] provide a base class to implement test cases. Any member of a class derived from [[Test.Case]] that starts with `'test'` is automatically added to the test case. This class also provide methods to test values such as [expectEqual](#expectEqual).

Example :
```mint
load test.case

class MyTestCase : Test.Case {
    def testAddOneAndOne(self) {
        self.expectEqual(2, 1 + 1, '1 + 1 is not 2')
    }
}
```

## discover

`def discover(self)`

Initialize the set of test members to call and return the amount of tests found.

## expectEqual

`def expectEqual(self, expected, result, message = none)`

Test for equality between `expected` and `result`. If given values are not equal, the test fail. If `message` is given, the message is printed on the standard output.

## expectNotEqual

`def expectNotEqual(self, expected, result, message = none)`

Test for inequality between `expected` and `result`. If given values are equal, the test fail. If `message` is given, the message is printed on the standard output.

## run

`def run(self)`

Run test members. To initialize the set of test members to run, [discover](#discover) must be called first. This member should be called using [[Test.Suite.run|Test.Suite#run]].
