Dates in the Rila Framework are handled by the `Rila\Date` class.

To create a date, you need to either call `rila_date( $date )`  or create an instance of the class:

```php
$d = '2016-08-04 12:00';

$date = rila_date( $d );
$date = new Rila\Date( $d );
```

The `$date` parameter can have the following values:

1. __None__. This will use the current date/time.
2. A PHP __DateTime__ object.
3. A __string__, which will be converted through `strtotime()`.
4. A numeric UNIX timestamp.

## Output
If you echo the date object, it will use the WordPress-wide date format, which is set in Options > General.

```twig
{{ date }}
```

## Time
To switch to the WordPress-wide time format, just use the `time` property:

```twig
{{ post.date.time }}
```

## Formats
If you need to use a custom format, do it with the `format` function:

```twig
{{ post.date.format( 'Y-m-d H:i:s' ) }}
```

## Availability
Most date properties of the core objects, like post and comment dates are already mapped to a date object.

When mapping values in a custom way, you can use the `date` shortcut.

***

__Next article:__ [Embeds](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Embeds)