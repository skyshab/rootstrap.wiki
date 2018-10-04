Styles for customizer settings can be created cleanly within PHP, organized by screen, 
and stored in a variable or echoed out when needed. Each style can be associated with a Screen, 
and all styles of each screen will be output together in a single media query. 

To create a new style object:

```
use Rootstrap\Modules\Styles\Styles;

$styles = new Styles();

```

Add a style to the object:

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

Attach a style to a specific screen:

```
$styles->add([
    'screen' => 'tablet',
    'selector' => '.my-component',
    'styles' => [
        'background-color' => 'blue',
    ],
]);

```

When you're ready to render the styles out:

```
$styles->print( 'my-styleblock-id' );

```
If you pass in an id, the styles will be wrapped in a `<style></style>` element with the id provided assigned to it. 

To retrieve the styles as a string:

```
$my_styles = $styles->get('my-styles');
echo $my_styles;

```


***

Rootstrap also includes javascript APIs which can be accessed in your customizer controls and customizer preview scripts. 

The javascript styles API is very similar to the PHP version. 

```
   wp.customize( 'my_setting_id', function( value ) {
    value.bind( function( to ) {
        rootstrap.style({
            id: 'my_setting_id',
            screen: 'laptop-and-up',
            selector: '.my-selector',
            styles:  {
                color : to,
                font-weight : 'bold'
            }
        });
    });

```
