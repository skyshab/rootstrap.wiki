Screens represent the responsive breakpoints that a website uses to determine when 
changes occur with layouts, components and other styles. Screens are generated from
the registered devices into all possible combinations, but custom screens can also
be defined. Screens can then have styles associated with them and output when needed. 

Screens are initially generated from the devices set in the config. For example, if you 
had "mobile," "tablet" and "desktop" devices, you would have the following screens available:

* mobile
* tablet
* desktop
* mobile-tablet
* tablet-and-up
* tablet-and-under

You can also register custom screens. To add a custom screen:

```
add_action( 'rootstrap/register/screens', 'add_my_screens' );

// $screens object is passed in
function add_my_screens( $screens ) {

    $screens->add( 'my-custom-screen', [
        'min' => '400px',
        'max' => '800px',
    ]);
}
```

This screen would then be available along with the others when adding styles or creating tabs and sequences in the customizer control panel. See the respective module pages for more information on using the registered screens in your application. 
