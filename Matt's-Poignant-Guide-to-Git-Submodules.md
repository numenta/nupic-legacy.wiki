The `nupic` project is temporarily attached to `nupic.core` through a [git submodule](http://git-scm.com/docs/git-submodule). This makes changing code within these two repositories more complicated. This is a guide to doing it by editing the submodule in place within the parent repository.

This workflow allows you to do all your work from within the submodule and keep it there still attached to the parent repository.

## Editing submodule in place

### Update the submodule

From parent project, you must update the submodule so it has the latest code.

    git submodule update

This will checkout files from the submodule's origin and place them into the submodule's directory. It is now in a detached HEAD state.

### Add your remote fork

The submodule is simply a git repository. This means you can go into the submodule and work in it like you would any other git repo. The only strange thing about it is that the `.git/config` is not stored within the submodule itself, but within the parent module. For example:

    cat nta/.git

And you'll see a redirection to the git config for this submodule within the parent project:

    gitdir: ../.git/modules/nupic.core

This means that you can create remotes, branches, etc. within the submodule and blow it all away by removing it entirely and re-initializing it without losing information about your branches and remotes.

From within the `nta` directory (which is the `nupic.core` submodule) update the `origin` remote to point to your fork.

    cd nta
    git remote set-url origin git@github.com:YOUR_USERNAME/nupic.core.git

Add a new remote to point to the upstream remote location.

    git remote add upstream https://github.com/numenta/nupic.core.git

If you traverse back up to the parent repository and do `git status`, there should be no changes because you've only touched git configuration at this point.

### Checkout a working branch on your submodule fork and do good things

You can't make any changes without a branch, but you can create a new branch from the detached HEAD state easily enough. From within the submodule:

    git checkout -b work-branch

Do your work within the submodule as you would normally. Make the changes you need to make and commit them in a local working branch.

You are changing the code in place, so all changes you make will be used by the parent project. 

### Checkout a working branch within the parent repo for simultaneous work

While you are changing the submodule, you can also make changes to the parent project. When you switch branches within the parent project, the submodule will not change (it will always stay pointing to the same branch). So you need to create different branches within the submodule the correspond to different branches work you're going in the parent.

### Always commit changes to the submodule first

Once the submodule work is ready, you should push that code to a remote branch and create a PR normally. Once the PR is merged into the master branch, you can checkout `master` from within the submodule, which will contain your PR changes after the merge.

Now go back to the parent module, and you should see that the submodule has been modified (because it is now at head of `master` instead of pointing to the origin SHA when work began). This is fine, because you're ready to push your changes to the parent project as well as reference the new submodule SHA at tip of `master`. Simply add the submodule with your commit.

    git add nta
    git add your-other-changes
    git commit -m "Updating to use newest nupic.core and associated local code changes"

Then push this to the parent's remote branch and the build should run in Travis to confirm everything is working properly. 