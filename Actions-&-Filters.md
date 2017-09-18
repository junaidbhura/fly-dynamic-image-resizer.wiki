## Actions

### fly_image_created

Triggered when a fly image is created for an image. This plugin uses this action to [optimize](https://github.com/junaidbhura/fly-dynamic-image-resizer/wiki/Optimization) the image.

Usage:
```php
/**
* New Fly Image created.
*
* @param int    $attachment_id
* @param string $fly_file_path
*/
function my_fly_image_created( $attachment_id, $fly_file_path ) {
	// Do something
}
add_action( 'fly_image_created', 'my_fly_image_created', 20, 2 );
```

## Filters

### fly_dir_path

Allows changing the folder in which all the cached images are stored.

Usage:
```php
/**
 * Update Fly Images directory.
 *
 * @param string  $path
 * @return string
 */
function my_fly_dir_path( $path = '' ) {
	return '/var/www/new-directory';
}
add_filter( 'fly_dir_path', 'my_fly_dir_path' );
```

***

### fly_images_user_capability

Set the capability for a user to delete cached images from the WP Admin. This is `manage_options` by default.

Usage:
```php
/**
 * Update Fly Images user capability.
 *
 * @param string  $capability
 * @return string
 */
function my_fly_images_user_capability( $capability = '' ) {
	return 'update_plugins';
}
add_filter( 'fly_images_user_capability', 'my_fly_images_user_capability' );
```

***

### fly_get_attachment_image_attributes

Use this filter to dynamically update the attributes of an image based on it's object and size.

Usage:
```php
/**
 * Update Fly Images attributes.
 *
 * @param array  $attr
 * @param object $attachment
 * @param mixed  $size
 * @return array
 */
function my_fly_get_attachment_image_attributes( $attr, $attachment, $size ) {
	$attr['alt'] = 'Alt text';
	return return $attr;
}
add_filter( 'fly_get_attachment_image_attributes', 'my_fly_get_attachment_image_attributes', 10, 3 );
```

***

### fly_optimize_new_images

Whether or not new fly images are _automatically_ optimized when they are created. This **does not** affect images that are already created. This is `false` by default. You might not want to enable this if your server is slow.

More information: [https://github.com/junaidbhura/fly-dynamic-image-resizer/wiki/Optimization](https://github.com/junaidbhura/fly-dynamic-image-resizer/wiki/Optimization)

Usage:
```php
add_filter( 'fly_optimize_new_images', '__return_true' );
```

***

### fly_optimize_new_images_logged_in

Whether or not new fly images are _automatically_ optimized when they are created only when a **logged in user** views it for the first time. This **does not** affect images that are already created. This is `false` by default. You might not want to enable this if your server is slow.

More information: [https://github.com/junaidbhura/fly-dynamic-image-resizer/wiki/Optimization](https://github.com/junaidbhura/fly-dynamic-image-resizer/wiki/Optimization)

Usage:
```php
add_filter( 'fly_optimize_new_images_logged_in', '__return_true' );
```