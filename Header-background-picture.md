If you want to add a background picture to the header section of the home page you should do the following:
* add your picture (it has to be large) to the `assets` folder of the micro website
* open the `stylesheets.css` file inside the `stylesheets` folder of the micro website
* find the class `.page-header` (or go to line 107)
* find the attribute `background` and change the url to fit the following template `url(/yourRepoURL/assets/yourImageName.jpg)`