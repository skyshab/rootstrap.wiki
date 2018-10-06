Rootstrap is a collection of tools for use when implementing the WordPress Customize API in your theme or plugin. Certain project variables can be defined within a config file and utilized when creating customizer sections and controls or rendering out the related styles. 

## Installation

Rootstrap can be installed via Composer. This is the preferred method, as it also handles class autoloading. If you install with git clone or manual download, you will need to provide your own autoloading class using the PSR-4 specification or compatible. 

Use the following command from your command line to install the package.

```
composer require skyshab/rootstrap
```

## Load Rootstrap resources

By default the scripts and styles required for Rootstrap functionality in the customizer are not loaded. You can include them with your project build tools, or define the uri to the Rootstrap resources directory and they will be loaded automatically.

For more detailed information on this, read [Loading package resources](https://github.com/skyshab/rootstrap/wiki/Loading-package-resources)

## Define Rootstrap config

Most of the features of Rootstrap are dependent on configuration data used by the modules for devices and customizer defaults. 

To learn more and see examples of configuring Rootstrap see [Configure Rootstrap data](https://github.com/skyshab/rootstrap/wiki/Configure-Rootstrap-data)

## Using the Rootstrap tools in your project

Most of the tools Rootstrap provides are implemented either when creating your customizer sections, settings and controls, or when rendering the styles from the customizer settings on the front end. 

To see what functionality is available, see the wiki pages for each module.

* [Module: Devices](https://github.com/skyshab/rootstrap/wiki/Module:-Devices)
* [Module: Screens](https://github.com/skyshab/rootstrap/wiki/Module:-Screens)
* [Module: Styles](https://github.com/skyshab/rootstrap/wiki/Module:-Styles)
* [Module: Tabs](https://github.com/skyshab/rootstrap/wiki/Module:-Tabs)
* [Module: Sequences](https://github.com/skyshab/rootstrap/wiki/Module:-Sequences)
* [Module: Customize-Defaults](https://github.com/skyshab/rootstrap/wiki/Module:-Customize-Defaults)
* [Module: Post-Customizer](https://github.com/skyshab/rootstrap/wiki/Module:-Post-Customizer)

To see a quick screencast of the devices, tabs and section sequences in action: https://youtu.be/htPsjFDnnXQ
