Jarvis has a number of actions and filters to make it easier to customize the theme through plugins and child themes.

## Filters

To make it easier to edit Jarvis settings a number of filters have been added. These can be manipulated in child themes or plugins to change how the theme works.

### jarvis_comments_avatar_size

This filter allows you to change the size of avatars in the comments. The default value is _80_.

```
function my_avatar_size( $size ) {
	// Set the avatar size to 120 pixels.
	return 120;
}
add_filter( 'jarvis_comments_avatar_size', 'my_avatar_size' );
```

### jarvis_custom_header

This filter allows you to edit all of the default header settings. The default values are:

```
array(
	'default-text-color' => '000000',
	'random-default' => false,
	'width' => 1600,
	'height' => 900,
	'header-text' => false,
	'uploads' => true,
	'wp-head-callback' => '__return_false',
)
```

You can see the a full list of the available settings, and what they do on the custom header docs.
* [Theme Handbook](https://developer.wordpress.org/themes/functionality/custom-headers/)
* [Function reference](https://developer.wordpress.org/reference/functions/add_theme_support/#custom-header)

### jarvis_fonts

The fonts filter allows you to filter the list of available fonts that can be selected in the customizer.

The fonts are in the format: `'slug' => [ 'Name', 'font, stack']`

The font stack is a list of fonts, with the highest priority font on the left, and then fallbacks fonts that get less desirable as we move to the left.

The first three fonts in the stack are defined as so:

```
'arial' => [ 'Arial', 'Arial, Helvetica Neue, Helvetica, sans-serif' ],
'arial-black' => [ 'Arial Black', 'Arial Black, Arial Bold, Gadget, sans-serif' ],
'arial-narrow' => [ 'Arial Narrow', 'Arial Narrow, Arial, sans-serif' ],
```

The filter passes in the array of fonts. You can then add additional font stacks, modify, or delete existing fonts.

If you paired this with an action linked to the `wp_head` then you could potentially list Google fonts, and enqueue the required Google font embeds. However, since this theme is designed to be fast and private, this is intentionally left out. You can read more on the [fonts page](https://github.com/BinaryMoon/jarvis/wiki/Fonts).

### jarvis_social_links_icons

For the social icon menu Jarvis loads a list of social networks and their respective svg files. This list can be filtered with the `jarvis_social_links_icons` filter.

### jarvis_custom_background

This filter allows you to edit the custom background settings. The default parameters are:

```
array(
	'default-color' => 'eedd33',
)
```

By default the theme only sets the background colour, however there are many more parameters available.

* [Theme Handbook](https://developer.wordpress.org/themes/functionality/custom-backgrounds/)
* [Function Reference](https://developer.wordpress.org/reference/functions/add_theme_support/#custom-background)

## jarvis_post_formats_args

Jarvis supports a number of custom post formats. If you want to change or remove these then you can use the `jarvis_post_formats_args` filter.

The default parameters are:

```
array(
	'quote',
	'video',
	'image',
	'gallery',
	'audio',
)
```

Jarvis does not support asides, and links, but you could add support for these with a child theme relatively easily should you want to.

```
function my_post_formats( $formats ) {
	// Add the aside post format.
	$formats[] = 'aside';
	return $formats;
}
add_filter( 'jarvis_post_formats_args', 'my_post_formats' );
```

For more info:

* [Post Formats](https://wordpress.org/support/article/post-formats/)
* [Function Reference](https://developer.wordpress.org/reference/functions/add_theme_support/#post-formats)

### jarvis_custom_logo_args

You can filter the logo parameters. This allows you to change the default dimensions of the logo image, and other settings. The default parameters are:

```
array(
	'height' => 500,
	'width' => 500,
	'flex-height' => true,
	'flex-width' => true,
)
```

For more information you can check out the docs:

* [Theme Handbook](https://developer.wordpress.org/themes/functionality/custom-logo/)
* [Function Reference](https://developer.wordpress.org/reference/functions/add_theme_support/#custom-logo)

## Actions