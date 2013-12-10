The Github wiki is implemented using [gollum](https://github.com/gollum/gollum#readme).  For more complex editing it's possible to **git clone** the wiki and work locally.

# Clone Wiki

1. Click on [Wiki](https://github.com/numenta/nupic/wiki)
2. Click on [Git Access](https://github.com/numenta/nupic/wiki/_access)
3. Copy **writable** git location.
4. Clone the location like `git clone git@github.com:numenta/nupic.wiki.git`

You can then **pull** changes made online or via other peoples cloned repositories and **push** your work back to the central site.

# Install Github/gollum 

* Install gollum: `gem install gollum`
* Install Markdown support: `gem install rdiscount`

## Running Gollum

Then in the root of your cloned copy run `gollum` which will run a webserver on http://127.0.0.1:4567.  Note that the page content shown reflects 
the latest committed values for each file.  If you want to see what your latest changes would look like you need to `git commit` locally before you run`gollum`.

# Adding Images

You can only add resource files to the wiki with a local checkout. Place your files in the `images/` folder, and reference them like this:

    ![alternate text](images/your-file.png)
