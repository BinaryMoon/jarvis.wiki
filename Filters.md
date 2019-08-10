Jarvis has a number of actions and filters to make it easier to customize the theme through plugins and child themes.

## Filters

To make it easier to edit Jarvis settings a number of filters have been added. These can be manipulated in child themes or plugins to change how the theme works.

### jarvis_comments_avatar_size

This filter allows you to change the size of avatars in the comments. The default value is _80_.

```
function my_avatar_size( $size ) {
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

## Actions