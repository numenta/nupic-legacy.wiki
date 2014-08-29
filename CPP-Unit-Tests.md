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

> Note: This documentation is a work in progress as a part of https://github.com/numenta/nupic.core/issues/10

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
  - It's going to be written by a test framework called <del>__Catch__</del> __Google Test__ .
