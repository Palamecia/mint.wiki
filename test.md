# Module `test`

## Description

This module provides classes allowing the implementation of unit tests. The main classes are [Test.Suite](test.suite#TestSuite) which schedule implemented tests and [Test.Case](test.case#TestCase) which is a base class for implementing a new set of tests.

A test project is composed of a set of tests cases and an entry-point that schedule the tests.

```mn
load test.suite
load mint.lang
load my-test
load my-other-test

if isMain() {
    Test.Suite().run()
}
```

## Packages

* [[Test|Package Test]]

## Classes

* [Test.Case](test.case#TestCase)
* [Test.ErrorCatcher](test.error-catcher#TestErrorCatcher)
* [Test.RuntimeError](test.error-catcher#TestRuntimeError)
* [Test.Suite](test.suite#TestSuite)

