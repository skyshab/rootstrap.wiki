  In the WordPress customizer, there are three device buttons for the Customize Preview: 
  mobile, tablet and desktop. The screens module lets you easily register new devices to 
  the Customizer Control bar, and set the minimum and maximum screen widths for each device. 

  Screens represent the responsive breakpoints that a website uses to determine when 
  changes occur with layouts, components and other styles. Screens are generated from
  the registered devices into all possible combinations, but custom screens can also
  be defined. Screens can then have styles associated with them and output when needed. 

  Devices are defined in the config file. Here is an example of how you might define this:

```
$rootstrap_settings = [];

$rootstrap_devices['devices'] = [
    'mobile' => [
        'min' => '',
        'max' => '767px',
        'icon' => '"\\f470"'    
    ],
    'tablet' => [
        'min' => '768px',
        'max' => '980px',
        'icon' => '"\\f471"'    
    ],
    'desktop' => [
        'min' => '981px',
        'max' => '',
        'icon' => '"\\f472"'    
    ]
];

return $rootstrap_settings;

```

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
 
Screens represent all possible combinations of devices. For example, if you had "mobile," "tablet" and "desktop" devices, you would have the following screens available:

* mobile
* tablet
* desktop
* mobile-tablet
* tablet-and-up
* tablet-and-under

To add a custom screen:

```
use function Rootstrap\Modules\Screens\add_screen;

add_screen( 'my-custom-screen', [
    'min' => '400px',
    'max' => '1200px'
]);

```
Screens only accept a 'min' and 'max' value, and have no icons associated with them. 


To get a registered screen:

```
use function Rootstrap\Modules\Screens\get_screen;

$my_screen = get_screen('my-custom-screen');
$screen_min = $my_screen->min();
$screen_max = $my_screen->max();

```

Screens are most often used when generating styles. See the Styles Module page for more information on use. 
