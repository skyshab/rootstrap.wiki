Rootstrap is a collection of tools for use when implementing the WordPress Customize API in your theme or plugin. Certain project variables can be defined within a config file and utilized when creating customizer sections and controls or rendering out the related styles. 

## Installation

Rootstrap can be installed via Composer. This is the preferred method, as it also handles class autoloading. If you install with git clone or manual download, you will need to provide your own autoloading class using the PSR-4 specification or compatible. 

Use the following command from your command line to install the package.

```
composer require skyshab/rootstrap
```

## Load Rootstrap resources

By default the scripts and styles required for Rootstrap functionality in the customizer are not loaded. You can include them with your project build tools, or define the uri to the Rootstrap resources directory and they will be loaded automatically.

For more detailed information on this, see [https://github.com/skyshab/rootstrap/wiki/Loading-package-resources](https://github.com/skyshab/rootstrap/wiki/Loading-package-resources)

## Create and Load a Rootstrap config file

A config file can be read into Rootstrap to set customizer preview devices and customizer control defaults. 

To learn more and see examples of a config file, see [https://github.com/skyshab/rootstrap/wiki/Create-a-config-file](https://github.com/skyshab/rootstrap/wiki/Create-a-config-file)

## Using the Rootstrap tools in your project

Most of the tools Rootstrap provides are implemented either when creating your customizer sections, settings and controls, or when rendering the styles from the customizer settings on the front end. 

To see what functionality is available, see the wiki pages for each module.

* [Module: Screens](https://github.com/skyshab/rootstrap/wiki/Module:-Screens)
* [Module: Styles](https://github.com/skyshab/rootstrap/wiki/Module:-Styles)
* [Module: Tabs](https://github.com/skyshab/rootstrap/wiki/Module:-Tabs)
* [Module: Sequences](https://github.com/skyshab/rootstrap/wiki/Module:-Sequences)
* [Module: Customize-Defaults](https://github.com/skyshab/rootstrap/wiki/Module:-Customize-Defaults)
* [Module: Post-Customizer](https://github.com/skyshab/rootstrap/wiki/Module:-Post-Customizer)
