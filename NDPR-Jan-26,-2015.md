Unfortunately, the [video of this meeting](https://www.youtube.com/watch?v=hkUFjr6X-F4) was somehow recorded without any audio. I've put together the following meeting knows as best as I could. -- Matt

## Milestone 0.2.0: Windows OS Compatibility

The goal of this milestone is to update the `nupic.core` and `nupic` codebases to support Windows builds[*](#questions). NuPIC 0.2.0 will be released as soon as developers have confirmed that a NuPIC [Appveyor](http://www.appveyor.com/) build is running and tests are passing[*](#questions).

Tasks related to Appveyor integration with current build pipelines and tooling will be offset to milestone 0.3.0. This includes `nupic.core` Appveyor builds (although we probably need to confirm that they work[*](#questions)). 

### State of current tickets in 0.2.0

There is some overlap in tickets in the current [Roadmap]() for 0.2.0. Specifically, the two super tasks both provide `nupic.core` subtasks. I would like to rearrange these tickets so that all `nupic.core` issues are defined under one super task. 

[David Ragazzi](https://github.com/david-ragazzi) has created all the necessary PRs to close out [nupic.core#266](https://github.com/numenta/nupic.core/issues/266) if they were all merged. These PRs build upon each other, which has caused a little confusion for us. For example, [nupic.core-PR#322](https://github.com/numenta/nupic.core/pull/322) builds upon [nupic.core-PR#276](https://github.com/numenta/nupic.core/pull/276), which builds upon [nupic.core-PR#318](https://github.com/numenta/nupic.core/pull/318), etc. This is not a problem as long as all these pull requests declare that they are building upon other PRs, so in the future PR authors will need ensure their PRs have these declarations. 

#### Questions
- What Windows versions are we going to target?
- What tests should be run on Appveyor before we decide to release? (unit, integration, swarming)
- Do we need to set up a `nupic.core` Appveyor build that publishes Windows-specific binary files to S3 for the NuPIC build to use when running on Appveyor?