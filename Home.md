Introduction
============
Caffeinated Modules is a simple package that allows the means to **separate your Laravel application out into modules**. Each module is **completely self-contained** allowing the ability to simply drop a module in for use.

The package follows the FIG standards [**PSR-1**](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md), [**PSR-2**](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md), and [**PSR-4**](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-4-autoloader.md) to ensure a high level of interoperability between shared PHP code. At the moment the package is **not unit tested**, but is planned to be covered later down the road.

[![Laravel 5.1](https://img.shields.io/badge/Laravel-5.1-orange.svg?style=flat-square)](http://laravel.com)
[![Laravel 5.2](https://img.shields.io/badge/Laravel-5.2-orange.svg?style=flat-square)](http://laravel.com)
[![Laravel 5.3](https://img.shields.io/badge/Laravel-5.3-orange.svg?style=flat-square)](http://laravel.com)
[![Source](http://img.shields.io/badge/source-caffeinated/modules-blue.svg?style=flat-square)](https://github.com/caffeinated/modules)
[![License](http://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat-square)](https://tldrlegal.com/license/mit-license)

Module Structure
----------------
The package is built with Laravel 5 in mind. Modules follow the same app structure adopted with the latest version of Laravel, ensuring that modules feel like a natural part of your application.

```
laravel-project/
	app/
	|-- Modules/
		|-- Blog/
			|-- Console/
			|-- Database/
				|-- Migrations/
				|-- Seeds/
			|-- Http/
				|-- Controllers/
				|-- Middleware/
				|-- Requests/
				|-- routes.php
			|-- Providers/
				|-- BlogServiceProvider.php
				|-- RouteServiceProvider.php
			|-- Resources/
				|-- Lang/
				|-- Views/
			|-- module.json
```

Manifest File
-------------
Along with the structure, every module has a `module.json` manifest file. This manifest file is used to outline information such as the description, version, author(s), and anything else you'd like to store pertaining to the module at hand.

```json
{
	"name": "Blog",
	"slug": "blog",
	"version": "1.0",
	"author": "Author Name",
	"license": "MIT",
	"description": "Only the best blog module in the world!"
}
```

- **name** - A human friendly name of the module. *Not required.*
- **slug** - The slug of the module. This is used for identification purposes.
- **version** - The module's version. *Not required.*
- **description** - A description of the module. *Not required.*
- **author** - The module's author name. *Not required*
- **license** - The module's license. *Not required*
