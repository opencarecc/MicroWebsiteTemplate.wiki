All micro websites are based on Jekyll and GitHub Pages.
This combination of a publishing system and hosting makes it easy to:
- keep project's documentation and actual project files in the same place, the repository, _thanks to GitHub Pages_
- create and publish a variety of content in an easy-to-use language (markdown) and arrange the site layout to match the project's needs, _thanks to Jekyll_

**GitHub Pages will automagically support and build your website through Jekyll, but it will be a good idea to install Jekyll locally on your machine so you can preview your changes and additions immediately instead of having to** `commit > push > wait for the Jekyll build` **all the time ;)**

## Create a new micro website
* Copy all the content from the `gh-pages` branch of the MicroWebsiteTemplate repository to the `gh-pages` branch of your destination project's repository
* Install Jekyll following these specific steps of this [guide](https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/):
  * [Requirements](https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/#requirements)
  * [Step 2.5](https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/#step-2-install-jekyll-using-bundler)
* Install the [Atom](https://atom.io/) text editor
* Open Atom's `Preferences > Install` and install the `Jekyll` package
* Click on `Packages > Jekyll > Toggle Server`
* Open a browser and paste `http://localhost:3000/` in the address bar
* Your Jekyll website is served 

_From now on whenever you make any changes to the content of your new micro website you can just refresh the page at `http://localhost:3000/` to see the changes in action before committing them to the repository_

## Preview an existing micro website
* Clone to desktop the repository containing the micro website and switch to the `gh-pages` branch
* Install Jekyll following these specific steps of this [guide](https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/):
  * [Requirements](https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/#requirements)
  * [Step 2.5](https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/#step-2-install-jekyll-using-bundler)
* Install the [Atom](https://atom.io/) text editor
* Open Atom's `Preferences > Install` and install the `Jekyll` package
* Click on `Packages > Jekyll > Toggle Server`
* Open a browser and paste `http://localhost:3000/` in the address bar
* Your Jekyll website is served 

_From now on whenever you make any changes to the content of the micro website you can just refresh the page at `http://localhost:3000/` to see the changes in action before committing them to the repository_

## Notes
We suggest using Atom and the Jekyll package to build the static website, it is handy but of course it is not mandatory.

If you want to use your preferred text editor instead of Atom you can certainly do it, but you have to launch the builder from the command line, please see:
* [Step 4: Build your local Jekyll site](https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/#step-4-build-your-local-jekyll-site)