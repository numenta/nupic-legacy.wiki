Our Road Map is dynamically generated from GitHub Issues. 

## [NuPIC Road Map](http://status.numenta.org/roadmap) 

It reflects the state of our primary NuPIC repositories: [`nupic`](https://github.com/numenta/nupic), [`nupic.core`](https://github.com/numenta/nupic.core), [`nupic-linux64`](https://github.com/numenta/nupic-linux64), [`nupic-darwin64`](https://github.com/numenta/nupic-darwin64).

Only **super issues** are displayed within Road Map Milestones. These are the primary high-level initiatives to be completed. They should group together sub-tasks.

## Proper Issue Formatting

In order for the [Road Map](http://status.numenta.org/roadmap) to work properly, some issue conventions must be used. If you are unfamiliar with any of these terms, [see the GitHub Issue Terms](#github-issue-terms) at the bottom of this document. 

### Updating the Road Map

The Road Map is not an editable document. It is populated with data entirely from GitHub. In order for an issue to display properly in the Road Map, you must:

- create an issue in a primary repo ([`nupic`](https://github.com/numenta/nupic), [`nupic.core`](https://github.com/numenta/nupic.core), [`nupic-linux64`](https://github.com/numenta/nupic-linux64), or [`nupic-darwin64`](https://github.com/numenta/nupic-darwin64))
- apply the `super` label if this is a super issue
- assign the issue to a milestone
- provide a high-level description of the initiative at the top of the issue description
- provide a list of sub-tasks that must be complete for the initiative to be considered done
- format the list of sub-tasks properly
- separate the description from the list of sub-tasks with the `* * *` markdown line (horizontal rule syntax)

> **NOTE**: If you do not have the permissions to do the tasks above, contact a [committer](numenta.org/committers/) for help. 

#### Proper Sub-Task Formatting

Use the following syntax when listing issue sub-tasks within super issues:

    - [ ] [TITLE OF ISSUE 1](URL TO ISSUE 1)
    - [ ] [TITLE OF ISSUE 2](URL TO ISSUE 2)

OR

    - [X] #2345

If you do this correctly, the progress indicators on the [Road Map](http://status.numenta.org/roadmap) will be automatically updated, and a list of subtasks will populate within super issues. 

If there are sub-tasks within a super issue that do not have associated issues, you should still use the `- [ ]` checkbox syntax so the progress indicators are valid.

#### Super Issue Formatting Example

Below is an example of a properly-formatted super issue description from [#1429](https://github.com/numenta/nupic/issues/1429):

```
We want to clean up our builds and make the `nupic.core` build more separate from the `nupic` build. We currently have a `CMakeLists.txt` file in each repository, but it seems like it should only be in `nupic.core`, and then the `nupic` build should just put the `nupic.core` binary in the right place and run on top of it. 

We also need to create a proper CMake style guide and make sure we're adhering to it. 

* * *

- [ ] [Create a CMake style guide](https://github.com/numenta/nupic.core/issues/205)
- [ ] [Adhere to CMake Style Guide](https://github.com/numenta/nupic.core/issues/206)
- [ ] [Remove hard-coded reference to `${REPOSITORY_DIR}/extensions/core` from CMakeLists.txt](https://github.com/numenta/nupic/issues/1430)
- [ ] [Remove CMake build process from NuPIC](https://github.com/numenta/nupic/issues/1436)
- [ ] [install `nupic.core` into system location by default](https://github.com/numenta/nupic/issues/1437)
- [ ] [look up `nupic.core` library on system PATH during nupic build](https://github.com/numenta/nupic/issues/1438)
- [ ] [CMake process should be run within setuptools, not before](https://github.com/numenta/nupic/issues/1248)
- [ ] [nupic.core standalone binary file is available by SHA on S3](https://github.com/numenta/nupic.core/issues/202)
- [ ] [NuPIC reuses nupic.core binary during installation](https://github.com/numenta/nupic/issues/1421)
```

## Creating New Milestones

Milestones should follow a serial alpha-numeric naming convention. For example, if the current last milestone is "Echo", the next milestone should be "Foxtrot". If the current last milestone is "nupic v0.1", the next milestone should be "nupic v0.1.1" or "nupic v0.2". Etc. 

New Milestones should be created through the GitHub interface for each of these repos: [`nupic`](https://github.com/numenta/nupic), [`nupic.core`](https://github.com/numenta/nupic.core), [`nupic-linux64`](https://github.com/numenta/nupic-linux64), [`nupic-darwin64`](https://github.com/numenta/nupic-darwin64). The top-level description and due date for the milestone should be in the [`nupic`](https://github.com/numenta/nupic) repo. All the others may be empty. 

* * *

## GitHub Issue Terms

We are taking advantage of many GitHub Issue tracker features. Many are very flexible. Below you'll find definitions of how we're using them.

**Milestones** indicate _feature sets_ that would potentially be releasable upon completion. They may or may not have a "due date". As we get closer to completing milestones, we will probably add a due date. Because milestones may not have a due date, milestone names must be alphanumerically serial to indicate an order.

**Labels** are arbitrary text tags that can be applied to any issue. Issues can have many labels. Useful for filtering. Very flexible, can be used in many ways. We to use `P1`..`P4` labels to indicate issue importance. 

**Issues** can be stand-alone or a part of a **super issue** (see below). They should always be assigned a milestone (if scheduled for work) and relevant labels. 

**Issue Links**: Any issue can link to any other issue, even in a completely different repo. When an issue is referenced from another issue, it is indicated in GitHub. We use this all over the place, using our own ad-hoc conventions like "Depends on #123" and "Blocks #345" and "See #678". This is extremely useful, but very simple.  **Issue Links** are also used to create super issues. 

**Super Issues** group sub-tasks common to a certain feature or high-level goal. These are the primary high-level initiatives within milestones. Super issue descriptions should summarize goals for the completion of an initiative and list discrete sub-tasks that are required to be completed before the initiative is complete. 

Super issues **MUST** have the `super` label, which is useful for filtering and required for inclusion in the [NuPIC Road Map](http://status.numenta.org/roadmap). They may also have other labels. Super issues **SHOULD** be assigned to a milestone. A super issue's sub-tasks **SHOULD** be assigned to the same milestone as the super issue it belongs to, otherwise it will display in a different milestone as a stand-alone issue. Initiatives that span across milestones should have separate super issues within each milestone, with an optional "super-super" issue that links the two together (which does not have to be within any milestone, it is just a grouping mechanism).  