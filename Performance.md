In the start page of the Wiki you can find the following quote:

> This extension builds on top of WordPress in order to create a __fast__, structured and extensible object-oriented framework for creating themes while using a templating engine.

Speed and performance are actually the main focus in the framework. This is achieved through various techniques, which include template caching and on-demand data loading.

## Template caching
The framework is using Twig's built-in template caching mechanism. This means that when a template is converted from Twig to PHP, it will remain available and wouldn't need to get parsed on each website load.

If you modify a file though, Twig will see the file time difference and will automatically re-render the template.

However, if `WP_DEBUG` is turned on, caching will be disabled.

## On-demand data loading
Most of the used data within the framework is neither loaded nor processed until it's requested. This applies to many objects and arrays throughout the framework, the only exception being collections and queries, as loading all data simultaneously there greatly reduces database queries.

### Mapping
Mapping only happens when a value, that should be mapped to a function/type is requested. This includes nested arrays, like content blocks and etc.

There, instead of a fully-loaded array, you are actually receiving a `Meta` object, which still contains all of the needed mapping data, but only applies it when a specific property is checked.

### Collections and queries
When you create a collection or a query, it's data is not loaded until the moment, when it needs to be accessed.

This means that if you use something like `$posts = Rila\Collection\Posts::all()` it will not execute a database query until you use the posts in a loop or an if statement.

### Images and Embeds
Just as the objects above, images and embeds don't perform any heavy functions until the moment they get used within a template.

## No additional database queries
*No exceptions!* The framework will not generate any database queries, which you would not need if you were coding without the framework.

## ACF data loading and parsing
[Advanced Custom Fields](https://www.advancedcustomfields.com/) is an awesome plugin, but sometimes it feels like the it's not made for experienced developers.

Functions like `get_field`, `the_field` and etc. can be very expensive, especially in some cases:

- If the local JSON feature is not enabled. Trying to access even an individual field will query the database.
- If you use `get_field()` with a flexible content field or a repeater field.
- If you are using a lot of term or user meta fields.

Since all meta data and options are loaded automatically when retrieving posts, users and etc., the framework is parsing everything in a loose way (ignoring field types) and gives seamless access to all ACF values.

Because of this, you can even completely disable the ACF plugin in the front end, in order to improve performance.

## Performance stats
I did a performance test with three separate themes: One in pure PHP, one with Timber and one with the Rila Framework. The theme contained a menu, some page content and a simple "page builder".

All themes used the same meta-data and the test was concluded based on some logging within them. The numbers below represent the time it takes to get from the first line of the first loaded plugin to the final rendered page. This excludes the WordPress loading process, before plugins and themes are activated, but represents the performance quite accurately.

Those numbers are the average of 150 page loads without a caching plugin, with half a second between each test.

| Theme          | Page generation time | Overhead |
|----------------|----------------------|----------|
| Pure PHP       | 65 milliseconds      | 0%       |
| Rila Framework | 90 milliseconds      | 38%      |
| Timber         | 118 milliseconds     | 82%      |

I plan on sharing the testing methodology soon in a nice format. Until then, if somebody does not believe the tests, I can send them the raw data.