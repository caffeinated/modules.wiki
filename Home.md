# Introduction

Caffeinated Modules is a simple package to allow the means to **separate your Laravel application out into modules**. Each module is **completely self-contained** allowing the ability to simply drop a module in for use.

The package follows the FIG standards [**PSR-1**](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md), [**PSR-2**](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md), and [**PSR-4**](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-4-autoloader.md) to ensure a high level of interoperability between shared PHP code. At the moment the package is **not unit tested**, but is planned to be covered later down the road.

[![Author](http://img.shields.io/badge/author-Shea_Lewis-blue.svg?style=flat-square)](https://caffeinated.ninja)
[![Source](http://img.shields.io/badge/source-caffeinated/modules-blue.svg?style=flat-square)](https://github.com/caffeinated/modules)
[![Build Status](http://img.shields.io/travis/caffeinated/modules/master.svg?style=flat-square)](https://travis-ci.org/caffeinated/modules)
[![Scrutinizer Code Quality](http://img.shields.io/scrutinizer/g/caffeinated/modules.svg?style=flat-square)](https://scrutinizer-ci.com/g/caffeinated/modules/?branch=master)
[![Total Downloads](https://img.shields.io/packagist/dt/caffeinated/modules.svg?style=flat-square)](https://packagist.org/packages/caffeinated/modules)
[![License](http://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat-square)](https://tldrlegal.com/license/mit-license)

[![SensioLabsInsight](https://insight.sensiolabs.com/projects/e3a2523d-4bd3-4e93-9681-36b4336ec4f6/big.png)](https://insight.sensiolabs.com/projects/e3a2523d-4bd3-4e93-9681-36b4336ec4f6)

## Module Structure
The package is built with Laravel 5.0 in mind. Modules follow the same app structure adopted with the latest version of Laravel, ensuring that modules feel like a natural part of your application.

```
laravel-project/
	app/
	|-- Modules/
		|-- Blog/
			|-- Config/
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

## Manifest File
Along with the structure, every module has a `module.json` manifest file. This manifest file is used to outline information such as the description, version, author(s), and anything else you'd like to store pertaining to the module at hand.

```json
{
	"slug": "blog",
	"name": "Blog",
	"description": "Only the best blog module in the world!",
	"version": "1.0",
	"order": 1,
	"enabled": true
}
```

- **slug** - The slug of the module. This is used for identification purposes as well as the value that will be used to namespace the module with.
- **name** - A human friendly name of the module. *Not required.*
- **description** - A description of the module. *Not required.*
- **version** - The module's version. *Not required.*
- **order** - The order in which the module will be loaded. *Not required*
- **enabled** - Boolean value that determines if the module should be autoloaded or not at the start of your application.
