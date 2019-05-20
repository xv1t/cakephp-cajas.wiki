# Composer
```bash
composer require --dev "xv1t/cakephp-cajas"
```
# Install node.js
For the checking syntax need a `nodejs`

# Load plugin
```bash
bin/cake plugin load "Cajas"
```

Check avialable command for plugin run `bin/cake` and find `cajas` line. Thats ok!

Example return of `bin/cake`
```bash
No command provided. Choose one of the available commands.

Current Paths:

* app:  src/
* root: /.../my_app_name/
* core: /.../my_app_name/vendor/cakephp/cakephp/

Available Commands:

- bake
- benchmark
- cache
- cajas
- compile
- completion
- console
- whitespace
- help
- i18n
- migrations
- orm_cache
- plugin
- pole
- routes
- schema_cache
- server
- version
```

# Activate Helper
In the `View/AppView.php` in the function `initialize`
```php
    public function initialize()
    {
        
        $this->loadHelper('Cajas.Cajas');
    }
```

# Create js files
Add to your project files for, for example
```
Template/
  Element/
    navbar.ctp
    navbar.ctp.js
  Users/
    index.ctp
    index.ctp.js
    edit.ctp
    edit.ctp.js
```
# Build main js files
Manualy execute^
```bash
bin/cake cajas "build"
```

After build in the `webroot` directory you can see the files:
```
src\
webroot\
  js\
    cajas.js
    cajas.test.js
```

# Daemon watch for changing js files
For the rapid development run a daemon.

For daemon need a package `inotify-tools` in the your linux os

Run daemon in the new console from project dir
```bash
vendor/xv1t/cakephp-cajas/bin/cajas_daemon
```
This daemon automatically run `cajax build` procedure after the all changes in the `*.js` files.

Daemon automatically update files
```
    cajas.js
    cajas.test.js
```

For stop daemon press `Ctrl+C` in the console
