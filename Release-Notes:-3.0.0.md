## Download

Download at http://www.phplucidframe.com/downloads

## What's New in Release 3.0

* Implement PDO integration in replacement of mysqli
* Remove global DB initialization and add to app scope available via `_app('db')`
* A new utility helper `_baseUrlWithProtocol()` to get base URL with protocol
* `$lc_assetVersion` in config
* Add an option to AsynFileUploader for ability to upload file as original file name
* Allow constants to define in `/inc/constants.php`
* Allow `route.config.php` and `constants.php` in sub-sites
* Include ssl configuration `$lc_ssl` which is configurable in /inc/parameter/{env}.php
* Add more db helpers - `db_save()`, `db_find()` and `db_findOrFail()`
* Add `db_findWithPager()` helper for simple pagination queries
* Upgrade to jquery 3.5.1 and jquery ui 1.12.1
* Add a new validation rule `unique`
* Replace `$lc_nullFill` with an overridable function `_nullFill()` in utility helper
* Add `_entity()` helper to create a new empty stdClass with properties mapping to the field names
* Pager saves the last page no in session and available from `session_set('lc_last_page')`
* Add global View object to manage view and layout rendering and available via `_app('view')`
* Remove `$_auth` global object and move it to App scope available via `_app('auth')`
* Add a new utility method `_isHttpPost()` to check if HTTP request is a POST request
* Add `except` parameter to `route_start()` helper to check array of URI strings to be excluded
* Add token to session object
* Add explicit soft delete argument to `db_delete()` and `db_delete_multi()`
* Make `$lc_baseDir` available in js by LC.vars.baseDir
* Allow to add a callback function for Pager `display()` to customize pagination html
* Make `index.php` optional when there is `view.php` in a directory
* Add new class `lc-form-input` for form input elements
* Create `LC.List` object to make list request, create/edit dialog and delete confirm dialog
* Add optional `params` to ajax list request
* Add `deleteCallback` option to ajax list init
* Add js dependent updater `LC.DependentUpdater` in order to change another select dropdown upon on select dropdown change
* Add a new js function `LC.Page.elementGroup.add()` to allow dynamic elements to add on the from

## Updates and fixes in Release 3.0.0

* Change default database collation and charset to `utf8mb4`
* Change S_PREFIX to ``__LC__``
* Remove `inc` schema extension for backward compatibility
* Remove backward compatibility `engine` from db config (use `driver` instead)
* Fix exception handler
* Fix query for duplicate username check validation
* Replace special chars with underscores for query placeholders
* Fix base css styles for responsive and other miscellaneous fixes
* Add boostrap alert classes to message block
* Fix PHP 7.3 warning: "continue" targeting switch is equivalent to "break" (#3)
* Change database table and field name convention
* Move head.php to app/inc/tpl
* Disable translation by default if not multilingual site
* Fix AsyncFileUploader bug
* Disable translation by default when only one language is defined
* Fix schema:update command for line break parsing on sql statement
* Add `FOREIGN_KEY_CHECKS` in sqlc version file
* Return empty if given time is empty in _ftimeAgo() helper
* Add default data attribute for form dialog edit
* Make page loading message center from js instead of css
* Fix `_js()`, `_css()` and `_img()` helpers for path processing: `_css('jquery-ui')` changed to `_css('jquery.ui')` and `_js('jquery-ui')` changed to `_js('jquery.ui')`
* Change to semi-colon for schema sql statement parsing
* Fix file name detect logic in Seeder
* Add sample auth middleware
* Fix clear value bug on form clear
* Add condition array empty check in `andWhere()` and `orWhere()`
* Remove the deprecated `Form` and `Page` variables from LC.js
* Add more text inputs on keypress enter detection for form submit
* Bind bootstrap tooltip only for the list container