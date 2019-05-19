Rootstrap is a collection of tools for use when implementing the WordPress Customize API in your theme. 

## Installation

Rootstrap can be installed via Composer. This is the preferred method, as it also handles class autoloading. If you install with git clone or manual download, you will need to provide your own autoloading class using the PSR-4 specification or compatible. 

Use the following command from your command line to install the package.

```
composer require skyshab/rootstrap
```

## Using Rootstrap in your project

Somewhere in your theme, you will want to instantiate and boot Rootstrap. This needs to happen at "after_setup_theme" at the latest. 

```
use Rootstrap\Rootstrap;

$rootstrap = new Rootstrap();
$rootstrap->boot();
```
Rootstrap contains a few scripts and styles that are loaded in the customizer. Rootstrap will assume a location of "your-theme/vendor" unless explicitly defined when creating the Rootstrap object. 

A custom vendor folder location can be passed in when creating the Rootstrap object. 

```
use Rootstrap\Rootstrap;

$custom_vendor_path = get_template_directory_uri() . '/my/custom/vendor/path'
$rootstrap = new Rootstrap($custom_vendor_path);
$rootstrap->boot();
```

Read more about using and configuring Rootstrap's core modules:

* [Module: Devices](https://github.com/skyshab/rootstrap/wiki/Module:-Devices)
* [Module: Screens](https://github.com/skyshab/rootstrap/wiki/Module:-Screens)
* [Module: Styles](https://github.com/skyshab/rootstrap/wiki/Module:-Styles)

## Additional extensions

There are also additional packages for Rootstrap to extend the core functionality even more. 

[Rootstrap Customize](https://github.com/skyshab/rootstrap-customize)

[Rootstrap Customize Defaults](https://github.com/skyshab/rootstrap-customize-defaults)