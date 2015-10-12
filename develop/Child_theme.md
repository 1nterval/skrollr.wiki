# Child theme

If you want to modify parts of this theme, you are encouraged to create a child
theme instead of modifying the original theme directly. Modifications in your 
child theme will not be overridden when this theme will be updated.

Read the [Codex page about Child Themes](https://codex.wordpress.org/Child_Themes) 
to learn more.

## Create the theme
Only the `style.css` file is needed to create the child theme : parent theme 
assets will be enqueued automatically.

## Override features
All theme features are encapsulated in a PHP object that can be easily manipulated
by child theme author (see [this post](http://hardcorewp.com/2012/enabling-action-and-filter-hook-removal-from-class-based-wordpress-plugins) 
for technical background). 

If you want to remove or override a feature, you just have to unregister the hooks 
registered by this feature. Here is an example for the Content Colors :

```php
// put this code in child theme functions.php file
add_action('after_setup_theme', 'skrollr_child_remove_features', 5);
function skrollr_child_remove_features(){
	$colors = Skrollr_Customize_Content_Colors::get_instance();
	remove_action( 'customize_register', array( $colors, 'register_settings' ) );
	remove_action( 'wp_head', array( $colors, 'render' ) );
	remove_action( 'customize_preview_init', array( $colors, 'live_preview' ) );
	remove_action( 'wp_ajax_content-colors', array( $colors, 'ajax_render' ) );
}
```



