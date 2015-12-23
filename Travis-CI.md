We use [Travis-CI](https://travis-ci.org/) for our builds and validation of PRs (pull-requests). The environment for builds is documented [here](http://about.travis-ci.org/docs/user/ci-environment/).

For Windows related automated building see the [AppVeyor-CI](https://github.com/numenta/nupic/wiki/AppVeyor-CI.md) Wiki page.

## Travis is Running for:

- [`nupic.core`](https://travis-ci.org/numenta/nupic.core/)
- [`nupic`](https://travis-ci.org/numenta/nupic/)
- [`numenta.org`](https://travis-ci.org/numenta/numenta.org)
- [`nupic.tools`](https://travis-ci.org/numenta/nupic.tools/)

We do not have Travis enabled for:
- [`nupic-darwin64`](https://travis-ci.org/numenta/nupic-darwin64/)
- [`nupic-linux64`](https://travis-ci.org/numenta/nupic-linux64/)
- [`nupic.wallboard`](https://travis-ci.org/numenta/nupic.wallboard/)
- [`nupic.fluent`](https://travis-ci.org/numenta/nupic.fluent/)
- [`nupic.fluent.server`](https://travis-ci.org/numenta/nupic.fluent.server/)
- [`docker-nupic`](https://travis-ci.org/numenta/docker-nupic/)
- [`nupic-setup.chef`](https://travis-ci.org/numenta/nupic-setup.chef/)
- [`nupic.documents`](https://travis-ci.org/numenta/nupic.documents/)
- [`nupic.bots`](https://travis-ci.org/numenta/nupic.bots/)
- [`nupic.cerebro`](https://travis-ci.org/numenta/nupic.cerebro/)
- [`pycept`](https://travis-ci.org/numenta/pycept/)

(but we probably should)

## Run Travis CI on your forks 
It's easy to run the nupic build process using travis-ci on your forks. You'll need to [create a travis account](https://travis-ci.org/) first, then fork nupic. In your local fork, you'll have the `.travis.yaml` file, which is configured to run on every branch except master (you don't have to touch it). To enable travis on your fork, [go to your profile](https://travis-ci.org/profile) and click the switch for your NuPIC fork. You should see a travis build running any time you push to branches on your fork (except master).

Also, when you submit a [PR against master](https://github.com/numenta/nupic/pulls), travis will run against the PR whether you've set up a travis account or not. During this time, there is an indication on github that the pull request may not be safe to merge. Once the travis build passes, the warning is replaced by a "good to merge" note.
