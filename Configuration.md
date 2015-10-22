Configuration
=============
Caffeinated Modules comes bundled with a config file that you may publish and customize.

Publishing The Config File
--------------------------
To publish the bundled config file, simply run Laravel's `vendor:publish` Artisan command:

```
php artisan vendor:publish
```

This will copy the bundled config file to `config/modules.php`.

You can specify the group tag when publishing the config file using this command:

```
php artisan vendor:publish --tag=config
```

Configuration Options
---------------------

### Path to Modules
You may define the path where you'd like to store your modules.

```php
'path' => app_path('Modules'),
```

### Module's Base Namespace
Define the base namespace for your modules.

```php
'namespace' => 'App\Modules\\'
```

> **Note:** Be sure to update this path if you move your modules to another directory.

### To move modules folder.
* Change configuration above.
* Add auto load namespace match folder in **composer.json** file. For example: `"Modules\\": "modules/"`. This will be move modules folder to Laravel base path.
* Run command `composer dump-autoload` in where **composer.json** installed.