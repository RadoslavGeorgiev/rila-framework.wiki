The user-related functionality in Rila Framework is encapsulated in the [`Rila\User`](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/class-user.php) class.

The class extends [`Rila\Item`](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/abstract-class-item.php), which means that is supports automatic metadata setup, [data mapping and dictionaries](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Data-mapping-and-dictionaries).

## Creating a user object
There are a couple different ways to instantiate the user class.

### Factory
The `Rila\User::factory( $user )` method allows you to instantiate a new User object.

The `$user` variable can:

1. be __empty__. In this case, the currently logged in user will be returned. __Warning:__ if there is no logged in user, the method will throw an exception.
2. contain a __user ID__. In this case, the user will be loaded from the database.
3. contain a __`WP_User`__ object. In this case, the object will be wrapped by the framework class.

How this looks:

```php
$user = Rila\User::factory(); # Current user
$user = Rila\User::factory( 1 ); # By ID
$user = Rila\User::factory( get_user_by( 'id', 1 ) ); # With a user
```

### Function
The `rila_user( $user )` function is a shortcut to the factory method above. It accepts the same arguments.

## Accessing user data and values
Generally, the `User` class is simply a wrapper for the `WP_User` class. This means that all of the normal properties of a `WP_User` are accessible with the twig class.

You can read more about the properties of the `WP_User` object in the [WordPress Codex](https://codex.wordpress.org/Class_Reference/WP_User).

## Default shortcuts and mapping
There is no default mapping for users.

However, there are a couple of translations/shortcuts:

| Shortcut | Source Field  |
|----------|---------------|
| id       | ID            |
| name     | display_name  |
| title    | display_name  |

## Property overloading, additional mapping and dictionaries
There are two ways to modify the behavior of the `User` class: Either to add translations and map values or to replace the class altogether.

### Mapping values and adding translations
The `rila.user` action can be used to set new users up. The function receives an user object, which you can use to map & translate values.

```php
<?php
add_action( 'rila.user', 'theme_setup_user' );
function theme_setup_user( Rila\User $user ) {
	$user->translate(array(
		/* ... */
	));

	$user->map(array(
		/* ... */
	));
}
```

### Class overloading
If you need to, you can extend the user class within your theme. Unlike posts and taxonomies though, your class will not be automatically used. Instead you need to use the `rila.user_class` filter, as shown below.

__NB:__ The class cannot be defined before the `rila.init` hook.

```php
add_action( 'rila.init', 'theme_declare_user_class' );
function theme_declare_user_class() {
	class Theme_User extends Rila\User {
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

add_filter( 'rila.user_class', 'theme_overwrite_user_class' );
function theme_overwrite_user_class() {
	return 'Theme_User';
}
```

In a typical scenario, you would only need to extend the user class if you need to have complex values or logic, which cannot be simply mapped through a filter or are too expensive to do when initializing each object.

## String representation
Echoing a user will display a link to the user's posts listing.

```twig
{{ post.user }}
```

will be rendered as

```html
<a href="http://xyz.com/author/johndoe">John Doe</a>
```

## Posts
The `posts` property of a user will return a `Query` object, which can be manipulated further before being used. Check the [Posts](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Terms-and-Taxonomies#posts) section on the [Terms and Taxonomies](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Terms-and-Taxonomies) page to get an idea of how this works.

***

__Next article:__ [Comments](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Comments)