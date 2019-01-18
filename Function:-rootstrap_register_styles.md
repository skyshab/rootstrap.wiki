Rootstrap includes a utility function for enqueueing the main theme stylesheet for the front end. This is essentially a wrapper for wp_enqueue_style() that includes conditionals and a filter for attaching a Style object instance to render appropriately. This is all included in a function in order to avoid issues with the priority at which the theme stylesheet and these filters are fired at. 

If the page being loaded is within the Customize Preview, the styles will be rendered by screen, with "placeholder hooks" added for attaching styles from the preview JS in the correct order of the cascade. 

Otherwise, the function will check for cached styles stored as a theme_mod value. If styles have been cached, it will grab the output from the theme_mod. If the cache does not exist, it will generate the styles, output them in the page head, and cache them for future page loads. 

The theme_mod containing the generated styles is deleted whenever saving modifications made in the Customizer. On the next page load, they are regenerated. 

The function takes the same parameters as wp_enqueue_style and wp_register_style, and likewise should be added within a "wp_enqueue_scripts" action. We're also assuming there's no need to register and enqueue the styles separately here, and are handling both. 

```
add_filter( 'wp_enqueue_scripts', function(){

    // register styles as you would with wp_enqueue_styles
    rootstrap_register_styles( $handle, $src, $deps, $ver );
});
```

Within the function is a filter for passing in a Rootstrap Style object, 'rootstrap/styles/public'. 

A basic example of creating styles and adding them to this filter:

```
add_filter( 'rootstrap/styles/public', function( $styles ){

    $styles = ($styles) ? $styles : new Styles();

    $styles->add([
        'selector' => '.my-selector',
        'styles' => [ 'color' => get_theme_mod( 'my-custom-setting' ) ]
    ]);

    return $styles;
});
```
For more information on implementing the Styles class, see [https://github.com/skyshab/rootstrap/wiki/Module:-Styles](https://github.com/skyshab/rootstrap/wiki/Module:-Styles)