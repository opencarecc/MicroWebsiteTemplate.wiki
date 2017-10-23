The comments section of the website is based on **Disqus**, _a blog comment hosting service for web sites and online communities._

![Disqus](https://github.com/opencarecc/MicroWebsiteTemplate/blob/wiki-assets/disqus.png?raw=true)

The Micro Website Template comes already with a Disqus forum, but any micro website needs to have **its own** Disqus forum.

To add a Disqus forum to your website please do the following:
* create a new Disqus forum on [https://disqus.com/](https://disqus.com/)
* jump to _Configure Disqus_ and copy the _Website Name_ **(please be sure it's lowercase and with no spaces)**
* now open the `disqus.html` file inside the `/_includes/` folder of the repository
* find the 
```
var disqus_shortname = 'microwebsitetemplate';
``` 
* change the `disqus_shortname` variable to your _Website Name_, as in
```
var disqus_shortname = 'yourwebsitename';
```