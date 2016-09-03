Here you can see an example of how to handle a shortcode when using the framework.

Considering that shortcodes are quite basic, there is nothing additional that the framework does to handle them, so the code below is an example rather than functionality.

## Shortcode

```php
add_shortcode( 'related', 'dw_related_shortcode' );
function dw_related_shortcode( $atts, $content = null ) {
	if( ! isset( $atts[ 'post' ] ) ) {
		return 'Please provide a post identifier by using the "post" property of this shortcode.';
	}

	try {
		$post = rila_post( $atts[ 'post' ] );	
	} catch( Exception $e ) {
		return 'The provided post could not be loaded.';
	}	
	
	return rila_view( 'related-shortcode', array(
		'post' => $post
	));
}
```

As you can see above, we're pretty much doing three things:

1. Registering the shortcode function and adding the shortcode itself.
2. Checking if the given post is a valid one.
3. Preparing the needed view for the shortcode.

The first two points are either very simple or case specific, so we will focus on the last point.

## Returning a view
When you have loaded all needed data for the shortcode, you need to simply return a view, which will be converted to a string by WordPress later.

For this view, you can use the `rila_view` function as you normally would in a different context. Here you can select the needed template(s) and add the needed data.

---

__Next article:__ [Performance](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Performance)