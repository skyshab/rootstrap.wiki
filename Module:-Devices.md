In the WordPress customizer, there are three device buttons for the Customize Preview: 
mobile, tablet and desktop. The screens module lets you easily register new devices to 
the Customizer Control bar, and set the minimum and maximum customize preview screen 
widths for each device. 


To register devices, use the 'rootstrap/register/devices' action: 

```
add_action( 'rootstrap/register/devices', 'add_my_devices' );

// the $devices object is passed in
function add_my_devices( $devices ) {

    $devices->add( 'mobile', [
        'min' => '',
        'max' => '767px',
        'icon' => '"\\f470"',
        'preview_width' => '375px',
        'preview_height' => '677px'
    ]);

    $devices->add( 'tablet', [
        'min' => '768px',
        'max' => '1024px',
        'icon' => '"\\f471"',
        'preview_width' => '768px',
        'preview_height' => '100%'
    ]);

    $devices->add( 'desktop', [
        'min' => '1025px',
        'max' => '',
        'icon' => '"\\f472"',
        'preview_width' => '100%',
        'preview_height' => '100%'
    ]);
}

```
The above example shows the default devices that are added when instantiating Rootstrap. To modify the settings of any of the defaults, remove the device and then add your own version using the same name. 

Registered Devices will also be used to generate Screens for adding styles to.

[Read about Screens](https://github.com/skyshab/rootstrap/wiki/Module:-Screens)

[Read about Styles](https://github.com/skyshab/rootstrap/wiki/Module:-Styles)
