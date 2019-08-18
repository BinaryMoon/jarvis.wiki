## Customizer Settings

* __Credits Content__ - The content that should display in the credits area. The content can contain shorttags that allow you to add more complex functionality to the footer. The footer credits supports the same content (such as html) that can be used in blog posts. Leave the box empty to hide the credits content entirely.

## Footer Credits Shorttags

The tags are a phrase or symbol surrounded by brackets. They will get updated dynamically so, things like the year, will change without any work on your part.

* __(c)__ - the copyright symbol ©
* __(year)__ - the current year. Updates automatically
* __(|)__ - add a gap between items
* __(privacy)__ - a privacy policy link
* __(feed)__ - a link to the site RSS Feed
* __(top)__ - a "back to top" link
* __(ptd)__ - the Pro Theme Design credit

## Custom Footer Styles

### Center Footer Content

To center the footer content you should add the following line into the _Additional CSS_ section of the customizer. This will center both the footer credits text, and the social links.

```
footer.site-footer { text-align: center; }
```

### Left and Right aligned footer content

To have content that is both left, and right, aligned; you can add some custom html, that makes use of the `alignleft` and `alignright` classes, to the credits content box. For example if you wanted copyright information on the left, and a back to top link on the right you could use the following html.

```
<div class="alignleft">(privacy)(|)(ptd)</div>
<div class="alignright">(top)</div>
```