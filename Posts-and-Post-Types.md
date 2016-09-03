In the framework, the only class that exists for posts is [Rila\Post_Type](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/class-post-type.php). It extends the basic [Rila\Item](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/abstract-class-item.php) class, which means that data mapping, translations and automatic meta data setup are already existing for it.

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

## Creating a post object
Although `Post_Type` can be instantiated, this should be only done by the framework. In your code, you should use one of the following ways:

1. The static [`factory`](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/class-post-type.php#L40) method of the class, `Rila\Post_Type::factory()`
2. The `rila_post` function, which is a shortcut to the factory method.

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
| content  | post_content      | `the_content` filter                                                                      |
| date     | post_date         | [Date](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Dates)                     |
| image    | _thumbnail_id     | [Image](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Images)                   |
| status   | post_status       | (none)                                                                                    | 
| parent   | post_parent       | [Post_Type](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Posts-and-Post-Types) |
| template | _wp_page_template | (none)                                                                                    |
| author   | post_author       | [User](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Users)                     |
| user     | post_author       | [User](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Users)                     |

Please note, that mapping and dictionaries are independent, which means that no matter if you access `user` or `post_author`, you will always receive an `User` object.

Let's take a look at a few examples to see why all of this is useful:

### Example 1: A simple shortcut to the title

Normal way:

```php
<?php echo apply_filters( 'the_title', $post->post_title ) ?>
```

Rila Framework:

```twig
{{ post.title }}
```

As in previous examples, the simple `title` property does all that's needed.

### Example 2: Featured image

Normal way:

```php
<?php echo get_the_post_thumbnail( $post->ID ) ?>
```

Rila Framework:

```twig
{{ post.image }}
```

Normally, the `_thumbnail_id` meta value holds an ID, but `post.image` is an actual `Image` object, which can be echoed or manipulated further. You can read more about this on the [Images](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Images) page.

### Example 3: Chaining and relationships

PHP way:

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

Rila Framework:

```twig
{% if post.user.posts %}
	<h3>Posts from the same author:</h3>

	<ul>
	{% for p in post.user.posts.paginate( 5 ) %}
		<li>{{ p }}</li>
	{% endfor %}
	</ul>
{% endif %}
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

If you have defined `RILA_POST_TYPE_PREFIX`, it will be replaced within the post type, so that the `dw-event` post type will use the `Event` class.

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

***

__Next article:__ [Terms and Taxonomies](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Terms-and-Taxonomies)