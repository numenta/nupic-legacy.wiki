### Primary Objective: Define the `nupic.core` Network API

Supports `nupic.core` extraction plan [step 2](https://github.com/numenta/nupic/wiki/nupic.core-Extraction-Plan#step-2-prepare-for-nupiccore-release) initiative of [defining API with tests](https://github.com/numenta/nupic/wiki/nupic.core-Extraction-Plan#1-define-api-with-tests), because before we we can write the tests, we have to know what to test.

##### Supporting Tasks

- [Define public Network API on wiki](https://github.com/numenta/nupic.core/issues/82)
- [Improve `engine` API documentation](https://github.com/numenta/nupic.core/issues/80)
- [C++ unit tests generate xUnit style reports](https://github.com/numenta/nupic.core/issues/10)

##### Other Major Tasks

- [NuPIC as pip-installable package](https://github.com/numenta/nupic/pull/813)
- Season of NuPIC Update

#### Notes

- Congrats Chetan
- Chetan manages [fluent](https://github.com/chetan51/nupic.fluent) and [fluent server](https://github.com/chetan51/nupic.fluent.server)
- Hello Utensil


## Post Planning Notes

- Suggested that as we work towards a V1.0 release, we tag a "pre-release" on both nupic.core and nupic with a wiki page that includes build instructions specifically for it. This would allow us to provide a stable build environment for newcomers as we continue to aggressively refactor our infrastructure.
- Matt needs to send out an email about C++ testing frameworks do the discuss list, asking for people with C++ testing experience to help us choose a framework and implement proper testing that generates xUnit reports.
- Matt needs to follow up with the naming conversations happening on the hackers list and ensure a vote is tallied on the nupic.core file name issue so PRs can be merged.