Release Notes
=============

- [Caffeinated Modules 1.1](#1.1)
- [Caffeinated Modules 1.0](#1.0)

Caffeinated Modules 1.1
-----------------------
Caffeinated Modules 1.1 added a critical bug fix to the way module routes are registered. If you are upgrading from 1.0, you'll need to update the following `use` statement within your module's `Providers/RouteServiceProvider.php` file:

```php
use Illuminate\Foundation\Support\Providers\RouteServiceProvider as ServiceProvider;
```

to

```php
use Caffeinated\Modules\Providers\RouteServiceProvider as ServiceProvider;
```

Caffeinated Modules 1.0
-----------------------
Caffeinated Modules 1.0 is the first stable release of the package.
