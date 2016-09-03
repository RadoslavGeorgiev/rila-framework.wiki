[Advanced Custom Fields](https://www.advancedcustomfields.com/) by @elliotcondon is an awesome plugin for custom fields. If you've not worked with it, you should check it out.

Although the Rila Framework is playing well with most plugins for custom fields, there are a few aspects of ACF, which need some integrations to work.

## ACF Functions
The front-end API of ACF consists mainly of the following functions: `get_field`, `the_field`, `have_rows`, `the_row` and etc.

Those functions don't play well with the concept of the framework, as one of our main goals is consistency and this means that we shouldn't need to know if we must use any functions in order to retrieve data, it should just "be there".

Those functions are not necessarily required if you need to access simple values, but for some complex fields, it's really tricky to use them.

## ACF Data
Although most of the data from ACF is stored as normal meta, the repeater and flexible content fields are not saving their data in the "WordPress way", meaning that instead of using serialized data, which is kept in one database cell, ACF is spreading each value into a different meta row.

The ACF `get_field`, `have_rows`, `the_row` and `get_sub_field` are taking care of that, but again - we don't want to need to use those functions within the framework.

Therefore, the Rila Framework uses the [`ACF_Helper` class](https://github.com/RadoslavGeorgiev/rila-framework/blob/master/classes/class-acf-helper.php), which crunches all meta data and parses it in the right way, so it's just there for you and you can use it as a normal array.

## Usage
In the past, when you need a custom field, you needed to do this:

```php
<?php the_field( 'custom_title' ) ?>
```

Now you need something like this:

```twig
{{ post.custom_title }}
```

This will just work. However, for some field types, you would need an extra step.

For example, if you have an Image field, you would set it's type up in the back-end and if you have selected a full image tag, you would simply need this to output it:

```php
<?php the_field( 'product_image'  ) ?>
```

However, you cannot directly use the Rila Framework alternative, which would be

```twig
{{ post.product.image }}
```

If you try this, you will see a simple number in the front-end. The reason for this is that in the database, the image is stored by ID and the framework does now know that this is an image. In order to turn it into one, you would need to map that value in the appropriate function or model.

In this case, you would need to [extend](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Extending-the-framework) the `Post_Type` class and add some definitions for your `post` post type:

```php
namespace Rila\Post_Type;
use Rila\Post_Type;

class Post extends Post_Type {
	function initialize() {
		parent::initialize();

		$this->map(array(
			'product_image' => 'image'
		));
	}
}
```

When you do this, the framework will know that `product_image` should be converted to `Rila\Image` and you will be able to echo it.

## Why custom definitions are needed
Some of you will consider the example above as additional work, considering that ACF already knows what the field type is. However, the framework is not made to work with ACF only and mapping all of those values automatically will include a lot of labor, which is not planned for the moment.

## Flexible Content field data
As said above, the helper class is parsing all data into (nested) arrays. One thing to note here is that the type of each row is moved to a variable within it, called `__type`.

This means that a content builder, implemented through the ACF Flexible Content field would look like this:

```twig
{% for row in post.post_blocks %}
	{% include 'block-' ~ row.__type ~ '.twig' with row %}
{% endfor %}
```

As you can see, here we're using the type to determine the right block and providing the block there. For a text block, you'd have something like this:

```twig
<h2>{{ title }}</h2>

{{ text }}
```

## Locations
The ACF helper is automatically loading the information for:

1. Posts, Pages and custom post types
2. Categories, tags and custom taxonomies
3. Users
4. Comments
5. Widgets
6. Options, which are assigned as properties of the `Site` class.

This means that you automatically get access to the associated mapping functionality and fields with all of those types.

## Unloading ACF in the front end
Since we can avoid all ACF function calls in the front end, we can also avoid loading the plugin in the front end at all.

To do this, you need to create a `.php` file in your `mu-plugins` (must-use) folder, which contains the following code:

```php
if( ! is_admin() ) {
	class acf {}
}
```

This will prevent ACF from loading anything in the front-end, potentially speeding the website up a bit.

## Creating ACF fields
We recommend the usage of the [ACF_Group](#) class by [DigtialWerk](https://www.digitalwerk.agency/) in order to allow quick custom fields definitions and nicer content blocks.

This class allows you to define fields in your theme/plugin without having to use the back-end group editor of ACF. As you can see in the [Content Blocks & Content Builders](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Content-Blocks-&-Content-Builders) article, this can greatly help you organize your code.

***

__Next article:__ [Widgets](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Widgets)