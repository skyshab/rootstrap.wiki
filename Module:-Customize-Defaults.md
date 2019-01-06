The Customize Defaults module allows you to define the default values used by the customizer controls. The values defined here can also be used when rendering styles/settings on the front end. 

Normally, when setting a customizer control default, you would need to make sure this same value is specified somewhere in the project CSS. Having these values defined in the config file allows you to handle both aspects at once. 

This is perfect for child themes, which can provide an override for the defaults. 

## Defining defaults in the config file

The defaults can be set in the configuration file like so:

```
$rootstrap_settings = [];

$rootstrap_settings['defaults'] = [
    "background_color" => "#f06a2e",
    "font_color" => "black",
    "heading_color" => "cyan"
];

return $rootstrap_settings;
```

The key in the "defaults" array is the customizer setting id, and the value is the default value you would like to use. 