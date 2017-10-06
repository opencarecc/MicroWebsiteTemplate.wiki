Translating posts is as easy as translating pages.

If default language posts will live inside the `/_posts/` folder, translated posts will live inside the `/it/_posts`, where of course `/it/` is your translation folder and of course can be any language.

As per usual all the black magic happens in the frontmatter of the post
```
---
layout: post
lang: en
ref: first-post
title: "First post EN"
subtitle: "The first test post in english"
date: 2017-09-19
by: "Admin"
excerpt: "This is the excerpt for First Post EN"
image: "/assets/flyer.jpg"
categories: ["category1", "category2"]
---
```

Let's have a look at the most important tags in the frontmatter of the post:
* The tags `lang:` and `ref:` respectively define the language of the post and link to the post's translations, as it happens with pages
* The `excerpt:` tag contains a brief summary of the post, if present it will be displayed in the posts lists after the post title, otherwise the system will automagically display the first paragraph of the post
* The `image:` tag contains the URL to the post image, this image will be displayed at the top of the post and in the post preview in the posts list
* The `categories:` tag contains a comma separated list of the post categories, _**IMPORTANT: you cannot just enter a category in a post to create the category, please see this [page](https://github.com/opencarecc/MicroWebsiteTemplate/wiki/How-to-manage-posts-categories) on how to handle posts categories**_

## Post naming
**It's very important NOT to have two posts with the same file name, even if they are translations of the same post and are located in different directories**

For instance, if we have a post in the default language called
```
MicroWebsiteTemplate
|
├── _posts
       └── 2017-01-01-test-post.yml
```
The post's Italian translation should be named for instance
```
MicroWebsiteTemplate
|
├── _posts
       ├── it
            ├── _posts
                   └── 2017-01-01-test-post-it.yml
```
or
```
MicroWebsiteTemplate
|
├── _posts
       ├── it
            ├── _posts
                   └── 2017-01-01-primo-post.yml
```

If the translated post would instead be named
```
MicroWebsiteTemplate
|
├── _posts
       ├── it
            ├── _posts
                   └── 2017-01-01-test-post.yml
```
The builder would probably always display the default language post in place of the translated post(s).