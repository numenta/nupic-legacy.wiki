## Project Priorities

The following are the various projects and their relative priorities. This is a very high level list that is used to determine what should go into each milestone and encourage community contributors to work on high-priority projects.

| Priority | Project                        | Issue                                  |
|----------|--------------------------------|----------------------------------------|
| High     | Serialization                  | [#1450](/numenta/nupic/issues/1450)    |
| High     | Pluggable Components           | [#2093](/numenta/nupic/issues/2093)    |
| High     | Code Hygiene and Tooling       | [#2095](/numenta/nupic/issues/2095)    |
| High     | Windows Build                  |                                        |
| Medium   | Complete C++ API               | [#367](/numenta/nupic.core/issues/367) |
| Medium   | Flexible Network Configuration | [#2094](/numenta/nupic/issues/2094)    |
| Medium   | Decoupling Hypersearch         | [#1236](/numenta/nupic/issues/1236)    |
| Medium   | Application Examples           |                                        |
| Low      | Binary Distributions           |                                        |
| Low      | Python 3 Compatibility         |                                        |
| N/A      | GPU Support                    |                                        |

## [NuPIC Roadmap](http://status.numenta.org/roadmap)

Our Roadmap is dynamically generated from GitHub Issues. 

It reflects the state of our primary NuPIC repositories: [`nupic`](https://github.com/numenta/nupic), [`nupic.core`](https://github.com/numenta/nupic.core), [`nupic-linux64`](https://github.com/numenta/nupic-linux64), [`nupic-darwin64`](https://github.com/numenta/nupic-darwin64).

There are two sections displayed within Roadmap Milestones. The <u>Major Initiatives</u> section contains "super issues", which are the primary high-level initiatives to be completed. They should define a high-level goal and contain a list of sub-tasks, which are also GitHub issues.

## Proper Issue Formatting

In order for the [Roadmap](http://status.numenta.org/roadmap) to work properly, some issue conventions must be used. If you are unfamiliar with any of these terms, [see the GitHub Issue Terms](#github-issue-terms) at the bottom of this document. 

### Updating the Roadmap

The Roadmap is not an editable document. It is populated with data entirely from GitHub. In order for an issue to display properly in the Roadmap, you must:

- create an issue in a primary repo ([`nupic`](https://github.com/numenta/nupic), [`nupic.core`](https://github.com/numenta/nupic.core), [`nupic-linux64`](https://github.com/numenta/nupic-linux64), or [`nupic-darwin64`](https://github.com/numenta/nupic-darwin64))
- apply the `super` label if this is a super issue
- assign the issue to an existing milestone like `0.2.0`, `0.2.1`, or `0.5.0`, etc. 
- provide a high-level description of the initiative at the top of the issue description
- provide a list of sub-tasks that must be complete for the initiative to be considered done
  - format the list of sub-tasks properly ([see below](#proper-sub-task-formatting))
  - each sub-task issue should be assigned to the same milestone as the super issue

> **NOTE**: If you do not have the permissions to do the tasks above, contact a [committer](http://numenta.org/committers/) for help. 

#### Proper Sub-Task Formatting

Use the following ["task list" markdown syntax](https://github.com/blog/1375%0A-task-lists-in-gfm-issues-pulls-comments) to define sub-tasks. Each line of markdown in the task list must either contain the issue number using the `#1234` syntax, or the URL to the issue. For example, the tasks defined below will link properly to the super issue:

```
- [ ] Derived implementations of SP: https://github.com/numenta/nupic.core/issues/350
- [ ] Vision code. Issue: #1863 
- [ ] [move randomSP from flat spatial pooler to SP and remove FlatSP](https://github.com/numenta/nupic.core/issues/350)
```

You may also include "task list" items that do not link to a sub-task issue (as a placeholder, or because the subtask is too trivial to create an issue). 

If you do this correctly, the progress indicators on the [Roadmap](http://status.numenta.org/roadmap) will be automatically updated, and a list of subtask links will populate below each super issue. 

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

Super issues **MUST** have the `super` label, which is useful for filtering and required for inclusion in the [NuPIC Roadmap](http://status.numenta.org/roadmap). They may also have other labels. Super issues **SHOULD** be assigned to a milestone. A super issue's sub-tasks **SHOULD** be assigned to the same milestone as the super issue it belongs to, otherwise it will display in a different milestone as a stand-alone issue. Initiatives that span across milestones should have separate super issues within each milestone, with an optional "super-super" issue that links the two together (which does not have to be within any milestone, it is just a grouping mechanism).  