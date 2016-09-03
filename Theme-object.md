An instance of the `Rila\Theme` object is available in the default view context as `theme`.

This object allows you to easily access all theme properties, which you can check at https://codex.wordpress.org/Class_Reference/WP_Theme.

```twig
<img src="{{ theme.url }}images/pixel.png" alt="" />

The image above is located in <strong>{{ theme.stylesheet_directory }}/images/pixel.png</strong>
```

***

__Next article:__ [ACF Integration](https://github.com/RadoslavGeorgiev/rila-framework/wiki/Advanced-Custom-Fields)