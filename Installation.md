Begin by installing the package through Composer.

```
composer require caffeinated/modules=~2.0
```

Once this operation is complete, simply add both the service provider and facade classes to your project's `config/app.php` file:

```

#### Service Provider
```php
Caffeinated\Modules\ModulesServiceProvider::class,
```

#### Facade
```php
'Module' => Caffeinated\Modules\Facades\Module::class,
```

And that's it! With your coffee in reach, start building out some awesome modules!
