### Grid blocks arrangement
If you want to change the arrangement of the grid blocks of the home page you should do the following:
* open the `index.html` file in the root folder of the micro website
* to remove a block comment out the `include` tag you want to hide, example: `<!-- {% include news.html %} -->`
* to move a block cut the `include` tag you want to move and paste to a different order in the same `row` div or to a different `row` div
    * ! IMPORTANT INFO !
    * to maintain a good visual layout please always have two `include` tags in each `row` div (with the exception of the `{% include tutorials.html %}` that will need to be the only tag in a `row` div)
* to remove a whole line of the grid please comment out the `row` div you want to hide, example: <br>
`<!-- <div class="row">{% include tutorials.html %}</div> -->`

Available grid blocks are<br>
`{% include slick_slider.html %}`<br>
`{% include video.html %}`<br>
`{% include release_notes.html %}`<br>
`{% include tutorials.html %}`<br>
`{% include news.html %}`<br>
`{% include contribute.html %}`<br>
`{% include license.html %}`<br>
`{% include credits.html %}`<br>

### Change slider pictures and caption
If you want to change the pictures in the slider of the home page you should do the following:
* open the `slick_slider.html` file in the `_includes` folder of the micro website
* change the URL in the `img` tag with the URL of your picture
    * you can add your picture to the assets folder, but they can be hosted elsewhere (eg. flickr) as well
* to change the text below the slider add your text after the `<p>` tag and before the `</p>` tag
* to remove the text below the slider just comment out the `<p>` tag, example:<br>
`<!-- <p>example text</p> -->`

### Add video
If you want to place a video in place of the slider of the home page you should do the following:
* open the `index.html` file in the root folder of the micro website
* comment out `<!-- {% include slick_slider.html %} -->`
* un-comment `{% include video.html %}`
* open the `video.html` file in the `_includes` folder of the micro website
* find the `iframe` tag and change the URL to the one of your video
* to change the text below the video add your text after the `<p>` tag and before the `</p>` tag
* to remove the text below the video just comment out the `<p>` tag, example:<br>
`<!-- <p>example text</p> -->`

### Change tutorials section pictures and links
If you want to change the pictures in the tutorials section of the home page you should do the following:
* open the `tutorials.html` file in the `_includes` folder of the micro website
* to change the picture find the `img` tag and change the URL in the `img` tag with the URL of your picture
* to change the link of the tutorial find the `a` tag and change the URL
* to remove one of the tutorials comment out the entire `div` with class `column tutorials` 