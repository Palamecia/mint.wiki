# Module `test.case`

## Description

`load test.case`

This module provides the [Test.Case](test.case#TestCase) class which is a base class to implement test cases.

## Packages

* [[Test|Package Test]]

## Classes

### Test.Case

[Test.Case](test.case#TestCase) provide a base class to implement test cases. Any member of a class
derived from [Test.Case](test.case#TestCase) that starts with `'test'` is automatically added to the
test case. This class also provide methods to test values such as [expectEqual](#TestCaseexpectEqual).

```mn
load test.case

class MyTestCase : Test.Case {
    def testAddOneAndOne(self) {
        self.expectEqual(1 + 1, 2, '1 + 1 is not 2')
    }
}
```

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [expect](#TestCaseexpect) | Test for validity of `predicate` with given parameters. If a call to `predicate` ... |
| `const`  | [expectDefined](#TestCaseexpectDefined) | Test for defined `value`. If given value is not defined, the test fails. If `mes`... |
| `const`  | [expectEqual](#TestCaseexpectEqual) | Test whether `result` equals `expected`. If given values are not equal, the test ... |
| `const`  | [expectIsNotSame](#TestCaseexpectIsNotSame) | Test whether `result` has a different address from `expected`. If given addresses... |
| `const`  | [expectIsSame](#TestCaseexpectIsSame) | Test whether `result` has the same address as `expected`. If given address are no... |
| `const`  | [expectNotDefined](#TestCaseexpectNotDefined) | Test for undefined `value`. If given value is defined, the test fails. If `message`... |
| `const`  | [expectNotEqual](#TestCaseexpectNotEqual) | Test whether `result` differs from `expected`. If given values are equal, the tes... |

#### Package members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `const`  | [discover](#TestCasediscover) | Initialize the set of test members to call and return the amount of tests found. |
| `const`  | [isFailing](#TestCaseisFailing) | Returns `true` if at least one test has failed; otherwise returns `false`.  |
| `const`  | [list](#TestCaselist) | Returns the list of test names found in this test case.  |
| `const`  | [run](#TestCaserun) | Run test members. To initialize the set of test members to run, `Test.Case.dis`... |
| `const`  | [showSummary](#TestCaseshowSummary) | Print the summary of failed tests on standard output.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final`  | [failed](#TestCasefailed) | Internal list of failed test methods.  |
| `final`  | [failuresCount](#TestCasefailuresCount) | Internal counter of test failures.  |
| `final`  | [found](#TestCasefound) | Internal list of found test methods.  |
| `@` `const`  | [g_lib](#TestCaseg_lib) | Global library handle.  |
| `final` `const`  | [getTestName](#TestCasegetTestName) | Extracts the name of the given `test` method.  |
| `@` `const`  | [printValue](#TestCaseprintValue) | Returns a printable string representation of `value` based on its type.  |



## Descriptions

### Test.Case.discover

`def (self, filter = /.*/)`

Initialize the set of test members to call and return the amount of tests found.

### Test.Case.expect

`def (self, % predicate, ...)`

Test for validity of `predicate` with given parameters. If a call to
`predicate` with the extra parameters forwarded returns `false`, the
test fails.

### Test.Case.expectDefined

`def (self, % value, message = none)`

Test for defined `value`. If given value is not defined, the test fails.
If `message` is given, the message is printed on the standard output.

### Test.Case.expectEqual

`def (self, % result, % expected, message = none)`

Test whether `result` equals `expected`. If given values are not equal, the test fails. If `message` is
given, the message is printed on the standard output.

### Test.Case.expectIsNotSame

`def (self, % result, % expected, message = none)`

Test whether `result` has a different address from `expected`. If given addresses are equal, the test fails.
If `message` is given, the message is printed on the standard output.

### Test.Case.expectIsSame

`def (self, % result, % expected, message = none)`

Test whether `result` has the same address as `expected`. If given address are not equal, the test fails. If
`message` is given, the message is printed on the standard output.

### Test.Case.expectNotDefined

`def (self, % value, message = none)`

Test for undefined `value`. If given value is defined, the test fails.
If `message` is given, the message is printed on the standard output.

### Test.Case.expectNotEqual

`def (self, % result, % expected, message = none)`

Test whether `result` differs from `expected`. If given values are equal, the test fails. If `message` is
given, the message is printed on the standard output.

### Test.Case.failed

`[]`

Internal list of failed test methods.

### Test.Case.failuresCount

`0`

Internal counter of test failures.

### Test.Case.found

`[]`

Internal list of found test methods.

### Test.Case.g_lib

`lib ('libmint-test')`

Global library handle.

### Test.Case.getTestName

`def (const self, test)`

Extracts the name of the given `test` method.

### Test.Case.isFailing

`def (const self)`

Returns `true` if at least one test has failed; otherwise returns
`false`.

### Test.Case.list

`def (self, filter = /.*/)`

Returns the list of test names found in this test case.

### Test.Case.printValue

`def (value)`

Returns a printable string representation of `value` based on its type.

### Test.Case.run

`def (self)`

Run test members. To initialize the set of test members to run, [discover](#TestCasediscover) must be
called first. This member should be called using [Test.Suite.run](test.suite#TestSuiterun).

### Test.Case.showSummary

`def (self)`

Print the summary of failed tests on standard output.

