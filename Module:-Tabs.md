The Tabs module allows you to create a tabbed interface within sections in the customizer control panel. 
There is also the option to add a preview device trigger when opening a tab. 


To create a new tab group:

```
/* Define our sections and controls */

$manager->add_section( 'my_section', array(
    'title' => esc_html__( 'My Section', 'theme' ),
    'panel' => 'my_panel'
));

    $manager->add_setting( 'my_section_setting', array(
        'sanitize_callback' => 'sanitize_text_field',
        'transport' => 'postMessage',
    ));

    $manager->add_control( 'my_section_setting', array(
        'label' => esc_html__( 'My Setting Label', 'theme' ),
        'section' => 'my_section',
        'type' => 'text',
    ));

$manager->add_section( 'my_other_section', array(
    'title' => esc_html__( 'My Other Section', 'theme' ),
    'panel' => 'my_panel'
));

    $manager->add_setting( 'my_other_section_setting', array(
        'sanitize_callback' => 'sanitize_text_field',
        'transport' => 'postMessage',
    ));

    $manager->add_control( 'my_other_section_setting', array(
        'label' => esc_html__( 'My Other Setting Label', 'theme' ),
        'section' => 'my_other_section',
        'type' => 'text',
    ));

/* Create the tabs */

tabs( $manager, [
    'title' => esc_html__( 'My Tabs Title', 'taproot' ),
    'panel' => 'general_settings',
    'tabs' => [
        'my_section' => [
            'label' => 'Tab 1',
            'device' => 'desktop'
        ],
        'my_other_section' => [
            'label' => 'Tab 2',
            'device' => 'tablet'
        ],				
    ],
]);

```
The key for each tab in the tabs array is the section id that you want to be in the tab group. The first tab defined in the tabs array will be visible in the panel, while the proceeding tabs will be hidden until opening the tab. 

The 'title' value will show at the top of the customizer panel for all tabs. If not defined, the title of the first tab section will be used.

The tabs 'label' is the text that displays inside the tab. There's limited space for tabs, so keep this brief.

The 'device' assigned will activate the device preview when the tab is clicked to open. This is optional.