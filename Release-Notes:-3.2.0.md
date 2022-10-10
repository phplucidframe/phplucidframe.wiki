## Download

Download at http://www.phplucidframe.com/downloads

## What's New in Release 3.2.0

* Add new db helpers - `db_findAll`, `db_findBy`, `db_findOneBy` and `db_findOneByOrFail`
* Add custom validation message hook: `__validation_messages()` in `/app/helpers/validation_helper.php`
* Add a helper function `_arrayAssoc()` to check if array is associative or sequential
* Add `EXISTS` and `NOT EXISTS` clause support in **QueryBuilder**
* Add `IN` operator to work with raw expression in **QueryBuilder** condition
* Add `$values` array parameter to `db_raw()` to replace specifiers with values
* Allow raw expression for query builder condition value
* Allow all files in a directory to autoload by given the directory name
* Allow different FK fields to another table in a table
* Add html return option to block view function
* Add timestamp field check and add deleted IS NULL condition automatically in db query helpers
* Javascript
  * Add a js helper `LC.getKeyByValue()` to get a key in an object by its value
  * Ajax list js helper allows multi lists in one page
  * Clear **select2** value as well on form reset
  * Add `beforeSubmit` and `afterSubmit` hook for AJAX form

## Updates and fixes in Release 3.2.0

* Fix **PHP 8.*** errors & warnings
* Include `action.php` automatically for generic form submit
* Remove `query.php` support
* Remove fallback placeholder support for IE 7 and 8
* Remove logo from error templates
* Use Bootstrap `alert-success` class for success message
* Trim trailing slash from scope parameter in `_autoloadDir()`
* Set default FK relationship field name
* Fix path for block view
* Remove **apigen** package from require-dev
