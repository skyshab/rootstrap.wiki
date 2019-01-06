Rootstrap includes a custom version of the "get_theme_mod" function. The default get_theme_mod function that ships with WordPress is a bit limited in that it contains a single filter to process the value, with no way to filter the value and fallback separately. 

Our version of get_theme_mod contains three filters. 

The first can be used to override the value, no matter what the stored value or fallback is. This filter is used by the "Post Mod" module to override the style overrides rendered on single post types that post mod support has been enabled for. 

The filter for this, replacing {$id} with the customizer setting id: 
"rootstrap/mods/{$id}/value"


The next filter can be used to override the fallback value for when there is not a value saved for the customizer setting. This filter is used by the "Customizer Defaults" module to add our registered defaults as fallbacks for the settings when the values are being rendered. 

The filter for this, replacing {$id} with the customizer setting id: 
"rootstrap/mods/{$id}/default"

The final filter is for a boolean that determines whether the value should be rendered if it matches the registered default. This is useful when your default styles are included in your main CSS file, and there's no need to render them since they are already defined. On the flip side, if you change the default from a child theme, you can opt to render the default styles anyway. This allows the child theme to redefine the defaults without having to add the modified default CSS in its stylesheet. By default, our function will not render the value if it is set as the default. 

The filter for this, replacing {$id} with the customizer setting id: 
"rootstrap/mods/{$id}/render"

Using the function. 

To use the custom get_theme_mod function, you can either import it at the top of your file like so:

```
use function Rootstrap\get_theme_mod;
```

Or just add the namespace when calling the function:

```
$value = Rootstrap\get_theme_mod('my-setting-id');
```

While our custom function can actually take three parameters, it is implemented much like the original. 

The first parameter is the customizer setting id. 

If you pass in a string for the second parameter, it will be used as the fallback if no value is saved for the setting. 

```
$value = get_theme_mod('my-setting-id', 'my fallback value' );
```

However, if a boolean is passed in, it will be used as the "render" switch instead. This allows you to decide whether to render the value when it is the default right when calling the function. 

```
$value = get_theme_mod('my-setting-id', true );

```
So, in the above example, if we have registered a default of '1em' for the customizer setting 'my-setting-id', and the value has been saved as '1em' or there is no value set yet, it will still return "1em". 

