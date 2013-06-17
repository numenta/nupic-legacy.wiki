***

> WORKING DRAFT

***

This tutorial explains Numenta's developer workflow for making and submitting contributions to the project.

This tutorial assumes you already have Git installed and working. Also be sure to [sign our Contributor License](http://numenta.org/licenses/cl/), if you haven't already, before you contribute. 

## Branch Information

Development occurs on branches. If you are contributing to the project, you should fork the repository and create a "feature branch" for your work. Once you have it complete, create a pull request against the `master` branch.

  * `master`: (Read-only) Do not commit directly into this branch. **All code in this branch has built and fully passed all unit tests and should be stable.**

  * `gh-pages`: The [Github Pages](http://pages.github.com) branch, which builds <http://numenta.org>.

All other branches are considered simply feature branches. It is preferred that all feature branches exist within forked repositories, not within the NuPIC repo itself. Only committers with push access may create branches on the NuPIC repository, so the normal flow for outside contributions involves a feature branch on a local fork.

> We don't currently deal with release branches. These will potentially be added in the future as this project matures.

## Git Pull Request Model

Our model involves feature branches and pull requests. Once a pull request has been created against the `master` branch of NuPIC, the PR is validated by our [tools server](http://github.com/numenta/nupic.tools) to confirm that it meets submission requirements. A Reviewer must confirm that PR is approved by the validation process before merging into master. Validation indications are clearly posted on the PR.

## Initial Setup (for non-committers)

   1. Fork the project on GitHub (http://www.github.com/numenta/nupic).
   1. Clone the fork to your local environment for development.

## Do Good Stuff

![Our developer workflow branching strategy](images/workflow1.jpg)

   1. Create a feature branch off `master` to house atomic code changes.
   1. Satisfy the contribution requirements (see [NuPIC Contribution Standards](https://github.com/numenta/nupic/wiki/Contribution-Standards)).
   1. Push changes to your fork (or remote branch).
   1. Submit a pull request from your fork or branch to the `master` branch for review.
   1. Allow PR Validation to complete
   1. Incorporate community feedback.
   1. Push changes to your fork/branch -- the pull request will automatically update and PR validation will run again.
   1. Repeat if necessary.

All changes should continue to be made on the feature branch; that way the pull request you submit will automatically update to include them. Make sure to keep the feature branch updated with the latest changes from master, so that they don't diverge during your development process (this will also cause the PR validation to fail).

### Happy Path

If a contributor adheres to our [contribution standards](https://github.com/numenta/nupic/wiki/Contribution-Standards), the PR validation should run successfully. This validation includes:

- [Travis-CI](https://travis-ci.org/numenta/nupic) build
- Confirmation that author is on our list of [contributors](http://numenta.org/licenses/cl/contributors.html)
- Assurance the PR has merged the `master` branch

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

## Important Tips

  * Always work from a feature branch. Since all code submissions will be through a Pull Request, feature branches isolate changes from one submission to another.
  * Always start your new branch from the branch you want to submit to: `git checkout -b myfeature dev-master`
  * Remember to submit your Pull Request to the `dev-master` branch and not `master`.