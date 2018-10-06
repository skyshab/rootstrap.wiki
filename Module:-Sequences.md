The Sequences module allows you to add a navigation bar with arrows to the top of customizer sections. 
It includes options to show or hide the sections in the panel, reverse the order of the navigation direction, display prev/next labels, and add a preview device trigger. 


To create a new section sequence:

```
/* Define our sections and controls */

$wp_customize->add_section( 'my_section', array(
    'title' => esc_html__( 'My Section', 'theme' ),
    'panel' => 'my_panel'
));

    $wp_customize->add_setting( 'my_section_setting', array(
        'sanitize_callback' => 'sanitize_text_field',
        'transport' => 'postMessage',
    ));

    $wp_customize->add_control( 'my_section_setting', array(
        'label' => esc_html__( 'My Setting Label', 'theme' ),
        'section' => 'my_section',
        'type' => 'text',
    ));

$wp_customize->add_section( 'my_other_section', array(
    'title' => esc_html__( 'My Other Section', 'theme' ),
    'panel' => 'my_panel'
));

    $wp_customize->add_setting( 'my_other_section_setting', array(
        'sanitize_callback' => 'sanitize_text_field',
        'transport' => 'postMessage',
    ));

    $wp_customize->add_control( 'my_other_section_setting', array(
        'label' => esc_html__( 'My Other Setting Label', 'theme' ),
        'section' => 'my_other_section',
        'type' => 'text',
    ));

$wp_customize->add_section( 'my_final_section', array(
    'title' => esc_html__( 'My Final Section', 'theme' ),
    'panel' => 'my_panel'
));

    $wp_customize->add_setting( 'my_final_section_setting', array(
        'sanitize_callback' => 'sanitize_text_field',
        'transport' => 'postMessage',
    ));

    $wp_customize->add_control( 'my_final_section_setting', array(
        'label' => esc_html__( 'My Final Setting Label', 'theme' ),
        'section' => 'my_final_section',
        'type' => 'text',
    ));


/* Create the Sequence */

sequence( $wp_customize, [
    'sections' => [
        'my_section' => [ 'device' => 'desktop' ],
	'my_other_section' => [ 'hide' => true, 'device' => 'tablet' ],
	'my_final_section' => [ 'hide' => true, 'device' => 'mobile' ]		
    ],
    'reverse' => false,
    'previous' => __("PREV", 'my_theme'),
    'next' => __("NEXT", 'my_theme')
]);	

```
The key for each section in the sections array is the section id that you want to be in the sequence group.

The 'hide' value is a boolean that determines if the section is visible in the panel.

If a 'device' is assigned, it will be activated in the device preview when the section is opened. This is optional. Sequence sections that are bound to a device will show the device icon in the title section of the customizer control panel. 

By default, the navigation is oriented such that the "next" navigation is on the right and the "previous" on the left. This order can be reversed by defining "reverse" as true.

The sequence navigation bar has arrows for navigating through the sequence. To add a 'previous' and 'next' label, define these values in the array. 



