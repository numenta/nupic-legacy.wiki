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
  - Primarily used to construct and manipulate a Network for many iterations to detect memory leaks.
  - Except the memory leak detection, most of the unit tests in it have correspondence in `testeverything`.
  - It's written with 2 simple assertion macros `NTA_CHECK`(from `src/main/utils/Log.hpp`) and `SHOULDFAIL`.
* `testeverything`
  - The primary unit tests for `nupic.core`, it's not covering all classes and methods, but most of the essential parts.
  - It's written by a home grown testing framework(see `src/main/test/Tester.hpp`) and can only report to stdout and pass/fail via exit status, is going through transition to a more standard test framework, see https://github.com/numenta/nupic.core/issues/10 .
* `unit` (only at a working branch [`10-catch-test-network`](https://github.com/utensil/nupic.core/tree/10-catch-test-network) yet)
  - It's the desired location for all unit tests to go(including the ones in `testeverything`), and possibly with sibling directories like `integration` and `functional` to consists other levels of tests.
  - It's going to be written by a test framework called __Catch__ .

Why __Catch__
---------------

[__Catch__](https://github.com/philsquared/Catch) stands for C++ Automated Test Cases in Headers, is a modern, C++-native, header-only, framework for unit-tests, TDD and BDD.

Catch is chosen because:

* it introduces minimal dependency to `nupic.core`: just one header
* it can generate xUnit style test report
* its assertion macros use standard C/C++ operators for the comparison, but values of the assertion expression are decomposed and logged
* it provides assertion macros that don't abort on failure, so more problems can be found in one go
* it provide 2 styles of macros to organize the tests:
  - TDD style: [`TEST_CASE`/`SECTION`](https://github.com/philsquared/Catch/blob/master/docs/tutorial.md#test-cases-and-sections)
  - BDD style: [`SCENARIO`/`GIVEN`/`WHEN`/`THEN`](https://github.com/philsquared/Catch/blob/master/docs/tutorial.md#bdd-style)

For other nice features, see also [Why do we need yet another C++ test framework?](https://github.com/philsquared/Catch/blob/master/docs/why-catch.md) .

Write tests using Catch
----------------------------------

### How to

For now, please check out the [tutorial](https://github.com/philsquared/Catch/blob/master/docs/tutorial.md). And if you are looking for complete reference, please refer to the [reference index](https://github.com/philsquared/Catch/blob/master/docs/reference-index.md)

### Style guide

* the source code of all new unit tests (after numenta/nupic.core#150 is merged) should
  - be named after the source file being tested, adding a `Test` postfix, e.g. the unit test for `Network.hpp` should be `NetworkTest.hpp`
  - be added to `src/test/unit`, in a subdirectory with the same name as the parent directory of the source file being tested, e.g. unit tests for `src/main/engine/*` should be placed at `src/test/unit/engine/*`

> TODO

### Samples

For now, please see https://github.com/utensil/nupic.core/blob/10-catch-test-network/src/test/unit/engine/NetworkTest.hpp

How to write a test for `testeverything` (outdated and deprecated)
--------------------------------------------------------------------

<del>To write unit tests for a class, create a subclass of Tester in the appropriate unittests directory. The name should end with Test. (For example, tests for the class Foo should be in FooTest.cpp and FooTest.hpp). Then implement the virtual method RunTests.   When you do a build, these tests will be automatically included in the testeverything executable.</del>

<del>Please see nta/os/unittests/TimerTest as an example. There are various macros available for checking the result values. They are located in Tester.hpp. </del>