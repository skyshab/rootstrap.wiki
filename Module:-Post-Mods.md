The Post Mods module allows you to override customizer setting values on an individual post, page or custom post type. This functionality can be enabled for any post types, but is disabled by default. When enabled, if any post meta keys match a customizer setting by ID, the post meta value will be used instead for the output in our custom get_theme_mod function. 

This allows a single post to override the global styles set in the customizer.

To add a supported post type:

```
Rootstrap\Modules\Post_Customizer\add_post_type_support('page');

```

To remove a supported post type:

```
Rootstrap\Modules\Post_Customizer\remove_post_type_support('post');

```

The post mods should be stored in key/value pairs within the "rootstrap-post-mods" post meta item for the post. 