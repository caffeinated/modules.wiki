The following are the planned features to be developed for each version. The stable v1.0 version will not be officially released until Laravel 5.0 is released to ensure everything is properly covered.

### 1.0-beta

- [x] Proper use of Service Providers to autoload modules
- [x] `module:disable` Artisan command
- [x] `module:enable` Artisan command
- [x] `module:make` Artisan command
- [x] `module:make-migration` Artisan command
- [x] `module:migrate` Artisan command
- [x] `module:migrate-refresh` Artisan command
- [x] `module:migrate-reset` Artisan command
- [ ] `module:migrate-rollback` Artisan command
- [x] `module:seed` Artisan command

### Wish List

- [ ] Maintain modules either through the `module.json` files (flat) or via a database (database).
- [ ] Add the ability to set multiple module locations. Great for when you want to maintain a "core" set of modules vs. add-on modules seperate from each other.
- [ ] Give the ability for modules to utilize and pull in their own Composer resources. Installed and uninstalled where necessary alongside the module.