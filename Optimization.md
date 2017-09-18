## Image optimization in this plugin

This plugin **does not** come with image optimization out of the box. It requires some setup in order to get it working correctly.

***

### Basic setup

By default, this plugin supports the following utilities for image optimization:

1. PNG: [https://pngquant.org](https://pngquant.org)
1. JPG: [https://github.com/tjko/jpegoptim](https://github.com/tjko/jpegoptim)
1. GIF: [https://www.lcdf.org/gifsicle](https://www.lcdf.org/gifsicle)

**You need to install the above utilities on your server in order for image optimization to work.**

***

### Overriding settings

Image optimization commands in this plugin for different file types are in the form of an array:

```php
array(
	'png' => '/usr/local/bin/pngquant --speed 1 --ext=.png --force',
	'jpg' => '/usr/local/bin/jpegoptim --strip-all --all-progressive --max=80',
	'gif' => '/usr/local/bin/gifsicle -b -O2',
);
```

If you want to override these settings for any of the following reasons:

1. The installation path of the utilities are different from the above
1. You want to change the settings for the utilities
1. You want to use different utilities for the file types above

You can use the following filter:

```php
/**
 * Update Fly Images optimization commands.
 *
 * @param string  $path
 * @return string
 */
function my_fly_images_optimize_commands( $commands ) {
	$commands['jpg'] = '/somewhere/else/jpegoptim --strip-all --all-progressive --max=90';
	return $commands;
}
add_filter( 'fly_images_optimize_commands', 'my_fly_images_optimize_commands' );
```

***

### Automatic optimization or WP CLI

Depending on your server, you can take a call on whether or not to automatically optimize new Fly images using [this filter](https://github.com/junaidbhura/fly-dynamic-image-resizer/wiki/Actions-&-Filters#fly_optimize_new_images).

Alternatively, you can use [this WP CLI command](https://github.com/junaidbhura/fly-dynamic-image-resizer/wiki/WP-CLI#optimize---all) in a cron job to automatically optimize images periodically.