## Developing with NuPIC

If you're a developer, and you don't want to recompiled with every python change, you should build nupic with this command:

    python setup.py develop

## Setting up [Git Hooks](http://git-scm.com/book/en/Customizing-Git-Git-Hooks)

Both `nupic` and `nupic.core` have git hooks in the `.githooks` folder of each respective repository. To put the hooks in place, check the `README.md` in the `.githooks` directory.

## Using an IDE

The following instructions will work in the most Python IDEs:
 * Open your IDE.
 * Open a project specifying the $NUPIC repository folder as location. 
 * Click with mouse right button on `setup.py` file listed on project files and select `Run` command on pop-up menu. This will call the build process. Check `output` panel to see the result.
 * If the build was successful, just click in any file with `run_*` prefix in `/scripts` folder and voilà!

If you don't have a favourite Python IDE, this article can help you to choose one:
http://pedrokroger.net/choosing-best-python-ide/

## A Clean Build

Clean all compiled files:

    make clean

Clean for new distribution installation:

    make distclean

## Pointing `nupic` to a local `nupic.core`

See the [User Overrides section](NuPIC's-Dependency-on-nupic.core#user-overrides) on the [NuPIC's Dependency on nupic.core](NuPIC's-Dependency-on-nupic.core) page.
