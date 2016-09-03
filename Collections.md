## Overview
All data types, which were mentioned so far, are inheriting the `Rila\Item` class, which allows them to have some advanced mapping and translating functionality. This includes the `Post_Type`, `Taxonomy`, `User` and `Comment` classes.

To making retrieving those objects and working with them easier, we're introducing __collections__. You can think of a collection as a supercharged array, which can load itself automatically, filter and reorder its items.

There are five types of collections available: 

1. A __generic__ collection, which is represented by the [`Rila\Collection`](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/class-collection.php) class.
2. A collection for __posts__, represented by the [`Rila\Collection\Posts`](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/class-collection-posts.php) class.
3. A collection for __terms__, represented by the [`Rila\Collection\Terms`](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/class-collection-terms.php) class.
4. A collection for __users__, represented by the [`Rila\Collection\Users`](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/class-collection-users.php) class.
5. A collection for __comments__, represented by the [`Rila\Collection\Comments`](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/class-collection-comments.php) class.

The generic collection can hold elements of any post type, but cannot load them from the database. The other collections only work with their respective classes, but have an intermediate step, which allows you to let them load automatically.

## Creating a collection
Currently data can be added to collections only when creating them. It looks like this:

```php
use Rila\Collection;

# We'll inspect this later
$request = array();

$generic  = new Collection( $request );
$posts    = new Collection\Posts( $request );
$terms    = new Collection\Terms( $request );
$users    = new Collection\Users( $request );
$comments = new Collection\Comments( $request );
```

### Generic collections
When constructing a __generic__ collection, the `$request` variable should contain the items that should be held within the collection.

Example:

```php
$request = array(
    get_user_by( 'id', 1 ),
    get_post( 1 ),
    get_category( 1 ),
    /* .. */
);
```

As you can see, generic collections can hold any type of item.

### Type-specific collections
With type-specific collections, you have a few different options for the `request` argument:

1. Provide an explicit __array of items__, just like generic collections.
2. Provide simply an array with __IDs__. The items with those IDs will be automatically loaded from the DB.
3. __Arguments__ for the respective function like `get_posts()`, `get_users()` and etc. This is the best part :)
4. Use the static `all()` method, which will simply fetch all appropriate items.

All options, except the first one, allow you to further modify the query in order to only load the results that you need.

```php
use Rila\Collection;

# Example 1: Use explicit data
$wp_users = get_users( 'role=administrator' );
$administrators = new Collection\Users( $wp_users );

# Example 2: use IDs
$categories = new Collection\Terms( array( 1, 30, 150 ) );

# Example 3: Arguments
$posts = new Collection\Posts(array(
    'post_type'      => 'dw-event',
    'posts_per_page' => 5
));

# Example 4: Using the all() method
$all_comments = new Collection\Comments::all();
```

## Using a collection
You can use a collection just like you'd use a normal array. It's also possible to use the `count()` function to see how many elements are used within the collection.

```php
$posts = Rila\Collection\Posts::all();

if( count( $posts ) ) {
    foreach( $posts as $post ) {
        echo $post->title;
    }
}
```

## Augmenting a collection
As said above, we can modify the criteria for retrieving data for collections, unless we use specific items to initialize it.

This is possible, because internally, the collection is not initialized and hasn't actually loaded any data until the moment you start iterating it. This allows collections to be very light-weight and to allow you to initialize them even if you don't currently need them.

Here's an example:

```php
$users = Rila\Collection\Users::all();

/**
 * We still have not used the collection, so it's not loaded.
 * This is the perfect moment to modify it.
 */

foreach( $users as $user ) {
    /* .. */
}
```

What you'd be modifying are the arguments for the function that actually loads the data within the collection. For the `Users` class, this is the `get_users()` function. To modify those arguments, we need to use the `where()` method.

The `where()` method accepts either a hash (array) of arguments or a `$key` and a `value`. To apply this within the example above:

