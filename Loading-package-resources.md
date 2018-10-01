There are a few javascript and css files needed for rootstrap in the customizer interface. There are two options for doing this. 

By default, the scripts and styles aren't loaded. If you would like to include these in with the rest of your theme resources, you will need to add the following scripts and styles, located in the 'resources' directory inside the package, to your build scripts. 

1) customize-control.js 
2) customize-preview.js
3) customize-control.css

If you do go that route, you will also need to add the following when you enqueue your customize-control script:

```
use function Rootstrap\Modules\Screens\get_devices_array;
wp_localize_script( 'your-customize-control-script', 'rootstrapDevices', get_devices_array() );
'''     


To load the files automatically, you can set the resources uri on the main rootstrap object. This can be done with the Rootstrap\set_resources_uri() function. This function accepts the uri to the resources directory in the rootstrap package as a parameter. 

'''
$rootstrap_resources = get_template_directory_uri() . '/vendor/skyshab/rootstrap/resources';
Rootstrap\set_resources_uri( $rootstrap_resources );
'''
