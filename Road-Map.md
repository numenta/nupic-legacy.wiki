## Goals
The primary goal of Numenta is to increase the adoption and usage of the Cortical Learning Algorithm (CLA). With regards to the NuPIC project, this translates into two very clear objectives:

1. Increase the number of productive developers of NuPIC
2. Increase the number of code contributors to NuPIC

### Developer Ease of Use
One important way to increase the number of productive developers of NuPIC is to focus on improving the overall developer experience and ease of use of the NuPIC codebase.

The following prioritized list of tangible tasks represent the direction the NuPIC team plans on driving our project over the next quarter.

## Task List, as of August 2013

- [Hackathon NLP Focus](Road-Map#hackathon-nlp-focus)
- [Manage External Dependencies Better](Road-Map#manage-external-dependencies-better)
- [Numenta.org Content Reorg](Road-Map#numentaorg-content-reorg)
- [C++ Spatial Pooler Implementation](Road-Map#c-spatial-pooler-implementation)
- [CI and Build Improvements](Road-Map#ci-and-build-improvements)
- [Introduce Proper Versioning Strategy](Road-Map#introduce-proper-versioning-strategy)
- [Continuous Test Reporting and Archiving](Road-Map#continuous-test-reporting-and-archiving)

### Hackathon NLP Focus 

**Status:** In Progress

**Description:** Prepare tools, documentation, and guidance for the upcoming Hackathon Nov 2-3.

**Tasks:**
- Prepare docs
  - ~~[Construct Hackathon wiki on NLP Tools available](https://issues.numenta.org/browse/NPC-383)~~
  - ~~[Expand existing NLP domain wiki to include some detailed guidance and instructions](https://issues.numenta.org/browse/NPC-384)~~
- Prepare tools
  - [normalized sdr encoder](https://issues.numenta.org/browse/NPC-382)
  - ?
- [NLP Baseline for comparison](https://issues.numenta.org/browse/NPC-385) [In Progress]
- [Anomaly detection guidance](https://issues.numenta.org/browse/NPC-386)
- [General word corpus](https://issues.numenta.org/browse/NPC-387) [In Progress]
- [Find best way of feeding word SDRs into CLA](https://issues.numenta.org/browse/NPC-388)

### Manage External Dependencies Better

**Status:** Stalled

**Description:** We are not so sure that any of the tickets below are truly valid anymore. Initially, because internal Grok projects were a bit non-standard and packaged up all their external dependencies, NuPIC was also doing the same thing. All the tickets below were artifacts of that situation. Because internal Grok processes are changing due to new development, we will likely be able to safely rely on a `requirements.txt` and a packaging tool like `setuptools` and `pip` to install these dependencies properly in any environment. In this case, all the tickets below become moot. 

**Tasks:**
- [Modular design, remove static libs](https://issues.numenta.org/browse/NPC-120) **[Blocked]**
- [Create a build script that assumes dependencies are already installed](https://issues.numenta.org/browse/NPC-305)
- [Document linux64 and darwin64 python environment usage](https://issues.numenta.org/browse/NPC-316)
- [Remove external dependencies from NuPIC repo](https://issues.numenta.org/browse/NPC-308) **[Blocked]**
- ~~[Create virtualenv repo for darwin64](https://issues.numenta.org/browse/NPC-304)~~
- ~~[Create virtualenv repo for linux64](https://issues.numenta.org/browse/NPC-303)~~
- [Switch Travis CI to use externals repo](https://issues.numenta.org/browse/NPC-306) **[Blocked]**

### [Numenta.org Content Reorg](https://issues.numenta.org/browse/NPC/component/10006)

**Status:** Stalled

**Description:** See [Watcher ⟹ Builder Obstacles](https://github.com/numenta/nupic/wiki/NuPIC-Consumer-Engagement-Strategy#watcher--builder-obstacles-1)

**Tasks:**
- [New numenta.org landing page focused towards Watchers](https://issues.numenta.org/browse/NPC-288) [In Progress]
- [New NuPIC website page with emphasis on Watchers](https://issues.numenta.org/browse/NPC-291) [In Progress]
- [New CLA page on numenta.org](https://issues.numenta.org/browse/NPC-289) [In Progress]
- [New page on numenta.org focusing on defining the importance of the CLA and NuPIC](https://issues.numenta.org/browse/NPC-292) [In Progress]
- [FAQ page needs to be fully populated and categorized](https://issues.numenta.org/browse/NPC-287) [Sprint 4]

### [C++ Spatial Pooler Implementation](https://issues.numenta.org/issues/?jql=labels%20%3D%20%22spatial-pooler-c%2B%2B%22)

**Status:** In Progress

**Tasks:** See link in header above.

### CI and Build Improvements

**Status:** Open

**Tasks:**

- [Travis shouldn't require merging master when it changes](https://issues.numenta.org/browse/NPC-229) [Sprint 4]
- [Test / Build Index view for archived artifacts](https://issues.numenta.org/browse/NPC-334) [Sprint 4]
- ~~[build artifacts are archived by SHA, not travis build number](https://issues.numenta.org/browse/NPC-326)~~

### [Introduce Proper Versioning Strategy](https://issues.numenta.org/browse/NPC/component/10015)

**Status:** Open

**Description:** We need to have a standard versioning and release strategy, to include major/minor version numbers and point releases (bugfixes). This will help us plan our project better, especially if we take advantage of the JIRA tools available for software milestones and versions.

**Tasks:**
- [Configure JIRA to define versions and features of versions for better tracking](https://issues.numenta.org/browse/NPC-330)
- [Take advantage of Github Releases](https://issues.numenta.org/browse/NPC-331)
- [Reorganize Roadmap based on releases](https://issues.numenta.org/browse/NPC-332)

### [Continuous Test Reporting and Archiving](https://issues.numenta.org/browse/NPC/component/10016)

**Status:** Open

**Description:** While we do run tests, the coverage is bad, and the report doesn't go anywhere. For every build that runs against master, we should publish reports that are easily accessible from numenta.org. Once these reports exist, we can start keeping track of trends within our builds like duration and test coverage percentage.

**Tasks:**
- [Publish test results and coverage reports to S3](https://issues.numenta.org/browse/NPC-333)
- [Create an easily navigable index for these reports to visitors can peruse the history](https://issues.numenta.org/browse/NPC-334)
- [Create trend reports, to include alerts when coverage decreases](https://issues.numenta.org/browse/NPC-335)
- [Unit test output should be xunit format so CI can properly report errors](https://issues.numenta.org/browse/NPC-114)
- [Trend report on build duration](https://issues.numenta.org/browse/NPC-336)

## Backlog of Upcoming Issues
- Automated API documentation
- Pure C++ implementation
- Language bindings for arbitrary languages
- Language-independent serialization format
- Backwards-compatibility promise for future 1.X.X releases
- (Maybe) Windows supported
- Builds and tests in all major environments
- [Extensible experiment framework](https://issues.numenta.org/browse/NPC-123)
- [No external dependencies](https://issues.numenta.org/browse/NPC-120) (modularity)
- Clean up extension interfaces
- [Automatic documentation created and published on each build](https://issues.numenta.org/browse/NPC-54)
- [NuPIC is installable with pip](https://issues.numenta.org/browse/NPC-56)
- Implement other standard ML algorithms as OPF models
- Create standard benchmarks for CLA model vs other models
- Create new encoders and metrics


## Completed Issues
- Swarming
- [Build Archives](https://issues.numenta.org/browse/NPC-148)
- [Python 2.7](https://issues.numenta.org/browse/NPC-121)