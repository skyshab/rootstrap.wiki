Rootstrap is a collection of tools for use when implementing the WordPress Customize API in your theme. 

## Installation

Rootstrap can be installed via Composer. This is the preferred method, as it also handles class autoloading. If you install with git clone or manual download, you will need to provide your own autoloading class using the PSR-4 specification or compatible. 

Use the following command from your command line to install the package.

```
composer require skyshab/rootstrap
```

## Load Rootstrap resources

Rootstrap contains a few scripts and styles that are loaded in the customizer. Rootstrap will assume a location of "your-theme/vendor" unless explicitly defined when creating the Rootstrap object. 

For more detailed information on this, read [Loading package resources](https://github.com/skyshab/rootstrap/wiki/Loading-package-resources)

## Define Rootstrap config

Rootstrap has default values for devices and their dimensions. However, custom values can also be supplied to configure your site's responsive breakpoints.

To learn more and see examples of configuring Rootstrap see [Configure Rootstrap data](https://github.com/skyshab/rootstrap/wiki/Configure-Rootstrap-data)

## Using the Rootstrap tools in your project

Read more about using and configuring Rootstrap's core modules:

* [Module: Devices](https://github.com/skyshab/rootstrap/wiki/Module:-Devices)
* [Module: Screens](https://github.com/skyshab/rootstrap/wiki/Module:-Screens)
* [Module: Styles](https://github.com/skyshab/rootstrap/wiki/Module:-Styles)
