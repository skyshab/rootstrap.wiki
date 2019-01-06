Much of the functionality of Rootstrap depends on configuration data. This data can be passed in when creating the Rootstrap object, or can be defined by interacting with the object within your application after it's been instantiated. This includes device definitions, which are used by the devices, screens, styles, tabs, and sequence modules, and customizer defaults. 

Each of these configs can be set independently, or an all in one configuration array can be passed in. 

Here is an example of setting the devices config:

```
/* Define devices */
 $rootstrap_devices = array();

 $rootstrap_devices['mobile'] = array(
     'min' => '',
     'max' => '480px',
     'icon' => '"\\f470"'
 );

 $rootstrap_devices['mobile-landscape'] = array(
     'min' => '481px',
     'max' => '767px',
     'icon' => '"\\f470"'
 );

 $rootstrap_devices['tablet'] = array(
     'min' => '768px',
     'max' => '980px',
     'icon' => '"\\f471"'
 );

 $rootstrap_devices['laptop'] = array(
     'min' => '981px',
     'max' => '1199px',
     'icon' => '"\\f547"'
 );

 $rootstrap_devices['desktop'] = array(
     'min' => '1200px',
     'max' => '',
     'icon' => '"\\f472"'
 );

Rootstrap\set_config( 'devices', $rootstrap_devices );

```

And another example of setting the customizer defaults config:
```
/* Define Customize Defaults */
$rootstrap_defaults = [
    "background_color" => "#f06a2e",
    "font_color" => "#00000",
    "link_color" => "blue",
    "link_color_hover" => "green"
];

Rootstrap\set_config( 'defaults', $rootstrap_defaults );

```

The configuration data has a filter available, so individual components or the entire config can be overridden from a plugin or child theme. To modify this data after setup, do something like this:

```
add_filter('rootstrap/config', 'my_rootstrap_data_filter' );
function my_rootstrap_data_filter( $config ) {
    $config['defaults']['my_custom_setting'] = 'my value';
    return $config;
}

```

Configuration data can also be read in from an external file. 

Here is an example of importing a PHP file that returns the data as an array. 

```
$rootstrap_config = include( get_theme_file_path( 'app/rootstrap-config.php' ) );
Rootstrap\set_config($rootstrap_config);

```

Here is an idea of what that file would look like:

```
$rootstrap_settings = [];

$rootstrap_settings['devices'] = [
    // device data here
];
// etc

return $rootstrap_settings;

```

If using a json file you would load the config like so:

```
$json = file_get_contents($json_path);
$rootstrap_config = json_decode($json);
Rootstrap\set_config($rootstrap_config);
```