The `site` variable, which is available throughout all templates behaves quite similar to posts and taxonomies in terms of data mapping and dictionaries, while simultaneously providing some essential templating functions.

The variable is an instance of the `Rila\Site` singleton class. This means that there can only be one website to work with.

## Accessible values
Unlike the other data types, a website does not have a native object (like `WP_Post`, `WP_Term` and etc). Instead it has only options, but some of them are accessed in a specific way.

### `bloginfo()` replacement
Any property of the website, which can be retrieved through the `get_bloginfo()` function is a simple property of the `site` object. You can see some examples below:

```
{{ site.url }}
{{ site.name }}
{{ site.description }}
```

All of those properties are using `get_bloginfo()` internally, which means that their values will be processed and filtered natively by WordPress.

### Options
All of the options (including custom ones) are now properties of the `site` object too. You can replace `get_option( 'property' )` calls with simple `site.property` ones.

## Data mapping and translations
Just like the other object types in the framework, the site object allows internal mapping and translations.

As an example the `home` property of the website is pointing to `page_on_front`, which is also the option that saves the ID of the page that is used as a homepage.

`blog` is pointing to the page, which is used for displaying your latest blog posts. Since we have the ID of a post stored there, that value is automatically mapped to a `Post_Type` object.

Here is a small example for this:

```twig
<p>Do you want to see our latest posts? You can visit the <a href="{{ site.blog.url }}">{{ site.blog.title }}</a> page.
```

## Adding data to the `site` object.
As mentioned, unlike taxonomies and posts, the `Site` class only has one instance. This means that the instance cannot be overwritten in your theme.

Instead, we're proving the `rila.setup_site` hook, where you can manipulate the object however you need to.

```php
add_action( 'rila.setup_site', 'theme_setup_rila_site' );
function theme_setup_rila_site( $site ) {
	$site->translate(array(
		/* ... */
	));

	$site->map(array(
		/* ... */
	));
}
```

Here you can use all methods, described in [Data mapping & Dictionaries](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Data-mapping-and-dictionaries).

### Adding custom properties
In the example above you can only see the `translate()` and `map()` calls. However, if you need to, you can also define custom properties here or overwrite default ones:

```php
add_action( 'rila.setup_site', 'theme_setup_rila_site' );
function theme_setup_rila_site( $site ) {
    $site->name = 'The prettiest site in the world!';
}
```

Afterwards you can simply use those values in your template:

```twig
{{ site.name }}
```

## Uploads
If you need the directory of your uploads folder or it's URL, you can use the following properties:

```twig
{{ site.uploads_url }}
{{ site.uploads_dir }}
```

## Menus
To render menus, you must use the `menu` function of the `site` object. The function receives a single, string argument, which should be the `theme-location` argument for `wp_nav_menu`:

```twig
{{ site.menu( 'main-menu' ) }}
```

However, you can also pass some simple arguments. This works in the same way as an URL. Example:

```twig
{{ site.menu( 'main-menu?container=&menu_class=main-menu' ) }}
```

## Actions
You can proxy `do_action` calls without parameters through the `action` method of the `site` object:

```twig
{{ site.action( 'woocommerce_before_shop_loop_item' ) }}
```
## Conditional tags
You can use conditional tags (like `is_home()`, `is_category()` and etc.) through the `is` function of the site object.

You can read about the conditional tags at [the codex](https://codex.wordpress.org/Conditional_Tags) to see which conditional tags are available.

Examples:

```twig
{% if site.is( 'front_page' ) %}
	<p>We're on the home page of the website!</p>
{% endif %}

{% if site.is( 'category', 1 ) %}
	<p>We're viewing the Uncategorized category!</p>
{% endif %}

{% if site.is( 'page_template', 'template-contact.php' ) %}
	<p>This is the contact page!</p>
{% endif %}
```

## Generic functions
There are a few generic functions, which work as properties of the `site` object. You can see them in the `base.twig` file at [Templating Structure](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Templating-Structure) article.

***
__Next article:__ [Users](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Users)