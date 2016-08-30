## Download

Download at http://phplucidframe.github.io/downloads

## What's New in Release 1.15.0

There is no special feature added in this version.

## Minor Updates and Bug Fixes

* SchemaManager updates
  * Add a new data type `char`
  * Allow optional `table` name defined for the schema `m:m` definition
  * Add `cascade = null` option for foreign key constraint `SET NULL`
  * Fix foreign key constraint generation error of SchemaManager
* In favor of SchemaManager, `$lc_useDBAutoFields` is off by default
* Skip to include `.gitkeep` and empty file in auto-loaded directories
* Include auto-loaded `app/cmd` directory where application console script should be stored
* Include auto-loaded `app/entity` directory where all business logic functions or classes should be stored and `business` directory is deprecated.
* Auto-load directory includes only `php` and `inc` files
* Fix to render correctly 401 and 403 pages
* Convert boolean to underlying integer `1` or `0` before insert or update
* Fix slugger for special chars replacing with dashes
* Fix asynchronous file uploader for not bootstrapping