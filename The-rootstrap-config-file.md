At the core of Rootstrap is the Rootstrap config file. In this file, you define configuration data for the various modules that make up Rootstrap. This includes preview device information and customizer control defaults. 

This file can be created in either PHP or JSON, and is passed in as a PHP array when instantiating the Rootstrap class. 

This is an example of importing a PHP file that returns the data as an array. 

`$rootstrap_config = include( get_theme_file_path( 'app/rootstrap-config.php' ) );`
`Rootstrap\set_config($rootstrap_config);`

Here is an idea of what that file would look like:

`$rootstrap_settings = [];`

    `$rootstrap_devices = [`
       `'mobile' = [`
            `'min' => '',`
            `'max' => '767px',`
            `'icon' => '"\\f470"'`
        `],`
        `'tablet' = [`
            `'min' => '768px',`
            `'max' => '980px',`
            `'icon' => '"\\f471"'`
        `],`
        `'desktop' = [`
            `'min' => '980px',`
            `'max' => '',`
            `'icon' => '"\\f472"'`
        `]`
    `];`

    `$rootstrap_settings['devices'] = $rootstrap_devices;`

`return $rootstrap_settings;`

Is using json you would load the config like so:

`$json = file_get_contents($json_path);`
`$rootstrap_config = json_decode($json);`
`Rootstrap\set_config($rootstrap_config);`