I get a lot of corrections and updates for <http://numenta.org> from the community, so here are some instructions on how to make changes to the site yourself.

1.  Install Jekyll

    The site is hosted by [Github Pages](http://pages.github.com), which uses [Jekyll](http://jekyllrb.com/) to build and deploy. Read the Pages docs as well as this document on [using Jekyll with Pages](https://help.github.com/articles/using-jekyll-with-pages).

1.  Fork [NuPIC](https://github.com/numenta/nupic)

    The source code for numenta.org is within the `gh-pages` branch of the NuPIC repo: <https://github.com/numenta/nupic/tree/gh-pages>. So you're going to need to create your own fork of NuPIC and checkout the `gh-pages` branch. 

        git checkout gh-pages

1. Create a local branch of `gh-pages` with your changes

    Now that you're on the `gh-pages` branch, create your own branch from it that contains your changes.

        git checkout -b my-site-work

3. Make your changes

4. Run the site locally

    Before you submit any changes, you need to ensure that everything builds and runs properly locally. If you submit changes that break things, the page will not build on Github Pages and won't be deployed to <http://numenta.org>.

        jekyll serve --watch --baseurl=

    The `--watch` allows you to make changes to local files and the server will redeploy the files so you can see them live. The `--baseurl=` tells Jekyll that there is no URL path. 

    Navigate to <http://localhost:4000> to see the site running.

5. Create a PR **against the `gh-pages` branch**

6. Wait for approval

7. Ensure your changes are live

    Once the PR has been merged into `gh-pages`, you should see your changes on <http://numenta.org> within 10 minutes (usually much faster).

## Notes about the site structure

We use a mixture of HTML and markdown for content. Sometimes we need all the power of HTML, but whenever possible we just include a markdown file from `_includes/content`. When this is done, you'll see the main HTML page look something like this:

    ---
    layout: default
    title: NuPIC Code of Conduct for Events
    ---

    <section>
      {% capture code %}
      {% include content/code-of-conduct.md %}
      {% endcapture %}
      {{ code | markdownify }}
    </section>

This is a way to read the markdown from a file within the `_includes/content` directory and convert it to HTML inline (or 'markdownify' it).

Markdown files can contain a mixture of HTML and markdown, but mixing them can be a bit tricky. Jekyll will complain to you if it can't understand.

## Warnings

- Don't **EVER** touch [`CNAME`](https://github.com/numenta/nupic/blob/gh-pages/CNAME) or [`_config.yml`](https://github.com/numenta/nupic/blob/gh-pages/_config.yml).
- Be careful with ampersands within markdown. Use `&amp;` instead of `&` within links. In some cases, Jekyll will run fine locally, but within Github Pages it will barf and you'll never know without contacting Github Support.