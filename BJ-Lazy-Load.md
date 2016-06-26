## Welcome to the bj-lazy-load wiki!

Lazy loading for images and iframes makes your site load faster and saves bandwidth. Uses no external JS libraries and degrades gracefully for non-js

### Installation

1. Download and unzip plugin
1. Upload the 'bj-lazy-load' folder to the '/wp-content/plugins/' directory,
1. Activate the plugin through the 'Plugins' menu in WordPress.

### Looking for one of the following?
* [General usage of the BJ Lazy load repository](https://github.com/bjornjohansen/bj-lazy-load/blob/master/readme.txt)
* [Whoa, this plugin is using JavaScript. What about visitors without JS?](https://wordpress.org/plugins/bj-lazy-load/faq/)
* [I'm using a CDN. Will this plugin interfere?](https://wordpress.org/plugins/bj-lazy-load/faq/)
* [How can I verify that the plugin is working?](https://wordpress.org/plugins/bj-lazy-load/faq/)
* Disable lazy loading for particular page / post

### Optional usage
If you have images output in custom templates or want to lazy load other images in your theme, you may pass the HTML through a filter:
`<?php
$img_html = '<img src="myimage.jpg" alt="">';
$img_html = apply_filters( 'bj_lazy_load_html', $img_html );
echo $img_html;
?>`

_Note for developers: The filter has a priority of 10._

### Support
This is a developer's portal for BJ Lazy Load and should not be used for support. Please visit the [support forums](https://wordpress.org/support/plugin/bj-lazy-load).

### Reporting bugs
If you find an issue, [let us know here](https://github.com/bjornjohansen/bj-lazy-load/issues/new)!

> You can send us a [Pull Request](https://github.com/bjornjohansen/bj-lazy-load/compare) with your bug fixes and/or new features.