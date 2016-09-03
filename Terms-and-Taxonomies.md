Just like posts, pages and custom post types, the Rila Framework has dedicated functionality for taxonomies like categories, tags and etc. This functionality is contained within the `Rila\Taxonomy` class, which contains data mapping, dictionaries and automatic meta-data setup.

The class can be extended to fit the (custom) taxonomies within your projects.

## Creating a term object
Although `Taxonomy` can be instantiated, this should be only done by the framework. In your code, you should use one of the following ways:

1. The static `factory` method of the class, `Rila\Taxonomy::factory()`
2. The `rila_term` function, which is a shortcut to the factory method.

Unlike the similar functions, which are available for posts, here you __must__ provide an explicit term. This means that the only way to use those functions looks like this:

```php
$term = rila_term( get_category( 1 ) );
```

As you see, you need to actually fetch the term with the correct taxonomy function, be it `get_category`, `get_tag` or simply `get_term`. The reason for this is that because of WordPress's mechanisms, you always need to specify a taxonomy when fetching a term.

The reason you should use the `factory` method or the `rila_term` function is that they automatically check the term taxonomy and look for a custom class definition. If a custom class for the taxonomy is found, it's directly being used and you can actually use specific functionality, which is dedicated to that term only.

## Accessing term data and values
Just like the `Post` class, `Taxonomy` only provides a wrapper around the normal term.

This means that any property that belongs to `WP_Term` is also accessible as a property of the framework's class:

```php
$wp_term   = get_category( 1 );
$rila_term = rila_term( $wp_term );

# Yields true, as the property is the same
$wp_term->term_id == $term->id
```

However, term meta is also exposed here, along with __data mapping__ and __dictionaries__. This means that you can also access a meta value as a native property of the object:

```php
$rila_term->custom_field;
```

Some properties through, are mapped, which means that by accessing them, you receive a complete object. The `parent` property is a good example for this, because even though the normal property simply contains a number (id), with the framework it directly returns the parent object if any.

```php
if( $category->parent ) {
    echo 'Belongs to ' . $category->parent->name;
}
```

## Default shortcuts and mapping

As you see below, some default properties are already mapped. Here is a list of what's happening behind the scenes:

| Shortcut | Original Property | Mapping |
|----------|-------------------|---------|
| id       | term_id           | (none)  |
| title    | name              | (none)  |
| (none)   | parent            | Rila\Taxonomy::factory |

## Posts
When you need to access the posts that belong to a term, you can directly use the `posts` property. You can directly use the returned result as an array and loop the posts from it:

```twig
{% for post in category.posts %}
   {{ post.title }}
{% endfor %}
```

However, the `posts` property actually returns a new instance of `Rila\Query`, about which you can read more [here](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Queries-and-pagination).

Since that query is not initialized yet, meaning that it has not created an internal `WP_Query` and posts are not loaded, you can further modify the query:

```twig
{% for post in category.posts.post_type( 'event' ).paginate( 5 ) %}
   {{ post.title }}
{% endfor %}
```

## Property overloading, additional mapping and dictionaries
For both built-in taxonomies (like Category and Tag) and custom taxonomies, you should define your own classes in your theme. This way you can customize the framework and stick to it's idea of having separate models, views and controllers.

In order to do this, you need to extend the `Rila\Taxonomy` class. Here is a skeleton of the declaration for an `event-category` taxonomy:

```php
<?php
namespace My_Theme;
use Rila\Taxonomy;

class Event_Category extends Taxonomy {
	function initialize() {
		# It's important to initialize the parent first
		parent::initialize();

		$this->translate(array(
			/* .. */
		));

		$this->map(array(
			/* .. */
		));
	}
}
```

If you have defined `RILA_POST_TYPE_PREFIX`, it will be replaced within the taxonomy, so that the `dw-event-type` taxonomy will use the `Event_Category` class instead of `Dw_Event_Category`.

You can read the [Data mapping and dictionaries](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Data-mapping-and-dictionaries) article to see how to use the `translate` and `map` functions or see the examples in the [Posts and Post Types](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Posts-and-Post-Types#categories-example) article.

## String representation
When a term is used as a string, it will return a simple link to the term:

```twig
{{ category }}
```

will output

```html
<a href="https://www.example.com/category/uncategorized/">Uncategorized</a>
```

## URL
You can use the `url` property to get the actual link to the term, similarly to `get_term_link()`:

```twig
<a href="{{ term.url }}">{{ term.title }}</a>
```

You can already see how similar this is to [Posts and Post Types](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Posts-and-Post-Types#url) - we are using the same properties for all object types.

***

__Next article:__ [Site](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Site-object-and-options)