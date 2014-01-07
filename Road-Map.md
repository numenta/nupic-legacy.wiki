## Goals
The primary goal of Numenta is to increase the adoption and usage of the Cortical Learning Algorithm (CLA). With regards to the NuPIC project, this translates into two very clear objectives:

1. Increase the number of productive developers of NuPIC
2. Increase the number of code contributors to NuPIC

### Developer Ease of Use
One important way to increase the number of productive developers of NuPIC is to focus on improving the overall developer experience and ease of use of the NuPIC codebase.

The following prioritized list of tangible tasks represent the direction the NuPIC team plans on driving our project over the next quarter.

## Task List (currently being updated)

- [CI and Build Improvements](Road-Map#ci-and-build-improvements)
- [Introduce Proper Versioning Strategy](Road-Map#introduce-proper-versioning-strategy)
- [Continuous Test Reporting and Archiving](Road-Map#continuous-test-reporting-and-archiving)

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
- [C++ Spatial Pooler Implementation](https://issues.numenta.org/issues/?jql=labels%20%3D%20%22spatial-pooler-c%2B%2B%22)
- Swarming
- [Build Archives](https://issues.numenta.org/browse/NPC-148)
- [Python 2.7](https://issues.numenta.org/browse/NPC-121)