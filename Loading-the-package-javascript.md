There are a few javascript and css files needed for rootstrap in the customizer interface. There are two options for doing this. 

By default, the scripts and styles aren't loaded. To load the files automatically, you can set the resources uri on the main rootstrap object. This can be done with the Rootstrap\set_resources_uri() function. This function accepts the uri to the resources directory in the rootstrap package as a parameter. 

`$rootstrap_resources = get_template_directory_uri() . '/vendor/skyshab/rootstrap/resources';`
`Rootstrap\set_resources_uri( $rootstrap_resources );`

