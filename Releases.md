## [Release History](https://github.com/numenta/nupic/releases)

## Creating a Release

### Prepare and push release

The steps below will release a new version of NuPIC. Once the new release tag is pushed to `master`, the next Travis-CI build will automatically deploy a [wheel](http://pythonwheels.com) for NuPIC to <https://pypi.python.org/pypi/nupic>. As an example, before this process is complete, the version number might be `1.2.3-dev`. After it is complete, the version would be `1.2.3`.

1. Remove the `-dev` from the release number in the `/VERSION` file.
1. Update `/docs/Doxyfile` by removing the `-dev` from the `PROJECT_NUMBER` value.
1. Update the `/CHANGELOG`:
  - Remove the `-dev` from the current release number at to top of the file.
1. Create a PR with the title "Release X.Y.Z" that contains the previous changes.
1. Immediately after that PR is merged, create a tag for the current release number (do this on `master` and make sure you have pulled the changes from the previous PR into master first):
    
        git checkout master
        git pull upstream master
        git tag -a X.Y.Z -m 'Third attempt at pypi deployment from Travis'
        git push upstream master X.Y.Z

    > NOTE: `X.Y.Z` must be replaced with the proper release number in the commands above. 
1. Find the release you just created on the [GitHub Releases Page](https://github.com/numenta/nupic/releases) and edit it. Update the body of the release with the contents of the `CHANGELOG` for that release version.

### Reset `master` to development

After release, `HEAD` of `master` needs to be reset back to a development stage by updating the version number and adding a `-dev` behind it in an appropriate place. As an example, after creating a release as described above, the NuPIC version number might be `1.2.3`. After the following steps are taken, it would be updated to `1.2.4-dev` or `1.3.0.dev` if the next release is minor (not bugfix).

1. Create another PR with the title "Continuing development on X.Y.Z-dev", where `X.Y.Z` is the next version under development. This PR should contain the following changes:
  - Add a new version number like `X.Y.Z-dev` at the top of the `/CHANGELOG` file with an empty change list for future changes.
  - Update the `/VERSION` file to also contain `X.Y.Z-dev` instead of the previous release version.
  - Update `/docs/Doxyfile` by to also contain `X.Y.Z-dev` in the the `PROJECT_NUMBER` value.
1. Merge the PR.
