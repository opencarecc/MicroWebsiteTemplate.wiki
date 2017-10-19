The home page of the micro website has been designed to fit a grid where many content blocks can be arranged in a variety of ways, shown or hid based on project's needs.
 
![homepage](https://github.com/opencarecc/MicroWebsiteTemplate/blob/wiki-assets/homepage.png?raw=true)

## Grid blocks arrangement
To change the arrangement of the grid blocks please do the following:
* open the `index.html` file in the root folder of the micro website
* if you want to remove a block, delete the `include` tag you want to hide, example: `<!-- {% include news.html %} -->`
  * note that if there is only one `include` tag inside a `div` then you should delete the entire `div`, please don't leave divs empty, like for instance
```
<div class="row">
</div>
```
* if you want to move a block, cut the `include` tag you want to move and paste it to a different order in the same `div` or to a different or new `div`
  * note that all divs must have the `row` class, as in `<div class="row">`
  * also note that you can add the `no-border` class if you want the `div` to NOT show the bottom border, as in `<div class="row no-border">`

**IMPORTANT INFO**
The rows of the grid are implemented in such a way so that the content will always try to fit the maximum width, so we suggest:
* to maintain a good visual layout please always allow two (and max two) `include` tags in each `div` _(with the exception of the `{% include tutorials.html %}`, `{% include news.html %}`, `{% include topics.html %}`  that will need to be the only tag in a `div`)_
* if you want to remove a whole line of the grid please delete the entire `div` you want to hide, _for instance if you want to remove the first row please delete all of the following:_ 
```
<div class="row">
  {% include slick_slider.html %}
  {% include release_notes.html %}
</div>
```

Available grid blocks are<br>
`{% include slick_slider.html %}`, an image slider<br>
`{% include video.html %}`, a video embed<br>
`{% include release_notes.html %}`, a text block to highlight current project release features<br>
`{% include tutorials.html %}`, a block of columns with pics and text that link to tutorials<br>
`{% include news.html %}, a block featuring the pic, title, subtitle and link to the latest three blog posts`<br>
`{% include contribute.html %}`, a text block with instructions on how to contribute to the project<br>
`{% include license.html %}`, a text block with info about the open source license<br>
`{% include credits.html %}`, a text block with info about the maintainers of the project and how to reach them<br>

## Add or edit content of the blocks
All of the content of the blocks can be found in the `lang.yml` file, inside the `/_data/` folder, inside the respective language folders, `/en/` `/it/` etc...

For details about how to edit or add the content please refer to the following page: [How to translate text that is not page or post content](https://github.com/opencarecc/MicroWebsiteTemplate/wiki/How-to-translate-text-that-is-not-page-or-post-content/)

_IMPORTANT: all the content of the blocks can be translated to another language, please don't forget to translate it if you are supporting more laguages_

### Change slider pictures

### Add video

### Change tutorials section pictures and links
