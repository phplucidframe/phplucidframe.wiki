## Download

Download at http://www.phplucidframe.com/downloads

## What's New in Release 3.2.0

* Add new db helpers - [`db_findAll`](http://www.phplucidframe.com/api-doc/latest/function-db_findAll.html), [`db_findBy`](http://www.phplucidframe.com/api-doc/latest/function-db_findBy.html), [`db_findOneBy`](http://www.phplucidframe.com/api-doc/latest/function-db_findOneBy.html) and [`db_findOneByOrFail`](http://www.phplucidframe.com/api-doc/latest/function-db_findOneByOrFail.html)
* Add custom validation message hook: [`__validation_messages()`](https://github.com/phplucidframe/phplucidframe/blob/master/app/helpers/validation_helper.php#L10) in `/app/helpers/validation_helper.php`
* Add a helper function [`_arrayAssoc()`](http://www.phplucidframe.com/api-doc/latest/function-_arrayAssoc.html)` to check if array is associative or sequential
* Add [`EXISTS` and `NOT EXISTS`](https://phplucidframe.readthedocs.io/en/latest/query-builder.html#exits-and-not-exists) clause support in **QueryBuilder**
* Add `IN` operator to work with raw expression in **QueryBuilder** condition
* Add `$values` array parameter to [`db_raw()`](http://www.phplucidframe.com/api-doc/latest/function-db_raw.html`) to replace specifiers with values
* Allow raw expression for query builder condition value
* Allow all files in a directory to autoload by given the directory name
* Allow different FK fields to another table in a table
* Add html return option to block view function
* Add timestamp field check and add `deleted IS NULL` condition automatically in db query helpers
* Javascript
  * Add a js helper [`LC.getKeyByValue()`](https://phplucidframe.readthedocs.io/en/latest/ajax-and-javascript-api.html#lc-getkeybyvalue) to get a key in an object by its value
  * Ajax list js helper allows multi lists in one page
  * Clear **select2** value as well on form reset
  * Add [`beforeSubmit`](https://phplucidframe.readthedocs.io/en/latest/ajax-and-javascript-api.html#lc-form-beforesubmit) and [`afterSubmit`](https://phplucidframe.readthedocs.io/en/latest/ajax-and-javascript-api.html#lc-form-aftersubmit) hook for AJAX form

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
