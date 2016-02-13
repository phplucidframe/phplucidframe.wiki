## Download

Download at http://phplucidframe.github.io/downloads

## What's New in Release 1.12.0

* Add a new console command `lucidframe list`.
* Add ConsoleTable.
* Add a utility function `_autoloadDir()` to include all classes from directory.
* Add a utility function `_metaSeoTags()` which can be extended by `__metaSeoTags()` in `/app/helpers/utility_helpers.php`.
* Add composer autoloader.
* Add composer `require-dev` for simpletest.
* Data attribute `data-format` is allowed for jquery datepicker.
* Use namespace for Form, Validation and Page classes.
* Use namespace in all tests.
* Move `VERSION` to lib directory.

## Minor Fixes

* Fix css and js include helpers - `_js()` and `_css()`.
* Fix `/inc/tpl/head.php` with `_metaSeoTags()`.
* Don't reset form inputs upon ajax form submission finished.
* Add more Myanmar translations.