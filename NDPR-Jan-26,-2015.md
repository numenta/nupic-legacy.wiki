Unfortunately, the [video of this meeting](https://www.youtube.com/watch?v=hkUFjr6X-F4) was somehow recorded without any audio. I've put together the following meeting knows as best as I could. -- Matt

## Milestone 0.2.0: Windows OS Compatibility

The goal of this milestone is to update the `nupic.core` and `nupic` codebases to support Windows builds[*](#questions). NuPIC 0.2.0 will be released as soon as developers have confirmed that a NuPIC [Appveyor](http://www.appveyor.com/) build is running and tests are passing[*](#questions).

Tasks related to Appveyor integration with current build pipelines and tooling will be offset to milestone 0.3.0. This includes `nupic.core` Appveyor builds (although we probably need to confirm that they work[*](#questions)). 

### State of current tickets in 0.2.0

There is some overlap in tickets in the current [Roadmap]() for 0.2.0. Specifically, the two super tasks both provide `nupic.core` subtasks. I would like to rearrange these tickets so that all `nupic.core` issues are defined under one super task (same with NuPIC). 

[David Ragazzi](https://github.com/david-ragazzi) has created all the necessary PRs to close out [nupic.core#266](https://github.com/numenta/nupic.core/issues/266) if they were all merged. These PRs build upon each other, which has caused a little confusion for us. For example, [nupic.core-PR#322](https://github.com/numenta/nupic.core/pull/322) builds upon [nupic.core-PR#276](https://github.com/numenta/nupic.core/pull/276), which builds upon [nupic.core-PR#318](https://github.com/numenta/nupic.core/pull/318), etc. This is not a problem as long as all these pull requests declare that they are building upon other PRs, so in the future PR authors will need ensure their PRs have these declarations. 

#### Serialization [Windows build: Include NTA_SERIALIZATION_ON](https://github.com/numenta/nupic.core/pull/318)

We would like to close [Windows build: Include NTA_SERIALIZATION_ON](https://github.com/numenta/nupic.core/pull/318) in favor of fixing up Cap'n Proto properly for Windows builds. I've replaced it with [Ensure Cap'n Proto doesn't break Windows builds](https://github.com/numenta/nupic.core/issues/321), which presents a broader problem to solve. [Richard Crowder](https://github.com/rcrowder) has already commented on this, and we agree with his assessment. 

### Next Steps

The ball is in the court of NuPIC Reviewers to review [Windows build: Discard NTA_PLATFORM_* in favor of NTA_OS_* and NTA_ARCH_* macro variables](https://github.com/numenta/nupic.core/pull/313), because it is a bottleneck for further PRs (as described above). 

### Questions
- What Windows versions are we going to target?
- What tests should be run on Appveyor before we decide to release? (unit, integration, swarming)
- Do we need to set up a `nupic.core` Appveyor build that publishes Windows-specific binary files to S3 for the NuPIC build to use when running on Appveyor?