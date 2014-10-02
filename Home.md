Caffeinated Modules
===================

Caffeinated Modules is a simple package to allow the means to **separate your Laravel application out into modules**. Each module is **completely self-contained** allowing the ability to simply drop a module in for use.

The package follows the FIG standards **PSR-1**, **PSR-2**, and **PSR-4** to ensure a high level of interoperability between shared PHP code. At the moment the package is **not unit tested**, but is planned to be covered later down the road.

---

The package is built with Laravel 5.0 in mind. Modules follow the same app structure adopted with the latest version of Laravel, ensuring that modules feel natural and a part of your application.

### Example Folder Structure
```
laravel-project/
	app/
	|--	Modules/
		|--	Blog/
			|-- Config/
			|--	Console/
			|-- Database/
				|-- Migrations/
				|-- Seeds/
			|--	Http/
				|--	Controllers/
				|--	Filters/
				|--	Requests/
				|--	routes.php
			|--	Providers/
				|-- BlogServiceProvider.php
				|-- RouteServiceProvider.php
			|--	Resources/
				|--	Lang/
				|--	Views/
		|--	module.json
```

Along with the structure, every module has a `module.json` detail file. This detail file is used to outline information such as the description, version, author(s), and anything else you'd like to store pertaining to the module at hand.