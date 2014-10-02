The Caffeinated Modules package comes with a handful of Artisan commands to make creating and managing modules easy.

- [`module:disable`](#moduledisable-module)
- [`module:enable`](#moduleenable-module)
- [`module:make`](#modulemake-module)
- [`module:make-migration`](#modulemake-migration-module-table)

---

#### module:disable [MODULE]
Disable a module. Disabling a module ensures it is not loaded during the boot process of your application.

##### Parameters
- [MODULE] - Module slug

##### Example
```
php artisan module:disable blog
```

---

#### module:enable [MODULE]
Enable a module.

##### Parameters
- [MODULE] - Module slug

##### Example
```
php artisan module:enable blog
```

---

#### module:make [MODULE]
Generate a new module. This will generate all the necessary folders and files needed to bootstrap your new module. The new module will be automatically enabled and work out of the box.

##### Parameters
- [MODULE] - Module slug

##### Example
```
php artisan module:make blog
```

---

#### module:make-migration [MODULE] [TABLE]
Create a new module migration file.

##### Parameters
- [MODULE] - Module slug
- [TABLE] - Table to be created by migration file

##### Example
```
php artisan module:make-migration blog posts
```