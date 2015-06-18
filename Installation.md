Installation
============
Begin by installing the package through Composer. Depending on what version of Laravel you are using (5.0 or 5.1), you'll want to pull in the `~1.0` or `~2.0` release, respectively:

#### Laravel 5.0.x
```
composer require caffeinated/modules=~1.0
```

#### Laravel 5.1.x
```
composer require caffeinated/modules=~2.0
```

Once this operation is complete, simply add both the service provider and facade classes to your project's `config/app.php` file:

#### Laravel 5.0.x
##### Service Provider
```php
'Caffeinated\Modules\ModulesServiceProvider',
```

##### Facade
```php
'Module' => 'Caffeinated\Modules\Facades\Module',
```

#### Laravel 5.1.x
##### Service Provider
```php
Caffeinated\Modules\ModulesServiceProvider::class,
```

##### Facade
```php
'Module' => Caffeinated\Modules\Facades\Module::class,
```

And that's it! With your coffee in reach, start building out some awesome modules!
