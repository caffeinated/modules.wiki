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
And then run `composer update`.

Once this operation is complete, simply add both the service provider and facade classes to your project's `config/app.php` file:

#### Service Provider
```php
Caffeinated\Modules\ModulesServiceProvider::class,
```

#### Facade
```php
'Module' => Caffeinated\Modules\Facades\Module::class,
```

#### Upgrade Notes
##### Version ~2.0 to ~3.0
You will need to run `php artisan module:optimize` after update the package.

##### Version ~3.0 to ^4.0
You will need to delete `storage/app/modules.json` and run `php artisan module:optimize` to regenerate the `modules.json` file with new values.

And that's it! With your coffee in reach, start building out some awesome modules!
