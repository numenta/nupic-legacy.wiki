NuPIC projects use [Semantic Versioning](http://semver.org/). 

## [Release History](https://github.com/numenta/nupic/releases)

## Creating a Release

The manual steps for creating a new NuPIC release are detailed below. There is also [a python script that accomplishes all these steps](https://github.com/rhyolight/nupic.devtools/blob/master/bin/bugfix-release-nupic) (work in progress).

### Prepare and push release

The steps below will release a new version of NuPIC. Once the new release tag is pushed to `master`, the next Travis-CI build will automatically deploy a [wheel](http://pythonwheels.com) for NuPIC to <https://pypi.python.org/pypi/nupic>. As an example, before this process is complete, the version number might be `1.2.3.dev0`. After it is complete, the version would be `1.2.3`.

> NOTE: `X.Y.Z` must be replaced with the proper release number in the commands below. 

1. Update `/VERSION`:
  - Remove the `.dev0` from the release number.
1. Update `/nupic/__init__.py`:
  - Remove the `.dev0` from the release number at `__version__="X.Y.Z"`
1. Update the `/CHANGELOG`:
  - Remove the `.dev0` from the current release number at to top of the file.
1. Update `/docs/Doxyfile`:
  - Remove the `.dev0` from the `PROJECT_NUMBER` value.
1. Commit your changes and create a PR with the title "Release X.Y.Z" that contains the previous changes.
1. Create a tag for the current release number:
    
        git tag -a X.Y.Z -m 'Description of release'

1. After the above PR has been merged into master, push your tag to master:

        git push upstream master X.Y.Z

1. Find the release you just created on the [GitHub Releases Page](https://github.com/numenta/nupic/releases) and edit it. Update the body of the release with the contents of the `CHANGELOG` for that release version.

### Reset `master` back to development state

After release, `HEAD` of `master` needs to be reset back to a development state by updating the version number and adding a `.dev0` behind it in the appropriate places. As an example, after creating a release as described above, the NuPIC version number might be `1.2.3`. After the following steps are taken, it would be updated to `1.2.4.dev0` or `1.3.0.dev0` if the next release is minor (not bugfix).

1. Create another PR with the title "Continuing development on X.Y.Z.dev0", where `X.Y.Z` is the next version under development. This PR should contain the following changes:
  - Update the `/VERSION` file to also contain `X.Y.Z.dev0` instead of the previous release version.
  - Update the `/nupic/__init__.py` file to also contain `X.Y.Z.dev0` instead of the previous release version.
  - Add a new version number like `X.Y.Z.dev0` at the top of the `/CHANGELOG` file with an empty change list for future changes.
  - Update `/docs/Doxyfile` by to also contain `X.Y.Z.dev0` in the the `PROJECT_NUMBER` value.
1. Merge the PR.