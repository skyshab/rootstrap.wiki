Much of the functionality of Rootstrap depends on configuration data that is defined via hooks and filters. 

At the bare minimum, you need to provide the location of the Rootstrap resources directory within your app so the javascript files can be enqueued. You can add this using the 'rootstrap/resources/location' filter. 

```
add_action( 'init', function(){
    add_filter( 'rootstrap/resources/location', function(){
        return get_template_directory_uri() . '/vendor/skyshab/rootstrap/resources';
    });
});
```

Hooks and filters are also available for providing registration data to the various modules within Rootstrap, such as devices, screens, and customizer defaults. See the individual wiki pages for each module for more information

