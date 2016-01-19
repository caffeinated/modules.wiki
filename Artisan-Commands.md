The Caffeinated Modules package comes with a handful of Artisan commands to make creating and managing modules easy.

- [`module:disable`](#moduledisable-module)
- [`module:enable`](#moduleenable-module)
- [`module:list`](#modulelist)
- [`module:make`](#modulemake-module)
- [`module:make:migration`](#modulemakemigration-module-table)
- [`module:make:request`](#modulemakerequest-module-name)
- [`module:make:controller`](#modulemakecontroller-module-name)
- [`module:migrate`](#modulemigrate-module)
- [`module:migrate:refresh`](#modulemigraterefresh-module)
- [`module:migrate:reset`](#modulemigratereset-module)
- [`module:migrate:rollback`](#modulemigraterollback-module)
- [`module:seed`](#moduleseed-module)

Note: to add Artisan commands to a module, call the `commands()` method in the `register()` method of the module's ServiceProvider. It takes a list of class names of the module's Commands.

---

## module:disable [MODULE]
Disable a module. Disabling a module ensures it is not loaded during the boot process of your application.

### Arguments
- [MODULE] - Module slug

### Example

```
php artisan module:disable blog
```

## module:enable [MODULE]
Enable a module.

### Arguments
- [MODULE] - Module slug

### Example

```
php artisan module:enable blog
```

## module:list
List all application modules.

### Example
```
php artisan module:list
```

## module:make [MODULE]
Generate a new module. This will generate all the necessary folders and files needed to bootstrap your new module. The new module will be automatically enabled and work out of the box.

### Arguments
- [MODULE] - Module slug

### Example

```
php artisan module:make blog
```

## module:make:migration [MODULE] [TABLE]
Create a new module migration file.

### Arguments
- [MODULE] - Module slug
- [TABLE] - Table to be created by migration file

### Example
```
php artisan module:make:migration blog posts
```

## module:make:request [MODULE] [NAME]
Create a new module form request class.

### Arguments
- [MODULE] - Module slug
- [NAME] - The name of the class

### Example
```
php artisan module:make:request blog CreatePostRequest
```

## module:make:controller [MODULE] [NAME]
Create a new module controller class.

### Arguments
- [MODULE] - Module slug
- [NAME] - The name of the class

### Example
```
php artisan module:make:controller blog PostController
```

## module:migrate [MODULE]
Migrate the migrations from the specified module or from all modules.

### Arguments
- [MODULE] - Module slug (optional) If not provided all module migrations will be ran.

### Parameters
- `--database` - The database connection to use.
- `--pretend` - Dump the SQL queries that would be run.
- `--seed` - Indicates if the seed task should be re-run.

### Example

```
php artisan module:migrate
```

```
php artisan module:migrate blog --pretend
```

## module:migrate:refresh [MODULE]
Reset and re-run all migrations for a specific or all modules.

### Arguments
- [MODULE] - Module slug (optional) If not provided all modules will be refreshed.

### Parameters
- `--database` - The database connection to use.
- `--seed` - Indicates if the seed task should be re-run.

### Example

```
php artisan module:migrate:refresh
```

```
php artisan module:migrate:refresh blog --seed
```

## module:migrate:reset [MODULE]
Rollback all database migrations for a specific or all modules.

### Arguments
- [MODULE] - Module slug (optional) If not provided all module migrations will be reset.

### Parameters
- `--database` - The database connection to use.
- `--force` - Force the operation to run while in production.
- `--pretend` - Dump the SQL queries that would be run.

### Example

```
php artisan module:migrate:reset
```

```
php artisan module:migrate:reset blog
```

## module:migrate:rollback [MODULE]
Rollback the last database migrations for a specific or all modules.

### Arguments
- [MODULE] - Module slug (optional) If not provided all module migrations will be rolled back.

### Parameters
- `--database` - The database connection to use.
- `--force` - Force the operation to run while in production.
- `--pretend` - Dump the SQL queries that would be run.

### Example

```
php artisan module:migrate:rollback
```

```
php artisan module:migrate:rollback blog
```

## module:seed [MODULE]
Seed the database with records for a specific or all modules.

### Arguments
- [MODULE] - Module slug (optional) If not provided all module seeds will be ran.

### Parameters
- `--class` - The class name of the module's root seeder.
- `--database` - The database connection to seed.

### Example

```
php artisan module:seed
```

```
php artisan module:seed blog
```
