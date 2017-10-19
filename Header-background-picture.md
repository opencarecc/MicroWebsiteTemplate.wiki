The header background picture will only be displayed on the top section of the Home page.

![header background](https://raw.githubusercontent.com/opencarecc/MicroWebsiteTemplate/wiki-assets/header-background.png)

To change it please do the following:
* add your picture (it has to be large, consider at least 2000px width and 500px height) to the `assets` folder of the micro website
* open the `stylesheets.css` file inside the `stylesheets` folder of the micro website
* find the class `.page-header`
* find the attribute `background` and change the url to fit the following template `url(/yourRepositoryName/assets/yourImageName.jpg)`