All classes and objects in the framework are only there to allow nice and clean templates, which we'll take a look in this article.

### Contents:

1. [Template engines](#template-engines)
2. [Basic PHP](#basic-php)
3. [Rila Framework](#with-twig-framework)
4. [Views](#views)
5. [Context](#context)
6. [Twig](#twig)

## Template engines
The framework allows you to use the following as template engines:

1. Pure PHP
2. Twig
3. Laravel's Blade

The examples below will take you through the "journey" from pure PHP templates to Twig templates and at the end, you'll see how to use Blade or PHP.

## Basic PHP
Let's start with a fairly basic PHP template for the single post page and build on it.

```php
# single.php
<h1><?php the_title() ?></h1>
<p>Posted in <?php
	$categories = array();
	$raw        = get_the_category();

	if( $raw ) {
		foreach( $raw as $category ) {
			$categories[] = '<a href="' . get_category_link( $category ) . '">' . $category->name . '</a>';
		}
	}

	echo implode( ', ', $categories );
?></p>

<?php the_post_thumbnail( 'featured' ) ?>

<?php the_content() ?>

<?php if( $related = get_post_meta( get_the_id(), 'related', true ) ): ?>
	<h2>Related posts:</h2>

	<ul>
	<?php foreach( $related as $id ):
		if( ! $id ) {
			continue;
		}

		$article = get_post( $id );

		if( is_null( $article ) ) {
			continue;
		}
		?>
		<li><a href="<?php echo get_permalink( $article->ID ) ?>"><?php echo $article->post_title ?></a></li>
	<?php endforeach ?>
	</ul>
<?php endif ?>
```

Not too pretty, huh?

Of course, we can check the articles before we use them, split the code between a controller and a view and yes, this would make it prettier, but will typically not save you any time at all - on the contrary, you would have even more concerns.

## With Rila Framework

Now, let's try it with the classes, which the framework provides:

```php
# single.php
<?php $post = rila_post() ?>

<h1><?php echo $post->title ?></h1>
<p>Posted in <?php echo $post->categories ?></p>

<?php echo $post->image->featured ?>

<?php echo $post->content ?>

<?php if( $post->related ): ?>
	<h2>Related posts:</h2>

	<ul>
	<?php foreach( $post->related as $article ): ?>
		<li><?php echo $article ?></li>
	<?php endforeach ?>
	</ul>
<?php endif ?>
```

As you can see, the code got much shorter and readable. But here are no real classes in it, are there?

Because of the way everything is chained within the framework, you may only need to know the starting class that you need or the function that links to it, in this case `rila_post`. Afterwards, it's all there, in the most meaningful and easy way.

What happened:

1. Instead of using `the_title()`, we're using just a property of the `$post` object. The final result is absolutely the same, but having the `$post` variable once, we don't need to know if we're working with the main post or not. So, no wondering if you need `the_title()` or `get_the_title( $post->ID )`.
2. Instead of manually querying categories, preparing links and etc, we're simply using the `categories` property. Even though in this example we're just echoing the property, it's actually a collection of `Term` objects, which is concatenated when being converted to a string.
3. Instead of using `the_post_thumbnail`, we're just using the `image` property of the post. It returns an `Image` object that is automatically calling the same function when converted to string/echoed.
4. Just like `the_title`, we're ditching the direct use of `the_content`, using `$post->content` instead.
5. Like the categories above, we're directly using the `related` property, which already holds the needed articles. Also notice, that echoing an `$article` directly outputs a link.

So even with such a basic template, the framework saved you a lot of the trivial work you'd need to do. To be clear though, you actually need to do some additional work.

While the categories (and taxonomies in general) are automatically loaded, we still need to declare the post class within the theme, in order to let the framework know that the `related` property actually contains posts. The definition for that would look something like this:

```php
<?php
class Post extends Rila\Post_Type {
	public function initialize() {
		parent::initialize();

		$this->map(array(
			'related' => 'posts'
		));
	}
}
```

Still, there are a couple of advantages here:

1. In real life this class will be much longer, so we wouldn't need all of that code just for the mapping. If we consider that, you could say that all of our work for this example is contained within a single line.
2. This code is just there and it works, there is no need to even copy it to reuse it.
3. Although it's not visible in the example, the related posts are actual objects and you can do much more with them than just echoing.

You can read more about [Posts and Post Types](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Posts-and-Post-Types) and [Extending the framework](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Extending-the-framework) in order to explore this area deeper.

## Views

The PHP template we already have is not looking that bad at all - we're at a stage where the code is much cleaner and very readable. However, it's not looking perfect either, since in those 15 lines we have a lot of opening and closing PHP tags, combined with a lot of echo calls.

Additionally, we've got the `$post` variable, which we have to manually define, which in a bigger example would probably mean that we would need to define more variables and some logic between them. And we don't want our templates to become un-necessarily crowded, right?.

That's why we're introducing __views__. A view is the combination of a template and some context.

Views in the Rila Framework are accessible either through the `Rila\Template` class or the `rila_view` function, which simply provides a shortcut to the class.

Both of them accept two parameters:

1. Either just the __name of a view__, ex. `single` or an array of views. If we use an array, the first view that exists will be used.
2. __Context__: An optional array of variables, which would be accessible within the template.

An example:

```php
$context = array(
      'related' => rila_query( array( 1, 5, 30 ) )
);

$view = new Rila\Template( 'single', $context );
# or
$view = rila_view( 'single', $context );

echo $view;
```

The `Template` objects/views have a couple of important methods:

1. `render()` allows you to just display the view without using an `echo` in PHP.
2. `with( $key, $property )` adds additional data in the context.

If we use both, the example above would look like this:

```php
rila_view( 'single' )
    ->with( 'related', rila_query( array( 1, 5, 30 ) ) )
    ->render();
```

### Context
The context of views within the framework consists of both a default context and an explicitly defined context, as the one above.

We have the following objects defined in the default context:

| Variable | Type | Purpose |
| -------- | ---- | ----------- |
| site | [Rila\Site](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Site-object-and-options) | Menus, options and site settings |
| query | [Rila\Query](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Queries-and-pagination) | A wrapper of the current WP_Query |
| post | [Rila\Post_Type](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Posts-and-Post-Types) | The queried post, except on 404 pages |
| request | [Rila\Request](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Request-variables) | An object with the request |
| theme | [Rila\Theme](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Theme-object) | An object with theme details |

## Twig

The next step is to actually use Twig! To do this, first we need to define the `single.php` file. For now, we don't need any extra declarations there, so we'll just echo the view:

```php
<?php
# single.php
echo rila_view( 'single' );
```

Then we need the template itself. The template must be located within a `views` folder in the theme by default. This behavior can be modified through the `rila.views` filter.

```twig
<h1>{{ post.title }}</h1>
<p>Posted in {{ post.categories }}</p>

{{ post.image.featured }}

{{ post.content }}

{% if post.related %}
	<h2>Related posts:</h2>

	<ul>
	{% for article in post.related %}
		<li>{{ article }}</li>
	{% endfor %}
	</ul>
{% endif %}
```

Please note, that so far I am not trying to showcase Twig or to show you how it works. There is some proper [documentation](http://twig.sensiolabs.org/doc/templates.html) for this on Sensio Labs' website.

It's also a good idea to explore the [Rila Framework demo theme](https://github.com/RadoslavGeorgiev/rila-framework-theme), as it has examples for most of the definitions and declarations that are used throughout the wiki.

## Templating engines
The example above is using Twig as it's template language, but did you notice that you're not indicating anywhere that you actually need a `.twig` file?

The reason for this is that the framework can work with multiple template languages, not just Twig. Currently, the list also includes Laravel's Blade syntax and pure PHP.

To use any of those languages, you need to simply create a file with the correct extension in your views folder. To understand this better, let's use an example. When you call `rila_view( 'home' )`, the framework checks for the following files in the following order:

```
<theme-directory>/views/home.blade.php
<theme-directory>/views/home.twig
<theme-directory>/views/home.php
```

If you prefer using Blade, simply create a file that ends with `.blade.php` and it will be automatically picked up. The same goes for simple PHP templates: just end the file name with `.php`.

### PHP Templates
Please note that even though PHP templates are supported as views, this does not mean that you are bypassing the whole framework. On the contrary, within PHP you have access to the same objects as you would in Twig.

Please take a look at the following examples:

__Pure PHP (without the framework)__

```php
<?php the_title() ?>
```

__Blade__
```blade.php
{{ $post->title }}
```

__Twig__
```twig
{{ post.title }}
```

__PHP (with the framework)__
```php
<?= $post->title ?>
```

As you can see, you still have the same context within PHP, that you would've had in Twig and Blade. Please keep this in mind and avoid putting controller or model logic within the view!

***

__Next article:__ [Templating structure](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Templating-Structure)

