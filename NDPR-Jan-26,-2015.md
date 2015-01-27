Unfortunately, the [video of this meeting](https://www.youtube.com/watch?v=hkUFjr6X-F4) was somehow recorded without any audio. I've put together the following meeting knows as best as I could. -- Matt

## Milestone 0.2.0: Windows OS Compatibility

The goal of this milestone is to update the `nupic.core` and `nupic` codebases to support Windows builds [*](#questions). 0.2.0 will be released as soon as developers have confirmed that a NuPIC [Appveyor](http://www.appveyor.com/) build is running and tests are passing [*](#questions).

Tasks related to Appveyor integration with current build pipelines and tooling will be offset to 0.3.0. This includes `nupic.core` Appveyor builds (although we probably need to confirm that they work). 



#### Questions
- What Windows versions are we going to target?
- What tests should be run on Appveyor before we decide to release? (unit, integration, swarming)
- Do we need to set up a `nupic.core` Appveyor build that publishes Windows-specific binary files to S3 for the NuPIC build to use when running on Appveyor?