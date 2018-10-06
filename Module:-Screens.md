Screens represent the responsive breakpoints that a website uses to determine when 
changes occur with layouts, components and other styles. Screens are generated from
the registered devices into all possible combinations, but custom screens can also
be defined. Screens can then have styles associated with them and output when needed. 


Screens are initially generated from the devices set in the config. For example, if you 
had "mobile," "tablet" and "desktop" devices, you would have the following screens available:

* mobile
* tablet
* desktop
* mobile-tablet
* tablet-and-up
* tablet-and-under

You can also register custom screens. To add a custom screen:

```
use function Rootstrap\Modules\Screens\add_screen;

add_screen( 'my-custom-screen', [
    'min' => '400px',
    'max' => '1200px'
]);

```

To get a registered screen:

```
use function Rootstrap\Modules\Screens\get_screen;

$my_screen = get_screen('my-custom-screen');
$screen_min = $my_screen->min();
$screen_max = $my_screen->max();

```

Screens are used when generating styles or creating tabs and sequences. See the respective module page for more information on using the screens once they are defined. 
