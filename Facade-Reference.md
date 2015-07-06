Facade Reference
================
The Caffeinated Modules package comes with a handy Facade to make creating and managing modules easy within your code.

- [`Module::all()`](#moduleall)
- [`Module::slugs()`](#moduleslugs)
- [`Module::where($key, $value)`](#modulewherekey-value)
- [`Module::sortBy($key)`](#modulesortbykey)
- [`Module::sortByDesc($key)`](#modulesortbydesckey)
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
- `$key` (string) Module property key. *Required*.
- `$value` (mixed) Value to match. *Required*.

### Returns
`Collection`

### Example
```php
$blogModule = Module::where('slug', 'blog');
```

## Module::sortBy($key)
Sort modules by the given key in ascending order.

### Parameters
- `$key` (string) Module property key. *Required*.

### Returns
`Collection`

### Example
```php
$orderedModules = Module::sortBy('order');
```

## Module::sortByDesc($key)
Sort modules by the given key in descending order.

### Parameters
- `$key` (string) Module property key. *Required*.

### Returns
`Collection`

### Example
```php
$orderedModules = Module::sortByDesc('order');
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

## Module::count()
Returns a count of all modules.

### Returns
`int`

### Example
```php
$moduleCount = Module::count();
```

## Module::getProperties($slug)
Returns the modules defined properties.

### Parameters
- `$slug` (string) Module slug. *Required*.

### Returns
`Collection`

### Example
```php
$moduleProperties = Module::getProperties('blog');
```

## Module::getProperty($property, $default)
Returns the given module property.

### Parameters
- `$property` (string) Module property slug in the following format: `moduleSlug::propertyKey`. *Required*.
- `$default` (mixed) The default value if the defined property does not exist.

### Returns
`mixed`

### Example
```php
$moduleName = Module::getProperty('blog::name', 'Blog');
```

## Module::setProperty($property, $value)
Set the given module property value.

### Parameters
- `$propertySlug` (string) Module property slug in the following format: `moduleSlug::propertyKey`. *Required*.
- `$value` (mixed) The new property value to be saved. *Required*

### Returns
`bool`

### Example
```php
Module::setProperty('blog::description', 'This is a new description for the blog module.');
```

## Module::enabled()
Gets all enabled modules.

### Returns
`Collection`

### Example
```php
$enabledModules = Module::enabled();
```

## Module::disabled()
Gets all disabled modules.

### Returns
`Collection`

### Example
```php
$disabledModules = Module::disabled();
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
