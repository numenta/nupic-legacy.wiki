This tutorial explains Numenta's developer workflow for making and submitting contributions to the project. It is assumed you already have Git installed and working. You must [sign our Contributor License](http://numenta.org/licenses/cl/) before you contribute. See our [video tutorial](https://www.youtube.com/watch?v=Yc3PKaT1knU) on contributing to NuPIC with git and Github.

## Table of Contents
- [Branch Information](#branch-information)
- [GitHub Pull Request Model](#github-pull-request-model)
- [NuPIC vs. NuPIC Core](#nupic-vs-nupic-core)
- [Important Tips](#important-tips)

## Branch Information

> NuPIC consists of two major repositories: [`nupic`](https://github.com/numenta/nupic) and [`nupic.core`](https://github.com/numenta/nupic.core). All the information below applies to development on both repos. 

We have only one branch: `master`. Development occurs on developer branches. If you are contributing to the project, you should fork the repository and create a "feature branch" for your work. Once you have it complete, create a pull request against the `master` branch.

  * `master`: (Read-only) Do not commit directly into this branch. **All code in this branch has built and fully passed all unit tests and should be stable.**

All other branches are considered simply feature branches, which exist within forked repositories, not within the NuPIC repo itself. Only committers with push access may create branches on the NuPIC repository, so the normal flow for outside contributions involves a feature branch on a local fork.

> We don't currently deal with release branches. These will potentially be added in the future as this project matures.

## GitHub Pull Request Model

Our model involves feature branches and pull requests. Once a pull request has been created against the `master` branch of NuPIC, the PR is validated by our [tools server](http://github.com/numenta/nupic.tools) to confirm that it meets submission requirements. A Reviewer must confirm that PR is approved by the validation process before merging into master. Validation indications are clearly posted on the PR.

### Initial Setup

   1. Fork the project on GitHub (http://www.github.com/numenta/nupic).
   1. Clone the fork to your local environment for development.

### Do Good Stuff

![Our developer workflow branching strategy](images/workflow1.jpg)

   1. Create a feature branch off `master` to house atomic code changes.
   1. Satisfy the contribution requirements (see [NuPIC Contribution Standards](Contribution-Standards)).
   1. Push changes to your fork (or remote branch).
   1. Submit a pull request from your fork or branch to the `master` branch for review.
   1. Allow PR Validation to complete
   1. Incorporate community feedback.
   1. Push changes to your fork/branch -- the pull request will automatically update and PR validation will run again.
   1. Repeat if necessary.

All changes should continue to be made on the feature branch; that way the pull request you submit will automatically update to include them. Make sure to keep the feature branch updated with the latest changes from master, so that they don't diverge during your development process (this will also cause the PR validation to fail).

### Happy Path

If a contributor adheres to our [contribution standards](Contribution-Standards), the PR validation should run successfully. This validation includes:

- [Travis-CI](https://travis-ci.org/numenta/nupic) build
- Confirmation that author is on our list of [contributors](http://numenta.org/contributors)
- Assurance the PR is in a merge-able state

During validation, the PR will be marked as `pending`:

![A pull request pending successful validation](images/prstatus-pending.png)

After validation has passed, the PR will be ready to merge:

![A pull request after successful validation](images/prstatus-success.png)

### A Pull Request, Step by Step
Below is a detailed view of all the steps happening behind the scenes for a pull request.
![Our developer workflow branching strategy (detailed)](images/workflow2.jpg)

### Not So Happy Path

![A pull request after failed validation](images/prstatus-failed.png)

Sometimes things don't go well! Failure is always a possibility. We want to keep the master branch green at all times, so if any of portions of the validation process described above fails, we can't merge. If the Travis-CI build fails notifications are sent to all participants of the pull request. If any other validation steps fail, an indication of the failure is affixed to the PR in github. The Pull Request should never be approved unless the entire validation passes. Sometimes (like in the example above), the solution is simply to ensure the PR branch has merged `master` into itself. If any PRs are approved and merged into `master` while the current PR is under review, the validation process will mark the PR as failed until it has been fast-forwarded.

## NuPIC vs. NuPIC Core

NuPIC is dependent on NuPIC Core. If you make changes to NuPIC Core, those changes are not immediately available to NuPIC. However, if your changes on NuPIC Core get merged into the `master` branch of [nupic.core](https://github.com/numenta/nupic.core) as the process above describes, a pull request on NuPIC will automatically be created for you in NuPIC that updates the NuPIC Core SHA that NuPIC uses when building.

![Automatic NuPIC PR creation for NuPIC Core changes](images/auto-core-pr.png)

Once this PR passes the Travis-CI build, the rest of the team should be confident that your changes to `nupic.core` won't have any unfortunate consequences to the NuPIC project. These PRs should be merged quickly once they are green.

## Important Tips

  * Always work from a feature branch. Since all code submissions will be through a Pull Request, feature branches isolate changes from one submission to another.