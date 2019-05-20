Styles for customizer settings can be created cleanly within PHP, organized by screen, 
and stored in a variable or echoed out when needed. Each style can be associated with a Screen, 
and all styles of each screen will be output together in a single media query. There is also
functionality for caching the styles generated from customizer settings on the front end. 

## Create Styles object

To create a new style object:

```
use Rootstrap\Styles\Styles;

$styles = new Styles();

```

You can also pass in a Screens object instance to define the breakpoints for the styles. This example uses the screens generated from the project's devices. 

```
use Rootstrap\Styles\Styles;
use function Rootstrap\Screens\screens;

$styles = new Styles( screens() );

```


## Add styles

```
$styles->add([
    'selector' => '.my-component',
    'styles' => [
        'background-color' => 'red',
        'color' =>  'white',
        'font-size' => '18px'
    ],
]);

```

Attach a style to a specific media query:

```
$styles->add([
    'screen' => 'tablet',
    'selector' => '.my-component',
    'styles' => [
        'background-color' => 'blue',
    ],
]);

```

CSS Custom Properties are also supported. The config is similar to $styles->add() but instead uses $styles->custom_property()


```
$styles->custom_property([
    'name' => 'my-var-name',
    'value' => get_theme_mod( 'my_setting_name' ),
    'screen' => 'desktop'
]);
```

By default, custom properties will be rendered in the :root element. However, you can also add a selector for the variable to be wrapped in, thereby providing a more specific context for the custom property value. 

```
$styles->custom_property([
    'selector' => '.main',
    'name' => 'my-var-name',
    'value' => get_theme_mod( 'my_other_setting_name' ),
    'screen' => 'desktop'
]);
```

## Render the styles

When you're ready to render the styles out, there's a few different ways you can access the styles. 

To simply retrieve the styles as a string:

```
$my_styles = $styles->get_styles('my-styles');
echo $my_styles;

```

You can also get the styles wrapped in a `<style>` block, ready to be printed in the head. Pass in the id to be used for the styleblock.

```
echo $styles->get_styleblock( 'my-styleblock-id' );

```

There is also a "get_customize_preview" method for outputting the styles within the context of the customizer preview. The difference here is that the styles are segregated by screen when being output in the head. There are also "placeholders" for each screen added that are used to render customizer control styles in the correct order in the cascade, avoiding specificity issues. 

```
echo $styles->get_customize_preview();
```

This could be implemented in the same callback that renders public customizer styles with a conditional to determine if we are in the customize preview or on the front end of the site.

```
if( is_customize_preview() ) {
    echo $styles->get_customize_preview();
}
else {
    echo $styles->get_styleblock( 'my-customizer-styles' );
}
```

All of the above methods would be used to manually implement the styles on the site. There is also a function available for registering the theme stylesheet and attaching the generated styles to it. Registering the styles this way allows a cached version of the generated styles to be used on the front end of the site, avoiding recalculating them on every page load. It will also handle loading the correct styles when in customize preview. 

```
use Rootstrap\Styles\register as rootstrap_register_styles;

add_action( 'wp_enqueue_scripts', function() {
    rootstrap_register_styles( 'my-theme-styles', 'my/css/styles.css', null, null );
});
```

Within the `Rootstrap\Styles\register` function is a filter for passing in a Styles object. 

A basic example of creating styles and attaching them to the theme styles. 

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
***

## Caching

When utilizing the `Rootstrap\Styles\register` function, the generated styles will be cached on the first page load. This cache of generated styles is stored in its own theme_mod. 

When saving any changes in the customizer, this theme_mod value is deleted. 

When the site loads, it will check if this value is set or not. If so, it will use the saved styles rather than regenerating them. If not, it will regenerate the styles and set the value, caching the styles for subsequent loads. 

***

## Javascript

Rootstrap also includes javascript APIs which can be accessed in your customizer controls and customizer preview scripts. 

The javascript styles API is very similar to the PHP version. 


Outputting a style:

```
   wp.customize( 'my_setting_id', function( value ) {
    value.bind( function( to ) {
        rootstrap.style({
            id: 'my_setting_id',
            screen: 'tablet-and-up',
            selector: '.my-selector',
            styles:  {
                color : to,
            }
        });
    });

```

Outputting a CSS Custom Property:

```
   wp.customize( 'my_setting_id', function( value ) {
    value.bind( function( to ) {
        rootstrap.customProperty({
            name: 'my-var-name',
            value: to,
            screen: 'default'
        });
    });

```