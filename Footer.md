## Customizer Settings

* __Display Footer Credits__ - Uncheck the box to hide the footer credits.
* __Credits Content__ - The content that should display in the credits area. The content can contain shorttags that allow you to add more complex functionality to the footer. The footer credits supports the same content (such as html) that can be used in blog posts.

## Footer Credits Shorttags

The tags are a phrase or symbol surrounded by brackets. They will get updated dynamically so, things like the year, will change without any work on your part.

* __(c)__ - the copyright symbol ©
* __(year)__ - the current year. Updates automatically
* __(|)__ - add a gap between items
* __(privacy)__ - a privacy policy link
* __(top)__ - a "back to top" link

## Custom Footer Styles

### Center Footer Content

To center the footer content you should add the following line into the _Additional CSS_ section of the customizer. This will center both the footer credits text, and the social links.

```
footer.site-footer { text-align: center; }
```