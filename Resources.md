Views
-----

Module views are referenced using a double-colon `module::view` syntax. So you may load the `admin` view from the `blog` module like so:

```php
Route::get('admin', function() {
    return view('blog::admin');
});
```

### Overriding Module Views

Caffeinated Modules registers **two** locations for your views for each module: one in the application's `resources/views/vendor` directory and one in your module's `resources` directory. So, using our `blog` example: when requesting a module view, Laravel will first check if a custom version of the view has been provided in `resources/views/vendor/blog`. Then, if the view has not been customized, Laravel will search the module's view directory. This makes it easy for end-users to customize/override your module's views.

Translations
------------

Caffeinated Modules registers the `Resources/Lang` location for your translation files within each of your modules. Module translations are referenced using a double-colon `module::file.line` syntax. So, you may load the `blog` module's `welcome` line from the `messages` file like so:

```php
echo trans('blog::messages.welcome');
```