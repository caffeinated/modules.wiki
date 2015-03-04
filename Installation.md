Installation
============
Begin by installing the package through Composer. Simply add the following to your `composer.json` **require** config array, and run `composer update`:

```
"caffeinated/modules": "~1.0@dev"
```

Once this operation is complete, simply add both the service provider and facade classes to your project's `config/app.php` file.

## Service Provider

```php
'Caffeinated\Modules\ModulesServiceProvider'
```

## Facade

```php
'Module' => 'Caffeinated\Modules\Facades\Module'
```

And that's it! With your coffee in reach, start building out some awesome modules!
