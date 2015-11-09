Caffeinated Modules comes bundled with middleware that you may use within your application. Below you will find a description of each one with examples of their uses.

- [Identify Module](#identify-module)

---

## Identify Module
The **Identify Module** middleware provides the means to pull and store module manifest information within the session on each page load. This provides the means to identify routes from specific modules.

### Register
Simply register as a route middleware with a short-hand key in your `app/Http/Kernel.php` file.

```php
protected $routeMiddleware = [
    ...
    'module' => \Caffeinated\Modules\Middleware\IdentifyModule::class,
];
```

### Usage
Now, you may simply use the `middleware` key in the route options array. The **IdentifyModule** middleware expects the slug of the module to be passed along in order to locate and load the relevant manifest information.

```php
Route::group(['prefix' => 'blog', 'middleware' => ['module:blog']], function() {
    Route::get('/', function() {
        dd(
            'This is the Blog module index page.',
            session()->all()
        );
    });
});
```

### Results
If you `dd()` your session, you'll see that you have a new `module` array key with your module's manifest information available.

```
"This is the Blog module index page."
array:2 [▼
  "_token" => "..."
  "module" => array:6 [▼
    "name" => "Blog"
    "slug" => "blog"
    "version" => "1.0"
    "description" => "This is the description for the Blog module."
    "enabled" => true
    "order" => 9001
  ]
]
```