```php
$users = Rila\Collection\Users::all();

foreach( $users->where( 'role', 'administrator' ) as $user ) {
    /* .. */
}
```

## Filtering a collection
You can use a collection though the `filter()` method. It accepts the same arguments as `where` and works in a similar way with a couple important exceptions:

1. `filter()` loads all results from the database and filters them afterwards. Use with caution on big arrays.
2. `filter()` does not augment the collection, but creates a new one instead, which contains only the needed elements.
3. While `where()` works with the same arguments as the responsive `get_*()` function, `filter()` can work with 
translated and mapped properties.

Example:

```php
# Prepare the data
$users = Rila\Collection\Users::all();
```

and the Twig representation:

```twig
<h1>Administrators</h1>
{% for user in users.filter( 'role', 'administrator' ) %}
    {{ user.name }}
{% else %}
    There are no administrators.
{% endfor %}

<h1>Editors</h1>
{% for user in users.filter( 'role', 'editor' ) %}
    {{ user.name }}
{% else %}
    There are no editors.
{% endfor %}
```

You can see that we loaded the users just once and then used them in different places, which means that with very database queries, we can separate the data quite nicely.

## Default collections
Although normally you don't need to create collections by yourself, please be aware that many methods of the classes we've described so far return collections.

An example is the `comments` property of a post. Although you can directly use it as an array, you can also augment them before using them, as they are not initialized yet.

```twig
<h3>Comments</h3>
{% for comment in post.comments.where( 'status', 'approve' ) %}
    {{ comment.text }}
    <p>By {{ comment.user }}</p>
{% else %}
    <p>There are no (approved) comments.</p>
{% endif %}
```

## Mapping (meta) data to a collection
You can also map meta data to a collection.

This works best with custom fields, like the ones generated by the Advanced Custom Fields plugin. Those include:

1. The Relationship field.
2. The Taxonomy field.
3. The User field

All of those fields are saving an array of IDs, so you can directly map them to a collection.

### Example
Let's assume that you have the following fields, associated with the built-in `post` post type:

1. `related_posts` is a relationship field.
2. `related_topics` is a taxonomy field.
3. `authors` is a user field.

By using the [Shortcuts](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Data-mapping-and-dictionaries#shortcuts) from the data mapping article you can extend the `Post_Type` class to suit your needs like this:

```php
namespace Rila\Post_Type;
use Rila\Post_Type;

class Post extends Post_Type {
	function initialize() {
		parent::initialize();

		$this->map(array(
			'related_posts'  => 'posts',
			'related_topics' => 'terms',
			'authors'        => 'users',
		));
	}
}
```

This will not only map those fields to a collection of the right type, but will also ensure that if any of the chosen items are missing for some reason, they are not included in the list.

Afterwards, in your `single.twig` file, you can directly use them accordingly:

```twig
<h2>Related Posts</h2>
{% for related_post in post.related_posts %}
	<p>{{ related_post }}</p>
{% else %}
	<p>There are no assotiated posts.</p>
{% endfor %}

<h2>Related Topics</h2>
{% for related_topic in post.related_topics %}
	<p>{{ related_topic }}</p>
{% else %}
	<p>There are no assotiated topics.</p>
{% endfor %}

<h2>Authors</h2>
{% for author in post.authors %}
	<p>{{ author }}</p>
{% else %}
	<p>There are no assotiated authors.</p>
{% endfor %}
```

## Sorting
You can use the `sort()` method to sort the items within a collection. Those items will be sorted in ascending order based on the `order()` method of each item. By default that's the name or title.

## String representation
Echoing a collection will use its `implode` method and concatenate each item with a comma.

For example, if you have a collection of terms, like the `post.categories` field, you can do the following:

```twig
Belongs to: {{ post.categories }}
```

which will result in

```html
Belongs to: <a href="http://xyz.com/category/events/">Events</a>, <a href="http://xyz.com/category/news/">News</a>
```

***

__Next article:__ [Extending the framework](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Extending-the-framework)