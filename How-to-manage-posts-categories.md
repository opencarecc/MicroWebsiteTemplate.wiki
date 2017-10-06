Jekyll does not support posts categories natively, so the following is a _hack_ to create posts categories, (and unfortunately it's not very intuitive how to create and manage these categories...)

First off there needs to be a `/categories/` folder in the root of the website and in all of the translation folders (for instance `/it/categories/`).

The `/categories/` folder contains at least one html file that represents the category archive. The category displayed under the post title will basically just act as a link to this file.

## Create a category
To create a category, you need to create a new file in the `/categories/` folder
```
MicroWebsiteTemplate
|
├── categories
         └── category1.html
```
And add a frontmatter like the following
```
---
layout: category
title: Archive
category: category1
permalink: /category/category1
lang: en
ref: category1
---
```
where:
* the `layout:` tag must always be `category`
* the `title:` tag contains the page title of the category archive page
* the `category:` tag must contain the name of the category
* the `permalink:` tag must contain the path to the file, _**please keep the format `/category/category-name-here`**_
* the `lang:` and `ref:` tags respectively define the language of the category and the link to the category's translation (yes you can translate the category!)

## Translate a category
When you have created a category it will be important to create its own translation.

To do that you will create an html file in the `/categories/` folder of the language directory, `/it/categories` for instance, and name it differently than the default language category file, exactly as you had to do with posts:
```
MicroWebsiteTemplate
|
├── it
     ├── categories
              └── categoria1.html
```

The frontmatter of this file will look as follow
```
---
layout: category
title: Archivio
category: categoria1
permalink: it/category/categoria1
lang: it
ref: category1
---
```
where:
* the `title:` tag contains the translation for the page title of the category archive page
* the `category:` tag contains the translation for the category name
* the `permalink:` tag contains the path to the file, _**IMPORTANT keep the format `language-folder-here/category/category-name-here`**_
* the `lang:` and `ref:` tags respectively define the language of the category and the link to the default language category

## Add your category to the post
Only at this point it will be possible to add the category to the post's frontmatter.