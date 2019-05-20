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
# Update your layout
Update file `Template/Layout/default.ctp`

Insert code in the `<head>` section
```php
    <?= $this->Html->script('cajas') ?>
    <?= $this->Html->script('cajas.test') ?>
```

Add to layout code after the `</body>`
```php
<script><?= $this->fetch('cajas_after_script'); ?></script>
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

Example success return out from build
```
Check files
---------------------------------------------------------------
Syntax OK: [Template/Element/element1.ctp.js]
Syntax OK: [Template/Element/Flash/default.ctp.js]
Syntax OK: [Template/Users/edit.ctp.js]
Syntax OK: [Template/Users/index.ctp.js]
Syntax OK: [Template/Users/edit.ctp.test.js]

Build
---------------------------------------------------------------
Syntax OK: [/srv/data0/projects/it/docker/test03/php/my_app_name/tmp/cache/cajas/build/cajas.js]
Syntax OK: [/srv/data0/projects/it/docker/test03/php/my_app_name/tmp/cache/cajas/build/cajas.test.js]
Write prod files
2019-05-20T09:36:21+00:00: Build OK
```

Example return with Syntax error in the file `edit.ctp.js`
```
Check files
---------------------------------------------------------------
Syntax OK: [Template/Element/element1.ctp.js]
Syntax OK: [Template/Element/Flash/default.ctp.js]
Syntax OK: [Template/Users/edit.ctp.js]
Syntax OK: [Template/Users/index.ctp.js]
Syntax OK: [Template/Users/edit.ctp.test.js]

Build
---------------------------------------------------------------
Syntax OK: [/srv/data0/projects/it/docker/test03/php/my_app_name/tmp/cache/cajas/build/cajas.js]
Syntax OK: [/srv/data0/projects/it/docker/test03/php/my_app_name/tmp/cache/cajas/build/cajas.test.js]
Write prod files
2019-05-20T09:36:21+00:00: Build OK
vt@rec:/srv/data0/projects/it/docker/test03/php/my_app_name$ cake cajas build
Check files
---------------------------------------------------------------
Syntax OK: [Template/Element/element1.ctp.js]
Syntax OK: [Template/Element/Flash/default.ctp.js]
/srv/data0/projects/it/docker/test03/php/my_app_name/src/Template/Users/edit.ctp.js:5
    [1,23,4565,76,20;
                    ^

SyntaxError: Unexpected token ;
    at checkScriptSyntax (bootstrap_node.js:488:5)
    at startup (bootstrap_node.js:179:11)
    at bootstrap_node.js:609:3
Syntax ERROR [Template/Users/edit.ctp.js]
Aborted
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
