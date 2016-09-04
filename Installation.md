Begin by installing the package through Composer.

```
composer require caffeinated/modules
```

Or add it directly in your `composer.json`:
```
"require": {
    # Other packages
    "caffeinated/modules": "^4.0"
}
```
And then run `composer update`. If you are upgrading from version ~2.0 to ^3.0 you will need to run `module:optimize` after update the package.

Once this operation is complete, simply add both the service provider and facade classes to your project's `config/app.php` file:

#### Service Provider
```php
Caffeinated\Modules\ModulesServiceProvider::class,
```

#### Facade
```php
'Module' => Caffeinated\Modules\Facades\Module::class,
```

And that's it! With your coffee in reach, start building out some awesome modules!
