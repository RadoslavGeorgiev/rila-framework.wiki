In order to gain access to the functionality of the framework, you need to use the appropriate class wrappers for each possible type of data.

For posts, pages and custom post types the wrapper class that you need to use is [Rila\Post_Type](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/class-post-type.php). It extends the basic [Rila\Item](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/abstract-class-item.php) class, which means that posts can make use of data mapping, translations, automatic meta-data setup and more.

__In this article:__

1. [Creating a post object](#creating-a-post-object)
2. [Accessing post data and values](#accessing-post-data-and-values)
3. [Default shortcuts and mapping](#default-shortcuts-and-mapping)
4. [Terms and taxonomies](#terms-and-taxonomies)
5. [Property overloading, additional mapping and dictionaries](#property-overloading-additional-mapping-and-dictionaries)
6. [String representation](#string-representation)
7. [Date & time](#date--time)
8. [URL](#url)
9. [Excerpt](#excerpt)
10. [Comments](#comments)
11. [Registration of custom post types and fields](#registration-of-custom-post-types-and-fields)

## Creating a post object
You can create a new instance of a post by using the static method called [`factory`](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/class-post-type.php#L40) of the `Post_Type` class like this: `Rila\Post_Type::factory()`. You can also use the  `rila_post` function, which is a shortcut to the factory method.

A short example:

```php
$post = rila_post();
```

The reason why you would want to use the factory method is that it automatically checks the appropriate class for the particular post type and loads it, which is quite important throughout the framework.

Both the static method and the function receive a single, optional parameter `$post`. It can be one of the following:

1. __Empty__: In that case the framework will load the current post.
2. __Integer__: Integers will be treated as post IDs.
3. __WP_Post__: An existing post object can also be wrapped within the framework class. This will not generate any additional database queries.
4. An existing __Post_Type__: Sometimes you're not sure what you're receiving, but if it's an already created `Post_Type`, it will simply be returned.

## Accessing post data and values
In it's core, the `Post_Type` class is "simply" wrapping a WP_Post, which means that all of the original properties of the post are accessible in the same way:

```php
$original = get_post( 1 );
$wrapped  = rila_post( $original );

# Will yield true
$original->post_title == $wrapped->post_title
```

However, when we introduce __data mapping__ and __dictionaries__, things change a bit. Although you can still access the original property, you can and should use the shortcut for it.

For `post_title`, the shortcut is simply `title`:

```php
$original->post_title == $wrapped->title
```

Even though it looks the same, it's not guaranteed that the statement above will yield `true`. Because the wrapper class is automatically applying filters, the actual output of `->title` might be different than the original title.

## Default shortcuts and mapping
Here you can see which properties are available (through translation) and which are mapped:

| Shortcut | Original property | Mapping                                                                                   |
|----------|-------------------|-------------------------------------------------------------------------------------------|
| id       | ID                | (none)                                                                                    |
| title    | post_title        | `the_title` filter                                                                        |
| type     | post_type         | (none)                                                                                    |
| date     | post_date         | [Date](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Dates)                     |
| image    | _thumbnail_id     | [Image](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Images)                   |
| status   | post_status       | (none)                                                                                    |
| parent   | post_parent       | [Post_Type](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Posts-and-Post-Types) |
| template | _wp_page_template | (none)                                                                                    |
| author   | post_author       | [User](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Users)                     |
| user     | post_author       | [User](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Users)                     |

Please note, that mapping and dictionaries are independent, which means that no matter if you access `user` or `post_author`, you will always receive an `User` object.

We will take a look at a few examples to see why all of this is useful. Please keep in mind that even though the examples below are written using PHP, you can use `{{ post.property }}` within Twig and achieve the same result.

### Example 1: A simple shortcut to the title

Normal way:

```php
<?php echo apply_filters( 'the_title', $post->post_title ) ?>
```

Rila Framework:

```php
<?php echo $post->title ?>
```

As in previous examples, the simple `title` property does all that's needed.

### Example 2: Featured image

Normal way:

```php
<?php echo get_the_post_thumbnail( $post->ID ) ?>
```

Rila Framework:

```php
<?php echo $post->image ?>
```

Normally, the `_thumbnail_id` meta value holds an ID, but `post.image` is an actual `Image` object, which can be echoed or manipulated further. You can read more about this on the [Images](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Images) page.

### Example 3: Chaining and relationships

The normal way:

```php
$user  = get_user_by( 'id', $post->post_author );
$posts = get_posts( 'post_type=any&posts_per_page=5&author=' . $user->ID );

if( ! empty( $posts ) ) {
	echo '<h3>Posts from the author:</h3>';

	echo '<ul>';
	foreach( $posts as $p ) {
		echo '<a href="' . get_permalink( $p->ID ) . '">' . esc_html( $p->post_title ) '</a>';
	}
	echo '</ul>';
}
```

The Rila way:

```php
<?php if( $post->user->posts ): ?>
	<h3>Posts from the same author:</h3>

	<ul>
	<?php foreach( $post->user->posts->paginate( 5 ) as $p ): ?>
		<li><?php echo $p ?></li>
	<?php endforeach ?>
	</ul>
<?php endif; ?>
```

This example showcases how many of the relational properties are actual objects, which you can directly use and/or modify. In this case we're using the `user` property, which returns an actual [`Rila\User`](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Users) object.

Calling `posts` on the user object on the other hand, returns a new [`Rila\Query`](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Queries-and-pagination) object, which can be modified further.

## Terms and Taxonomies
The framework automatically loads all available taxonomies and allows you to directly use them with a post.

You get two properties for each taxonomy:

1. Original (singular) name, ex. `category` will return the first associated category, if any.
2. Plural name, ex. `categories` will return all associated terms.

Both of those properties return objects of the `Rila\Taxonomy` type. If there is a custom taxonomy class defined in your theme for that particular taxonomy, it will be used.

Alternatively, you can use the following properties for tags:

1. `post_tag`
2. `post_tags`

This works for custom taxonomies too. For both properties though, some string transformations are needed. Lets say that we have a custom taxonomy, which is called `dw-event-category`. it will go through the following steps:

1. The `RILA_POST_TYPE_PREFIX` constant is defined as `dw-` in our theme, so it will be directly removed. Those prefixes are good to use in order to isolate your post types and taxonomies in a separate name-space, but should not be needed in templates. So we're left with `event-category`.
2. Dashes become underscores. This means we'll be using `event_category` as our singular property.
3. For the plural property, if the name ends in an "y" character, it's replaced with "ies". Otherwise a "s" character is appended at the end of the name. So in our case, we can use `event_categories`.

Example:

```php
<!-- A singular term -->
<?php if( $post->category ): ?>
<p>Belongs to <a href="<?php echo $post->category->url ?>"><?php echo $post->category->title ?></a></p>
<?php else: ?>
<p>There is no category assigned to this post.</p>
<?php endif ?>

<!-- Multiple terms -->
<?php if( $post->categories ): ?>
	<ul>
		<?php foreach( $post->categories as $category ): ?>
		<li><?php echo $category ?></li>
		<?php endforeach ?>
	</ul>
<?php else: ?>
<p>There are no categories assigned to this post.</p>
<?php endif ?>
```

## Property overloading, additional mapping and dictionaries
For both built-in types (like Page and Post) and custom post types, you should define your own classes in your theme. This way you can customize the framework and stick to it's idea of having separate models, views and controllers.

In order to do this, you need to extend the `Rila\Post_Type` class. Here is a skeleton of the declaration for an `event` post type:

```php
<?php
namespace My_Theme;
use Rila\Post_Type;

class Event extends Post_Type {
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

You can read the [Data mapping and dictionaries](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Data-mapping-and-dictionaries) article to see how to use the `translate` and `map` functions.

### Categories example
If you are only using the `dw-events-category` taxonomy with an events post type, it wouldn't make sense to type `event.event_category` all of the time. Instead, you can add `category` and `categories` to the dictionary and point them to the `event_category` and `event_categories` in the following way (this goes into the class above):

```php
$this->translate(array(
	'category'   => 'event_category',
	'categories' => 'event_categories'
));
```

### Location example

If you need to, you can also define a custom method within the class. For the event post type, we can assume that we have separate fields for venue, city, post code and country. Still, in templates, you probably only need a nice, string representation of those, which concatenates them nicely. Here's how you can do it:

```php
class Event extends Post_Type {
	/* .. */

	public function location() {
		$partials = array(
			$this->venue,
			$this->city,
			$this->post_code,
			$this->country
		);

		# Remove the empty properties
		$partials = array_filter( $partials );

		# Combine them
		return implode( ', ', $partials );
	}
}
```

and within the templates you would only need

```twig
{{ event.location }}
```

## String representation
When a post is used as a string, it will return a simple link to the post:

```twig
{{ post }}
```

will output

```html
<a href="https://www.example.com/2016/07/sample-post/">Sample Post</a>
```

## Date & Time
The `date` property will return a [`Date`](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Dates) object, which can be manipulated furter, but by default it's format is set to the default `date_format` option.

You also have the `time` property, which will return the same object, but with the format in the `time_format` option.

__Example:__

```twig
Posted on {{ post.date }} at {{ post.time }}
```

will output something like

```html
Posted on July 26, 2016 at 9:32 am
```

## URL
You can use the `url` property to get the actual link to the post, similarly to `get_permalink()`:

```twig
<a href="{{ post.url }}">{{ post.title }}</a>
```

## Excerpt
Excerpts are handled by the `excerpt` property:

```twig
<h2><a href="{{ post.url }}">{{ post.title }}</a></h2>

{{ post.excerpt }}

<a href="{{ post.url }}" class="button">Read more</a>
```

## Comments
Using `post.comments` will return a [collection](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Collections) of [comments](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Comments). You can directly use them:

```twig
{% if post.comments %}
<h2>Comments</h2>

<ul>
	{% for comment in post.comments %}
	<li>
		{{ comment.text }}
		<h5>By <a href="{{ comment.user.url }}">{{ comment.user.name }}</a></h5>
	</li>
	{% endfor %}
</ul>
{% endif %}
```

## Registration of custom post types and fields
If you are already have extended the `Post_Type` class for your different post types, it can be very helpful and intuitive to move the functionality, which registers your post types and the custom fields associated with them to the file, which is already responsible for that post type anyway?

For this, the class has two helper methods: `register_post_type()` and `add_fields()`. The first one is a proxy to the normal `register_post_type` function and the second one automatically creates an `ACF_Group` and associates it with the current post type.

Example:

```php
<?php
class Event extends Post_Type {
	public static function register() {
		self::register_post_type();
	}

	public static function register_fields() {
		self::add_fields( 'Event Data', array(
			array(
				'name'  => 'event_start',
				'label' => 'Event Start',
				'type'  => 'date_picker'
			),
			array(
				'name'  => 'event_end',
				'label' => 'Event End',
				'type'  => 'date_picker'
			)
		));
	}
}
```

### Registration of custom post types
As you see above, we're simply calling `self::register_post_type()`. As most of the other functions within the plugin, this function is a simple wrapper for `register_post_type()`, which prepares most of the needed arguments.

By default, the function will use the caller class name and automatically generate all needed arguments for a public post type, including English labels. You can see those arguments in the [Post_Type](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/class-post-type.php#L344) definition. In short:

1. The lowercase version of the last part of the class name will be used as the slug. `Theme\Post_Type\Event` will simply be turned into `event`.
2. Labels are also based on the class name. Dashes and underscores will be replaced with spaces and then name of the class is used as a singular label and the plural is generated by either adding -s to the end of the last word, or replacing -y with -ies. `Partner_Company` will be turned to "Partner Company" and "Partner Companies".
3. The post type will support title, editor and thumbnail, while being a public post type with rewrite enabled.

You can overwrite any of the listed parameters by simply providing an array to `self::register_post_type()`. The function receives the same arguments as WordPress's `register_post_type`:

```php
self::register_post_type(array(
	'supports'  => array( 'title' ),
	'menu_icon' => 'dashicons-nametag'
));
```

### Adding custom fields
This functionality relies on the [ACF Code Helper](https://github.com/RadoslavGeorgiev/acf-code-helper) library for Advanced Custom Fields, which lets you declare fields through code, in a slightly faster way.

If you prefer to register your fields in a different way (like in the admin, or with a different helper), this section is not for you.

As mentioned above, it's useful to have as much of the functionality and code, related to a post type, within the declaration of that post type. This is achievable through the `add_fields` method.

The method instantiates a new `ACF_Group`, adds some of the needed parameters and fields automatically and returns the group, so you can further modify it if needed. It accepts the following parameters:

1. string `$title`: The title for the group, ex. "Event Data".
2. mixed[] `$fields`: An array of fields, which should be added to the group.

Once the group is registered, you can modify it further when needed:

```php
$group = self::add_fields( 'Event Data', array(
	/** ...field... */
));

# Modify the group further if needed.
$group->set_attr( 'label_placement', 'left' );
```

You can call `add_fields` as many times as needed, each time the function will create a new field group.

### Executing the registration
Both of the functions above don't make sense if used outside of a class, but in the same time, as mentioned in [Extending the framework](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Extending-the-framework), you should use autoloaders for those classes, which means that those methods cannot be called automatically outside of the class, as your environment (and Rila specifically) cannot be aware that they exists.

To simplify this, the framework provides the `rila_register_class()` function. The function can receive the class name of a post type and will automatically call the correct functions when needed. Because of that, you should use the same naming of the static methods as the example above:

```php
class Event extends Post_Type {
	public static function register() {
		# Register the post type here
	}

	public static function register_fields() {
		# Add fields here
	}
}
```

The reason for this separation is that you need the post type to be registered all of the time, while normally you will not need to register fields in the front end.

Once you've done this, somewhere, in a file which is always executed, call the function:

```php
rila_register_class( Theme\Post_Type\Event::class );
```

Once you do this, both of the custom methods from within your class will be called when needed.

***

__Next article:__ [Terms and Taxonomies](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Terms-and-Taxonomies)