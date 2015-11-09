Caffeinated Modules comes bundled with middleware that you may use within your application. Below you will find a description of each one with examples of their uses.

- [Identify Module](#identify-module)

---

## Identify Module
The **Identify Module** middleware provides the means to pull and store module manifest information within the session on each page load. This provides the means to identify routes from specific modules.

### Middleware
```php
protected $routeMiddleware = [
    ...
    'module' => \Caffeinated\Modules\Middleware\IdentifyModule::class,
];
```

### Usage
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