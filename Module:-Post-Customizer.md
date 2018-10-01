The Post Customizer module allows you to override customizer setting values on an individual post, page or custom post type. This functionality can be enabled for any post types, but the default is for posts only. When enabled, if any post meta keys match a customizer setting by ID, the post meta value will be used instead. 

This allows a single post to override the global styles set in the customizer.

To add a supported post types:

```
Rootstrap\Modules\Post_Customizer\add_post_type_support('page');

```

To remove a supported post type:

```
Rootstrap\Modules\Post_Customizer\remove_post_type_support('post');

```