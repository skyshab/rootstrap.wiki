Example of binding Rootstrap within a Hybrid\Tools\ServiceProvider class. 

```
<?php
use Hybrid\Tools\ServiceProvider;
use Rootstrap\Rootstrap;

/**
 * Rootstrap service provider.
 *
 * @since  1.0.0
 * @access public
 */
class RootstrapProvider extends ServiceProvider {

    /**
     * Register classes and bind to the container
     *
     * @since  1.0.0
     * @access public
     * @return void
     */
    public function register() {

        /**
         * Rootstrap Core
         */
        $this->app->singleton( 'rootstrap', 
            new Rootstrap() 
        );     
    }

    /**
     * Boot Modules
     *
     * @since  1.0.0
     * @access public
     * @return void
     */
    public function boot() {
        $this->app->resolve('rootstrap')->boot();
    }
}

```
In addition to providing action hooks for other Rootstrap modules to hook into, Rootstrap also provides a function for getting the URI path to the vendor directory. This function is used by other modules for loading CSS or JS resources. 

Rootstrap assumes the vendor directory is in the theme root. If this is not the case in a project, an alternate path can defined when instantiating Rootstrap using the `setVendorPath()` method.

Here is an example of defining a different vendor path inside a service provider:

```
<?php
use Hybrid\Tools\ServiceProvider;
use Rootstrap\Rootstrap;

/**
 * Rootstrap service provider.
 *
 * @since  1.0.0
 * @access public
 */
class RootstrapProvider extends ServiceProvider {

    /**
     * Register classes and bind to the container
     *
     * @since  1.0.0
     * @access public
     * @return void
     */
    public function register() {

        /**
         * Rootstrap Core with custom vendor path
         */
        $this->app->singleton( 'rootstrap', 
            $rootstrap = new Rootstrap();
            $rootstrap->setVendorPath(get_template_directory_uri() . '/custom/vendor');
            return $rootstrap;
        );     
    }
}

```