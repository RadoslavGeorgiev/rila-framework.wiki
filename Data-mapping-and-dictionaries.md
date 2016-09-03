The Rila Framework relies heavily on the concept of data mapping and dictionaries. Both of those are supported throughout most classes, but mainly derived from the abstract `Item` class.

Before we jump into object-specific classes, it would be good to get to know how mapping and dictionaries work.

__In this article:__

1. [Dictionaries](#dictionaries)
2. [Data mapping](#data-mapping)
3. [Mapping formats](#mapping-formats)
4. [Mapping shortcuts](#mapping-shortcuts)
5. [Nested values](#nested-values)
6. [Custom Methods](#custom-methods)

***

Posts, terms, users, comments, and the site class are all based on three sets of values in the following priority:

1. Custom functions (ex. a `content` function)
2. Generic object values (like the `post_title` property of a `WP_Post` object)
3. Meta values (additional data, stored in the `*_meta` post table.)

All of those values are accessible as simple properties of the object, ex. you can use both `post.post_title` and `post.custom_field` equally. Meta values have higher priority, as they are generally custom and if the name of the field is the same, it's probably on purpose.

This makes all of the the following examples valid:

```twig
{{ site.title }}
{{ site.url }}
{{ post.title }}
{{ post.url }}
{{ category.title }}
{{ category.url }}
{{ category.custom_field }}
```

`title` is always a translated property, `url` is always a function and `custom_field` is just a meta value.

## Dictionaries
Most objects, like `WP_Post` and `WP_Term` have specifically named properties like `post_title` and `comment_user_ID`, which are meaningful, but not template-friendly (too long and specific), nor consistent (post_title vs name).

That's where the Rila Framework introduces the Dictionary mechanism. It allows you to translate an external property like `title` to the internal `post_title` property. It works in the following way:

```php
$this->translate(array(
    'title' => 'post_title'
));
```

This code can be executed in the `initialize` method of most object types (see the "[Extending the framework](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Extending-the-framework)" article), which means that you can translate fields only for a certain post type, taxonomy and etc.

For the website object, this happens on the `rila.setup_site` hook.

## Data mapping
This is the coolest feature of the framework.

You can instruct an object, that a specific value should be mapped to a specific function/filter/object. Like the translations, maps are generally set up in the `initialize` method. Here is an example that mixes up some code from the core with some custom fields:

```php
$this->map(array(
   'post_date'                     => 'date',
   'post_title'                    => 'filter:the_title',
   'post_parent'                   => 'post',
   'post_content'                  => 'filter:the_content',
   'event_start'                   => 'date',
   'event_end'                     => 'date',
   'content_blocks.gallery.images' => 'image[]'
));
```

Again, please notice that there is no differentiation between object fields (like the `post_title` field) and meta fields.

### Formats
As you see above, there are numerous mapping types. This gives you the flexibility to use functions, filters, objects, static methods and etc. to map data.

The following formats are supported: 

1. `SHORTCUT`: See the shortcuts below
2. `filter:FILTER_NAME`: Allows a certain filter to be automatically executed. Only filters with single parameters are supported.
3. `CLASS_NAME`: Creates a new instance of the class, assuming that it's constructor needs a single parameter.
4. `CLASS_NAME::METHOD_NAME`: Calls a static method of a class. This can be used to determine the type of returned object before creating it.
5. Arrays: To convert a value to an array of items from a specific type, just add [] at the end, for example `image[]`.

The words in caps are placeholders.

### Shortcuts
The following shortcuts are available:

| Shortcut | Target                             | Purpose                         |
| -------- | ---------------------------------- | ------------------------------- |
| file     | Rila\File::factory       | Handles files                   |
| image    | Rila\Image::factory      | Handles attached images         |
| date     | Rila\Date::factory       | Handles date and time           |
| post     | Rila\Post_Type::factory  | Handles any post type           |
| user     | Rila\User::factory       | Handles users                   |
| comment  | Rila\Comment::factory    | Handles comments                |
| query    | Rila\Query               | Wraps WP_Query for seamless loops. |
| posts    | Rila\Collection\Posts    | An alternative of get_posts()   |
| terms    | Rila\Collection\Terms    | An alternative of get_terms()   |
| embed    | Rila\Embed               | Handles embeds by URL           |
| builder  | Rila\Builder             | Content builders/content blocks |
| files    | Rila\Collection\Files    | Contains multiple attachments   |
| images   | Rila\Collection\Images   | Contains multiple images        |
| users    | Rila\Collection\Users    | Holds multiple users            |
| comments | Rila\Collection\Comments | Holds multiple comments         |

### Data type examples

```php
$this->map(array(
    'event_date'       => 'date',                            # Shortcut
    'post_title'       => 'filter:the_title',                # Filter
    'post_parent'      => 'Rila\\Page',            # Class name
    'next_item'        => 'Rila\\Post::factory',   # Class method
    'images'           => 'image[]',                         # Array & shortcut
    'related_articles' => 'Rila\\Post::factory[]', # Array & class method
    'related_articles' => 'posts',                           # Simple shortcut
));
```

### Nested values
The dot notation within the keys of mapped values allows them to live within arrays. There are two options for this:

1. Normal values, like `people.name`. This addresses the values within linear arrays, like ACF repeaters. Those values are expected to have an even number of particles.
2. Flexible content fields' values, like `content_blocks.text.name`. This can be translated as "Map the `name` field within the `content_blocks` array, but only when the type of block is `text`". This checks if the `__type` variable is equal to `text`.

You can see an example of the second option in the mapping above.

### On-demand usage
Data mapping is only applied when a value is requested. This means that even if you map `post_parent` to a `Post` object, that object will not be created until the moment when it's actually requested.

This also applies to nested arrays, like content blocks and etc. A value wouldn't be processed until it's actually needed, which is a major performance optimization factor.

## Mapping and translating
When you need to both translate a field (have `parent` target `post_parent`) and map the value (to a `Page` object for example), you should not translate the shortcut, but the internal value.

```php
$this->translate(array(
    'parent' => 'post_parent'
));

$this->map(array(
    'parent'      => 'post' // Wrong
    'post_parent' => 'post' // Correct
));
```

## Usage
As you see above, most examples so far are using the `$this` object. That's because most of the mapping and translating is happening within the objects like Post_Type, Taxonomy and etc.

To do this within your theme, you need to extend the appropriate core object. Here is how it works:

__Post Types__

```php
class Post extends Post_Type {
	function initialize() {
	    parent::initialize();

        $this->translate(array( /* ... */ ));

	    $this->map(array(
	        'featured_media' => 'embed',
	        'content_blocks' => 'builder',
	    ));
	}
}
```

__Taxonomies__

```php
class Category extends Taxnomy {
	function initialize() {
	    parent::initialize();

        $this->translate(array( /* ... */ ));

	    $this->map(array(
	        'featured_media' => 'embed',
	        'content_blocks' => 'builder',
	    ));
	}
}
```

To see more about extending types, please see the "[Extending the framework](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Extending-the-framework)" article.

## Custom methods
Sometimes a property is not as straight-forward as just mapping it to an object.

In those cases, you can define a custom function within the class and in the sake of consistency, it will be available as a simple property, unless it needs some arguments.

Example:

```php

class Post extends Post_Type {
	function related( $number = 5 ) {
		$categories = get_the_category( $this->item->ID );

		if( ! $categories || empty( $categories ) ) {
			return array();
		}

		$ids = wp_list_pluck( $categories, 'term_id' );

		return rila_query(array(
			'posts_per_page' => $number,
			'post__not_in'   => $this->item->ID,
			'tax_query'      => array(
				array(
					'taxonomy' => 'category',
					'field'    => 'id',
					'terms'    => $ids
				)
			)
		));
	}
}
```

Considering that the method accepts a default argument, both things below will work:

```twig
{% for article in post.related %}
{% for article in post.related( 10 ) %}
```

***

__Next article:__ [Posts and Post Types](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Posts-and-Post-Types)