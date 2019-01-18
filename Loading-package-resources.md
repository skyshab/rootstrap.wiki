There are a few javascript and css files needed for rootstrap in the customizer interface. There are two options for doing this. 

By default, the scripts and styles aren't loaded. To load the files automatically, you can set the resources uri using a filter;

```
add_action( 'init', function(){
    add_filter( 'rootstrap/resources/location', function(){
        return get_template_directory_uri() . '/vendor/skyshab/rootstrap/resources';
    });
});
```

If you would rather include these in with the rest of your theme resources, you will need to add the following scripts and styles, located in the 'resources' directory inside the package, to your build scripts. 

1) customize-control.js 
2) customize-preview.js
3) customize-control.css

If you do go that route, you will also need to add the following when you enqueue your customize-control script:

```
use function Rootstrap\Modules\Screens\get_devices_array;
wp_localize_script( 'your-customize-control-script', 'rootstrapData', get_devices_array() );
```     
These resources are all loaded in the context of the customizer, so there's probably little to be gained by manually including the resources this way. 

