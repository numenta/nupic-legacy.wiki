<table>
<tr>
  <td>
    <img src="https://github.com/numenta/nupic/wiki/images/icons/help.png"/>
  </td>
  <td>
    <strong>Help wanted!</strong> This section needs some work. Would you like to <a href="Contributing-to-the-Wiki">help us keep it relevant</a>?
  </td>
</tr>
</table>

> Note: This documentation is a work in progress as a part of https://github.com/numenta/nupic.core/pull/150

Summary
---------

The C++ unit tests are in 3 sub-directories of the directory `src/test` of [`nupic.core`](https://github.com/numenta/nupic.core), namely:

* `htmtest`
  - Primarily used to construct and manipulate a Network for many iterations to detect memory leak.
  - Except the memory leak detection, most of the unit tests in it have correspondence in `testeverything`.
  - It's written with 2 simple assertion macro `NTA_CHECK`(from `src/main/utils/Log.hpp`) and `SHOULDFAIL`.
* `testeverything`
  - The primary unit tests for `nupic.core`, it's not covering all classes and methods, but most of the essential parts.
  - It's written by a home grown testing framework(see `src/main/test/Tester.hpp`) and can only report to stdout and pass/fail via exit status, is going through transition to a more standard test framework, see https://github.com/numenta/nupic.core/issues/10 .
* `unit` (only at a working branch [`10-catch-test-network`](https://github.com/utensil/nupic.core/tree/10-catch-test-network) yet)
  - It's the desired location for all unit tests to go(including the ones in `testeverything`), and possibly with sibling directories like `integration` and `functional` to consists other levels of tests.
  - It's going to be written by a test framework called __Catch__: "Catch" stands for C++ Automated Test Cases in Headers, is a modern, C++-native, header-only, framework for unit-tests, TDD and BDD, see https://github.com/philsquared/Catch .

> TODO: document why choose Catch and how to write tests using Catch.

How to write a test for `testeverything` (outdated and deprecated)
--------------------------------------------------------------------

<del>To write unit tests for a class, create a subclass of Tester in the appropriate unittests directory. The name should end with Test. (For example, tests for the class Foo should be in FooTest.cpp and FooTest.hpp). Then implement the virtual method RunTests.   When you do a build, these tests will be automatically included in the testeverything executable.</del>

<del>Please see nta/os/unittests/TimerTest as an example. There are various macros available for checking the result values. They are located in Tester.hpp. </del>