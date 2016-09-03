The comment-related functionality in Rila Framework is encapsulated in the [`Rila\Comment`](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/class-comment.php) class.

The class extends [`Rila\Item`](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/abstract-class-item.php), which means that is supports automatic metadata setup, [data mapping and dictionaries](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Data-mapping-and-dictionaries).

## Creating a comment object
There are a couple different ways to instantiate the comment class.

### Factory
The `Rila\Comment::factory( $comment )` method allows you to instantiate a new `Comment` object.

The `$comment` variable should either contain the __ID__ of a comment or a `WP_Comment` object.

How this looks:

```php
$comment = Rila\Comment::factory( 1 ); # By ID
$comment = Rila\Comment::factory( get_comment( 1 ) ); # With a WP_Comment
```

### Function
The `rila_comment( $comment )` function is a shortcut to the factory method above. It accepts the same argument.

## Accessing data and values
Generally, the `Comment` class is simply a wrapper for the `WP_Comment` class. This means that all of the normal properties of a `WP_Comment` are accessible with the Twig class.

You can read more about the properties of the `WP_Comment` object in the [WordPress Developer Resources](https://developer.wordpress.org/reference/classes/wp_comment/).

## Default shortcuts and mapping

Below is the list of translated and mapped properties:

| Shortcut | Source field | Mapping |
|-----------|-------------|---------|
| id       | comment_ID | (none) |
| ID       | comment_ID | (none) |
| post     | comment_post_ID | [Rila\Post_Type::factory](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Posts-and-Post-Types) |
| date     | comment_date | [Rila\Date](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Dates) |
| text     | comment_content | filter: `wpautop` |
| content  | comment_content | filter: `wpautop` |
| user     | user_id | [Rila\User::factory](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Users) |
| author   | user_id | [Rila\User::factory](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Users) |
| approved | comment_approved | (none) |
| parent   | comment_parent | Rila\Comment::factory |

A quick example of what they mean:

```twig
{% if comment.parent %}
	<p>{{ comment.user }} in reply to {{ comment.parent.user }}:</p>

	{{ comment.text }}
{% endif %}
```

## Property overloading, additional mapping and dictionaries
There are two ways to modify the behavior of the `Comment` class: Either to add translations and map values or to replace the class altogether.

### Mapping values and adding translations
The `rila.comment` action can be used to set new comments up. The function receives a comment object, which you can use to map & translate values.

```php
<?php
add_action( 'rila.comment', 'theme_setup_comment' );
function theme_setup_comment( Rila\Comment $comment ) {
	$comment->translate(array(
		/* ... */
	));

	$comment->map(array(
		/* ... */
	));
}
```

### Class overloading
If you need to, you can extend the comment class within your theme. Unlike posts and taxonomies though, your class will not be automatically used. Instead you need to use the `rila.comment_class` filter, as shown below.

__NB:__ The class cannot be defined before the `rila.init` hook.

```php
<?php
add_action( 'rila.init', 'theme_declare_comment_class' );
function theme_declare_comment_class() {
	class Theme_Comment extends Rila\Comment {
		/**
		 * Add mapping and translations here.
		 */
		function initialize() {
			parent::initialize();

			$this->translate(array(
				/* .. */
			));

			$this->map(array(
				/* .. */
			));
		}
	}
}

add_filter( 'rila.comment_class', 'theme_overwrite_comment_class' );
function theme_overwrite_comment_class() {
	return 'Theme_Comment';
}
```

In a typical scenario, you would only need to extend the comment class if you need to have complex values or logic, which cannot be simply mapped through a filter or are too expensive to do when initializing each object.

***

__Next article:__ [Collections](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Collections)