You can extend the framework by:

1. [Extending the core classes](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Extending-the-framework/#extending-the-core-classes)
2. [Adding additional data types](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Extending-the-framework/#adding-additional-data-types)
3. [Modifying the global context](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Extending-the-framework/#modifying-the-global-context)
4. [Adding functions and filters to Twig](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Extending-the-framework/#adding-functions-and-filters-to-twig)

## Extending the core classes
You can extend most core classes like posts, pages, users, comments and more. However, you need to use the appropriate filter in order to actually let the framework use your class. Here is a list of those filters:

| Object  | Original Class            | Filter             |
|---------|---------------------------|--------------------|
| [Post](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Posts-and-Post-Types#property-overloading-additional-mapping-and-dictionaries)    | Rila\\Post_Type | rila.post_class    |
| [Term](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Terms-and-Taxonomies#property-overloading-additional-mapping-and-dictionaries)    | Rila\\Taxonomy  | rila.term_class    |
| [User](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Users#property-overloading-additional-mapping-and-dictionaries)    | Rila\\User      | rila.user_class    |
| [Comment](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Comments#property-overloading-additional-mapping-and-dictionaries) | Rila\\Comment   | rila.comment_class |

All of the filters listed above receive two arguments:

1. The class that is going to be used unless modified.
2. The object which is going to be wrapped, like a `WP_Post`, `WP_Term` and etc.

Based on the object, you can do various modifications. For example, you can use a custom class for pages. However, you can combine multiple rules into the same filter:

```php
add_filter( 'rila.post_class', 'my_theme_post_class', 10, 2 );
function my_theme_post_class( $class_name, $post ) {
    if( 'page' == $post->post_type ) {
        # Do a simple post-type check for pages
        $class_name = 'My_Theme_Page';

        # Use a specific class for a specific template
        $template = get_post_meta( $post->ID, '_wp_page_template', true );
        if( 'page-company.php' == $template ) {
            $class_name = 'My_Theme_Company_Page';
        }
    }

    return $class_name;
}
```

In the example above, we're forcing the framework to use the `My_Theme_Company_Page` class if the post is a page, which uses `page-company.php` as its template or `My_Theme_Page` for normal pages.

You can learn how to extend those classes by clicking the link in the table. __Please note__ that we strongly recomment using an autoloader for your classes. If you don't use one, you will force a lot of the files from the framework to be loaded all of the time, which will hurt the performance of your website.

## Adding additional data types
The framework already contains classes for images, dates and embeds. If you need to add a type on your own, you can do it here, you need to use the class filter above to include the custom class that you have and you will also need the `rila.shortcuts` filter in order to allow easier usage of your class.

```php
/**
 * Please note that the class should not be declared all of the time, just when needed.
 * 
 * Please use the `rila.classes` hook to instruct the framework on where to find it.
 */
namespace MyTheme;
class MyDataType {
    protected $value;

    function __construct( $value ) {
        $this->value = $value;
    }

    function __toString() {
        # Process the value here and return it as a string

        return (string) $this->value;
    }
}

add_filter( 'rila.shortcuts', function( $shortcuts ) {
    $shortcuts[ 'keyword' ] = 'MyTheme\\MyDataType';

    return $shortcuts;
});
```

## Modifying the global context
When using a view, you've always got some defaults in the context. We call those the *global context*.

Those defaults include:

| Variable | Type        | Purpose                                                       |
|----------|-------------|---------------------------------------------------------------|
| site     | `Site`      | Gives you access to global site functions.                    |
| query    | `Query`     | Wraps the currently executed query and it's posts.            |
| post     | `Post_Type` | On non-404 pages, this contains the main post.                |
| request  | `Request`   | Gives you access to `$_GET` and `$_POST` variables.           |
| theme    | `Theme`     | Gives you access to theme properties, like directory and URL. |

If you want to add more data to the global context, you can use the `rila.defaults` filter. Please keep in mind that this filter will not be triggered until you create a view, which normally means that all core functions are already loaded and you can use them, like `is_front_page()` and etc.

```php
add_filter( 'rila.defaults', 'theme_modify_global_context' );
function theme_modify_global_context( $context ) {
    $context[ 'most_read_posts' ] = theme_get_most_read_posts();

    return $context;
}
```

If you want to, you can also modify the existing objects by using the `rila.defaults.[VAR_NAME]` __action__:

```php
add_action( 'rila.defaults.query', function( $query ){
    if( $prev = $query->pagination->prev ) {
        $prev->text = 'Previous page';
    }

    if( $next = $query->pagination->next ) {
        $next->text = 'Next page';
    }
});
```

## Adding functions and filters to Twig
The framework is using the Twig templating engine by creating a new `Twig_Environment`. That environment can be modified on the `twig.environment` hook:

```php
add_action( 'rila.twig.environment', 'theme_setup_twig_environment' );
function theme_setup_twig_environment( $environment ) {
    $environment->addFunction( 'svg', new Twig_Function_Function( 'my_function_name' ) );
}
```

You can read more about this in the [Extending Twig](http://twig.sensiolabs.org/doc/advanced.html) article on Twig's website.

***

__Next article:__ [Images](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Images)
