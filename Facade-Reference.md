Facade Reference
================
The Caffeinated Modules package comes with a handy Facade to make creating and managing modules easy within your code.

- [`Module::all()`](#moduleall)
- [`Module::slugs()`](#moduleslugs)
- [`Module::where($key, $value)`](#modulewherekey-value)
- [`Module::sortBy($key)`](#modulesortbykey)
- [`Module::sortByDesc($key)`](#modulesortdescbykey)
- [`Module::exists($slug)`](#moduleexistsslug)
- [`Module::count()`](#modulecount)
- [`Module::getProperties($slug)`](#modulegetpropertiesslug)
- [`Module::getProperty($property, $default)`](#modulegetpropertyproperty-default)
- [`Module::setProperty($property, $value)`](#modulesetpropertyproperty-value)
- [`Module::enabled()`](#moduleenabled)
- [`Module::disabled()`](#moduledisabled)
- [`Module::isEnabled($slug)`](#moduleisenabledslug)
- [`Module::isDisabled($slug)`](#moduleisdisabledslug)
- [`Module::enable($slug)`](#moduleenableslug)
- [`Module::disable($slug)`](#moduledisableslug)

## Module::all()
Get all modules.

### Returns
`Collection`

### Example
```php
$modules = Module::all();
```

## Module::slugs()
Get all module slugs.

### Returns
`Collection`

### Example
```php
$modules = Module::slugs();
```

## Module::where($key, $value)
Get modules based on where clause.

### Parameters
- `$key` (string) Module property. *Required*.
- `$value` (mixed) Value to match. *Required*.

### Returns
`Collection`

## Module::count()
Returns a count of all modules.

### Returns
`int`

### Example
```php
$moduleCount = Module::count();
```

## Module::exists($slug)
Check if given module exists.

### Parameters
- `$slug` (string) Module slug. *Required*.

### Returns
`bool`

### Example
```php
if (Module::exists('blog')) {
    return 'Module "blog" exists!';
}
```

## Module::enabled()
Gets all enabled modules.

### Returns
`array`

### Example
```php
$enabledModules = Module::enabled();
```

## Module::disabled()
Gets all disabled modules.

### Returns
`array`

### Example
```php
$disabledModules = Module::disabled();
```

## Module::enable($slug)
Enable the specified module.

### Parameters
- `$slug` (string) Module slug. *Required*.

### Returns
`bool`

### Example
```php
Module::enable('blog');
```

## Module::disable($slug)
Disable the specified module.

### Parameters
- `$slug` (string) Module slug. *Required*

### Returns
`bool`

### Example
```php
Module::disable('blog');
```

## Module::isEnabled($slug)
Checks if specified module is enabled.

### Parameters
- `$slug` (string) Module slug. *Required*.

### Returns
`bool`

### Example
```php
if (Module::isEnabled('blog')) {
	return 'Blog module is enabled!';
}
```

## Module::isDisabled($slug)
Checks if specified module is disabled.

### Parameters
- `$slug` (string) Module slug. *Required*.

### Returns
`bool`

### Example
```php
if (Module::isDisabled('blog')) {
	return 'Blog module is disabled.';
}
```

## Module::getProperties($slug)
Retrieves all properties from specified module's `module.json` manifest file.

### Parameters
- `$slug` (string) Module slug. *Required*.

### Returns
`array`

### Example
```php
$moduleProperties = Module::getProperties('blog');
```

## Module::getProperty($propertySlug)
Retrieves the specified module property value.

### Parameters
- `$propertySlug` (string) Module property slug in the following format: `moduleSlug::propertyKey`. *Required*.

### Returns
`mixed`

### Example
```php
$moduleName = Module::getProperty('blog::name');
```

## Module::setProperty($propertySlug, $value)
Sets the specified module property value.

### Parameters
- `$propertySlug` (string) Module property slug in the following format: `moduleSlug::propertyKey`. *Required*.
- `$value` (mixed) The new property value to be saved. *Required*

### Returns
`bool`

### Example
```php
Module::setProperty('blog::description', 'This is a new description for the blog module.');
```
