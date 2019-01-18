Much of the functionality of Rootstrap depends on configuration data that is defined via hooks and filters. 

At the bare minimum, you need to provide the location of the Rootstrap resources directory within your app so the javascript files can be enqueued. You can add this using the 'rootstrap/resources/location' filter. 

```
add_action( 'init', function(){
    add_filter( 'rootstrap/resources/location', function(){
        return get_template_directory_uri() . '/vendor/skyshab/rootstrap/resources';
    });
});
```

Hooks and filters are also available for providing registration data to the various modules within Rootstrap, such as devices, screens, and customizer defaults. 


Here is an example of setting the devices config with the 'rootstrap/register/devices' action: 

```
add_action( 'rootstrap/register/devices', 'add_my_devices' );

function add_my_devices() {

    $devices = [];

    $devices['mobile'] = [
        'min' => '',
        'max' => '767px',
        'icon' => '"\\f470"',
        'preview_width' => '375px',
        'preview_height' => '677px'
    ];

    $devices['tablet'] = [
        'min' => '768px',
        'max' => '1024px',
        'icon' => '"\\f471"',
        'preview_width' => '768px',
        'preview_height' => '100%'
    ];

    $devices['desktop'] = [
        'min' => '1025px',
        'max' => '',
        'icon' => '"\\f472"',
        'preview_width' => '100%',
        'preview_height' => '100%'
    ];

    return $devices;
}

```
And another example, this time setting the customizer defaults:

```
add_action( 'rootstrap/register/defaults', 'add_my_defaults' );

// $defaults object is available
function add_my_defaults( $defaults ) {
    $defaults->add( 'my_customizer_setting', '16px' );
    $defaults->add( 'my_other_setting', '#bada55' );
}
```

