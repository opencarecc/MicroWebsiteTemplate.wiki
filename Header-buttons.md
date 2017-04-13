If you want to change the links or the text of the buttons in the header section of the home page you should do the following:
* open the `homeheader.html` file inside the `_includes` folder of the micro website
* find the `<a>` tag
* to change the link add your URL after the `href` and inside the double quotes `" "`
* to change the text on the button add your text right before the `</a>` closing tag

If you want to remove a button comment out the correspondent `<a>` tag by adding `<!--` before the tag and `-->` after the `</a>` closing tag, example:<br>
`<!-- <a href="https://github.com/opencarecc/MicroWebsiteTemplate/wiki" class="btn">Build your own!</a> -->`