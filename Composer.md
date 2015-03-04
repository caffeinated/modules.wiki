Composer Support
================
Bringing in Composer support for individual modules is simple through the use of [Wikimedia's Composer Merge Plugin](https://github.com/wikimedia/composer-merge-plugin).

Installation
------------
To get started, simply require the plugin through Composer for your application:

```
composer require wikimedia/composer-merge-plugin
```

Usage
-----
Simply add the required merge plugin's extra configuration to your application's `composer.json` file and point it to your module's directory. You only need to do this once:

```json
"extra": {
    "merge-plugin": {
        "include": [
            "app/Modules/*/composer.json"
        ]
    }
}
```

Now, for every module that requires their own composer dependencies to be installed with your application, simply create a `composer.json` file at the root of your module:

```json
{
    "name": "yourapplication/users",
    "description": "Yourapplication Users module.",
    "keywords": ["yourapplication", "module", "users"],
    "require": {
        "caffeinated/shinobi": "~1.0"
    },
    "config": {
        "preferred-install": "dist"
    },
    "minimum-stability": "dev",
    "prefer-stable": true
}
```

Then simply run `composer update` per normal! Wikimedia's composer merge plugin will automatically parse all of your modules `composer.json` files and merge them with your main `composer.json` file dynamically.