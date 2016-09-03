Queries in the Rila Framework are handled by the `Rila\Query` class. This class encapsulates the normal `WP_Query` and allows access to it in a framework-friendly way.

__In this article:__

1. [Summary](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Queries-and-pagination#summary)
2. [Usage](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Queries-and-pagination#usage)
3. [Built-in usage](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Queries-and-pagination#built-in-usage)
4. [Modifying a query](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Queries-and-pagination#modifying-a-query)
5. [Pagination](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Queries-and-pagination#pagination)

## Summary
Externally, this class behaves very similarly to `Rila\Collection\Posts`, since it can be looped as a normal array. While the posts collection is pretty much a glorified array of posts, the query uses an actual `WP_Query` on the inside and implements the actual WordPress loop.

## Usage
In your PHP templates you would create a new `WP_Query` and use it within the loop. With the framework, you just need to replace `WP_Query` with `Rila\Query` and use it as an array later.

You can use the normal arguments for [`WP_Query`](https://codex.wordpress.org/Class_Reference/WP_Query) here. However, since this class is a wrapper, you can also use an existing query.

### Normal PHP way

```php
$query = new WP_Query(array(
    /* Normal arguments */
));
```

### Framework usage

You need to declare the query in your PHP file:

```php
$query = new Rila\Query(array(
    /* Normal arguments */
));

# or

$query = new Rila\Query( $query );

echo rila_view( 'demo' )
    ->with( 'posts', $query );
```

and then you can use it this way within your templates:

```twig
{% for post in posts %}
	<h2><a href="{{ post.url }}">{{ post.title }}</a></h2>
{% endfor %}
```

## Built-in usage
By default, a variable called `query` is available in all of your templates and encapsulates the normal `WP_Query` that is generated for the currently loaded page.

This means that in your templates, like `category.php`, `home.php` and etc., you don't need to declare a query, it's just there:

__home.php__
```php
echo rila_view( 'home' );
```

__home.twig__
```twig
{% for post in query %}
	<div class="post">
		<h2>{{ post.title }}</h2>
	</div>
{% else %}
	<p class="no-results">We could not find any posts for you.</p>
{% endif %}
```

### Query-returning methods and properties
Above you see an example of how to interact with the main query. Still, there are various methods and properties, which return a query.

An example of such a method is the `posts` property of a term object. As you can read in the [Terms and Taxonomies](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Terms-and-Taxonomies#posts) page, that method returns a query, which can be modified further, as you can see next.

## Modifying a query
As said above, there are two ways to initialise the `Query` class: By using normal arguments or by using an existing `WP_Query`. 

If you are creating a custom query and using the arguments as mentioned, please keep in mind that this query will not retrieve any posts from the database until the moment you attempt  looping them. This means that you can further modify the query even after you have instantiated the class:

```php
<?php
$args = array(
	'post_type' => 'event'
);

# Create a normal query
$query = new Rila\Query( $args );

# Modify the query
$query->set( 'posts_per_page', 5 );

# Use the query
foreach( $query as $post ) {
	/* .. */
}

# Error, posts are already retrieved
$query->set( 'posts_per_page', 6 );
```

The `set` method allows you to modify all arguments that will be used for the query.

All of the above is not very useful if you are creating your own queries, but as mentioned above, a lot of properties will actually return a query instead of an array. This means that you can have something like this:

```twig
{% if post.category %}
	<h2>Events from the {{ post.category }} category:</h2>

	{% for event in post.category.posts.set( 'post_type', 'event' ) %}
		<a href="{{ event.url }}">{{ event.title }}</a>
	{% else %}
		<p class="no-results">There are no events from the same category.</p>
	{% endif %}
{% endif %}
```

As you can see above, we can access the `category` property of a post, which will try to return the first available associated category and afterwards we use the `posts` property of that category. That property returns a new `Query` object that is auto-loaded with the `tax_query` parameter, but you can still modify it by setting a different `post_type`.

## Pagination
Adding pagination when using the framework is extremely simple, as long as you remember that pagination is always associated with a query, which on its turn is getting paginated.

The examples below will assume that you are using the main query for the current page, let that be the posts page, an archive, a category and etc.

All pagination functionality is accessed by the `pagination` property of a `Query` object.

### Numbers
WordPress has a built-in function, which handles paginated links, which is called [`paginate_links`](https://codex.wordpress.org/Function_Reference/paginate_links). This function outputs the necessary page numbers and dots in-between, when we have too many of them.

To use it, you simply need to echo the pagination:

```twig
{{ query.pagination }}
```

As simple as that, the necessary links will be directly displayed.

### Previous and next links
You can also use previous and next arrows/links with a query both instead of and in conjunction with the normal pagination.

To access those links, you need to use `query.pagination.prev` and `query.pagination.next`. Here is an example of how to easily do it:

```twig
{{ query.pagination.prev }}
{{ query.pagination }}
{{ query.pagination.next }}
```

### Paginating a custom query
WordPress automatically paginates the main query for the page, based on the settings in Settings -> Reading. If you need to modify those settings, please use the `pre_get_posts` action.

When you create a custom query though, you need to paginate it manually, as by default it will just include all posts. To do this, please use the `paginate` method of a query.

This method accepts two arguments:

1. `$per_page` controls the amount of posts per page, ex. 5.
2. `$current_page` controls the current page and is optional. If you are using a "big" query, which works like a main query within your template, you can skip this argument and the framework will use the global number.

`$current_page` however, allows you to combine this with a custom pagination URL. Here's an example of that:

```php
# Prepare the current page.
$page = isset( $_GET[ 'current_page' ] )
	? intval( $_GET[ 'current_page' ] )
	: 1;

# Create a query and paginate it
$query = rila_query( 'post_type=event&orderby=title&order=ASC' )->paginate( 5, $page );

# Modify the pagination link of that query, so it's using the custom _GET argument.
$query->pagination->baselink = add_query_arg( 'current_page', '%#%', get_permalink() );

# Use it
foreach( $query as $post ) {
	/* .. */
}

echo $query->pagination;
```

As you see above, we're using the `paginate` method to force the query to paginate and the `current_page` get argument to control the current page.

In order to let the pagination know how to generate URLs, you need this line:

```php
$query->pagination->baselink = add_query_arg( 'current_page', '%#%', get_permalink() );
```

As you see, we are setting a baselink, which looks like this:

```
http://example.com/events-page/?current_page=%#%
```

When the pagination is generating links, it will replace `%#%` with the appropriate page number.

### Modifying the pagination behavior
Although the built-in pagination is very simple and will suit most tastes, you can still modify it.

When you have the query in hand, you can directly do that. Let's assume that you are using a custom query for events for the following example.

You can modify the text of the previous/next and also the arguments for the normal pagination:

```php
<?php
/**
 * Modify the prev/next buttons text
 */
if( $events->pagination->prev ) {
	$events->pagination->prev->text = 'Newer events';
}

if( $events->pagination->next ) {
	$events->pagination->next->text = 'Older events';
}

/**
 * Modify the type of the normal pagination
 *
 * @see https://codex.wordpress.org/Function_Reference/paginate_links
 */
$events->pagination->args[ 'type' ] = 'plain';
```

As you can see above, modifying the `args` property-array of a query allows you to add additional arguments for the `paginate_links` function.

---

__Next article:__ [Content Blocks & Content Builders](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Content-Blocks-&-Content-Builders)