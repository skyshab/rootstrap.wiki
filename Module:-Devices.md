In the WordPress customizer, there are three device buttons for the Customize Preview: 
mobile, tablet and desktop. The screens module lets you easily register new devices to 
the Customizer Control bar, and set the minimum and maximum screen widths for each device. 

Devices are defined in the config file. See [this wiki page](https://github.com/skyshab/rootstrap/wiki/Configure-Rootstrap-data) to learn how to configure the devices.


Each device can have a minimum or maximum width specified. You can also set the markup for the icon that is used in the customizer preview devices bar. The default font for these devices is dashicons, and this markup will be applied to the device button styles. 

To get an array of all registered devices:

```
$device_array = Rootstrap\Modules\Screens\get_devices_array();

```

To get a single device object:

```
use function Rootstrap\Modules\Screens\get_device;

$my_device = get_device( 'tablet' );
$min_width = $my_device->min();
$max_width = $my_device->max();
$device_icon = $my_device->icon();

```

Devices can also be added in your application:

```
use function Rootstrap\Modules\Screens\add_device;

add_device( 'my-custom-device', [
    'min' => '400px',
    'max' => '1200px',
    'icon' => '"\\f547"'
]);

```

