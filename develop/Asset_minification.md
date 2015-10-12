# Asset minification
This theme comes with a command-line tool that minifies and concatenates js and 
css files. This tool is build using [Grunt JavaScript task runner](http://gruntjs.com/).

## Installation
Before using it for the first time, you have to install all the dependencies. If 
not already done, you should install [npm](https://npmjs.org/), the Node.js
package manager. Then you can install Grunt CLI :

`npm install -g grunt-cli`

And finally, install the node modules that this theme requires :

`npm install`

##  Create minified assets
To launch the minification and concatednation task, simply run the following 
comand in the theme directory :

`grunt`

This command will create `cssbuild.php` and `jsbuild.php` files in the `build` 
directory and the minified assets in `js` and `css` directories. The names of 
the files reflect their content (using md5 hash), so each time something is 
modified the name changes and browser cache is invalidated. `php` files are here 
to tell the correct asset files names to WordPress.

## Make the theme load minified assets

By default, the theme will use non-minified assets. To enable minified assets, 
add the following lines to the `wp-config.php` file :

```php
define('SCRIPT_DEBUG', false);
define('CSS_DEBUG', false);
```

Make sure that minified assets exists or the theme will load the non-minified 
assets. Note that defining `SCRIPT_DEBUG` will also have an effect on WordPress 
core assets : a `true` value will load the non-minified versions when available.

