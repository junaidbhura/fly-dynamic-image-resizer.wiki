## WP CLI to manage Fly Images

Use WP CLI to manage Fly Images! Here are a list of commands that are supported:

***

### delete-all

Deletes all cached Fly Images.

Usage: `wp fly-images delete-all`

***

### delete

Deletes cached Fly Images for specific images, based on IDs.

Usage: `wp fly-images delete 1,2,3`


***

### optimize [--all]

Please read [this page](https://github.com/junaidbhura/fly-dynamic-image-resizer/wiki/Optimization) for all information regarding image optimization.

Optimizes new fly images since the last time this command was run. This stores an option in the database called `fly_images_optimized_at` with a date and time when this command was last run. If it's the first time, it optimizes all the images. If it's not the first time, it looks for any new images that were created since the last time it was run, and only optimizes those images.

Optionally, you can ignore the `fly_images_optimized_at` and just optimize all images.

Usage 1: `wp fly-images optimize` <-- This optimizes all **new** Fly images since the last run

Usage 2: `wp fly-images optimize --all` <-- This optimizes all Fly images

