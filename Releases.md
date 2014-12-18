## [Release History](https://github.com/numenta/nupic/releases)

## Creating a Release

### Prepare and push release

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

1. Create another PR with the title "Continuing development on X.Y.Z-dev", where `X.Y.Z` is the next version under development. This PR should contain the following changes:
  - Add a new version number like `X.Y.Z-dev` at the top of the `/CHANGELOG` file with an empty change list for future changes.
  - Update the `/VERSION` file to also contain `X.Y.Z-dev` instead of the previous release version.
  - Update `/docs/Doxyfile` by to also contain `X.Y.Z-dev` in the the `PROJECT_NUMBER` value.
1. Merge the PR.
