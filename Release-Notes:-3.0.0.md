## Download

Download at http://www.phplucidframe.com/downloads

## What's New in Release 3.0

* Implement PDO integration in replacement of mysqli
* Add a new validation rule [`unique`](https://phplucidframe.readthedocs.io/en/latest/forms.html#unique).
* Enable [layout mode](https://phplucidframe.readthedocs.io/en/latest/application-structure.html#layout-mode) (`$lc_layoutMode`) by default
* Add global [View](https://phplucidframe.readthedocs.io/en/latest/the-view.html) object to manage view and layout rendering; it is available via [`_app('view')`](https://phplucidframe.readthedocs.io/en/latest/helpers.html#app-name-value-null).
* Ability to include [block view (nested view)]((https://phplucidframe.readthedocs.io/en/latest/the-view.html#nested-views)) - [`_app('view')->block('filename')`](http://www.phplucidframe.com/api-doc/latest/class-LucidFrame.Core.View.html#_block).
* Ability to include head styles using [`_app('view')->headStyle()`](http://www.phplucidframe.com/api-doc/latest/class-LucidFrame.Core.View.html#_headStyle) and head scripts using [`_app('view')->headScript()`](http://www.phplucidframe.com/api-doc/latest/class-LucidFrame.Core.View.html#_headScript) in view and layout. [Check the documentation](https://phplucidframe.readthedocs.io/en/latest/the-view.html#stylesheets-scripts-in-head).
* Make `index.php` optional when there is `view.php` in a directory. [Check the documentation](https://phplucidframe.readthedocs.io/en/latest/application-structure.html#page-structure).
* Make the connected database object is available via [`_app('db')`](https://phplucidframe.readthedocs.io/en/latest/helpers.html#app-name-value-null).
* Make page title accessible via [`_app('title')`](https://phplucidframe.readthedocs.io/en/latest/helpers.html#app-name-value-null) and assignable such as `_app('title', 'Example title')`
* Change `$lc_auth` structure with `$lc_auth['permissions']` (`$lc_auth['block']` removed) in `/inc/config.php`. [Check the documentation](https://phplucidframe.readthedocs.io/en/latest/authentication-and-authorization.html).
* Replace `auth_access($perm)` with [`auth_can($perm)`](https://phplucidframe.readthedocs.io/en/latest/authentication-and-authorization.html#access-control-with-permissions-and-user-roles).
* Add an option [`setUploadAsOriginalFileName(true)`](http://www.phplucidframe.com/api-doc/latest/class-LucidFrame.File.AsynFileUploader.html#_setUploadAsOriginalFileName) to `AsynFileUploader` for ability to upload file as original file name
* Remove `$_auth` global object and make it available via [`_app('auth')`](https://phplucidframe.readthedocs.io/en/latest/helpers.html#app-name-value-null).
* Add `token` property to the session object accessible via `_app('auth')->token`
* Add a new option `entity` (a comma-separated list of entity names) to `db:seed` command, e.g., `php lucidframe db:seed --entity="posts,tags"`
* Use the keywords `$and`, `$or`, `$not` for [AND, OR, NOT clauses for QueryBuilder](https://phplucidframe.readthedocs.io/en/latest/query-builder.html#complex-condition-using-and-or).
* Add `apigen `to composer as dev package
* Add `on()` method to middleware for route registration. [Check the documentation](https://phplucidframe.readthedocs.io/en/latest/middleware.html#assigning-middleware-to-routes).
* Add [third-party directory for autoloader](https://phplucidframe.readthedocs.io/en/latest/auto-loading-libraries.html#custom-autoloader).
* Change logic for autoload helpers by priority - (1) lib, (2) app, (3) sub-sites
* Helper changes
  * Add a new helper [`_app($name, $value = null)`](https://phplucidframe.readthedocs.io/en/latest/helpers.html#app-name-value-null); the `$name` parameter accepts four values.
  * Add new utility helper [`_baseUrlWithProtocol()`](http://www.phplucidframe.com/api-doc/latest/function-_baseUrlWithProtocol.html) to get base URL with protocol
  * Add new utility helper [`_entity()`](https://phplucidframe.readthedocs.io/en/latest/helpers.html#entity-table-dbnamespace-null) to create a new empty stdClass with properties mapping to the field names
  * Add a new utility method [`_isHttpPost()`](http://www.phplucidframe.com/api-doc/latest/function-_isHttpPost.html) to check if HTTP request is a POST request
  * Add a new utility function [`_en2myNum()`](http://www.phplucidframe.com/api-doc/latest/function-_en2myNum.html) to convert English number to Myanmar number
  * Add a new utility function [`_nullFill($value)`](http://www.phplucidframe.com/api-doc/latest/function-_nullFill.html) to replace `$lc_nullFill`
  * Add a convenience method [`_cfgOption($name, $key)`](https://phplucidframe.readthedocs.io/en/latest/helpers.html#cfgoption-name-key) to get the value of the array config variable by its key
  * Add a new route utility method - [`route_except()`](http://www.phplucidframe.com/api-doc/latest/function-route_except.html) to check if the current route URI is in the given exception list
  * Allow multiple arguments for the route helper function [`route_contain()`](http://www.phplucidframe.com/api-doc/latest/function-route_contain.html)
  * Add `except` parameter to [`route_start($uri, array $except = array())`](http://www.phplucidframe.com/api-doc/latest/function-route_start.html) helper to check array of URI strings to be excluded
  * Add new db helpers - [`db_save()`](http://www.phplucidframe.com/api-doc/latest/function-db_save.html), [`db_find()`](http://www.phplucidframe.com/api-doc/latest/function-db_find.html) and [`db_findOrFail()`](http://www.phplucidframe.com/api-doc/latest/function-db_findOrFail.html).
  * Add [`db_findWithPager()`](http://www.phplucidframe.com/api-doc/latest/function-db_findWithPager.html) helper for simple pagination queries
  * Add [`db_raw()`](http://www.phplucidframe.com/api-doc/latest/function-db_raw.html) function for db raw expression support
  * Add auth helper [`auth_roles()`](http://www.phplucidframe.com/api-doc/latest/function-auth_roles.html) to check if the authenticated user has the specific user roles
  * Replace `_addvar()` with [`_addJsVar()`](http://www.phplucidframe.com/api-doc/latest/function-_addJsVar.html); `_addvar()` is deprecated now
  * Allow return current date/time from the date/time utility functions - [`_fdate()`](http://www.phplucidframe.com/api-doc/latest/function-_fdate.html) and [`_fdatetime()`](http://www.phplucidframe.com/api-doc/latest/function-_fdatetime.html) when no argument is passed; return empty string when the empty value is passed
  * Allow default value as second argument for [`_env()`](https://phplucidframe.readthedocs.io/en/latest/helpers.html#env-name-default) helper
  * Add `$forceJson` as third argument to [`form_respond()`](http://www.phplucidframe.com/api-doc/latest/function-form_respond.html) helper
  * Add default value `env` to the helper [`_p()`](http://www.phplucidframe.com/api-doc/latest/function-_p.html) parameter; when calling `_p()` without argument, it will return the current environment name
  * Change [`_get($name = null)`](http://www.phplucidframe.com/api-doc/latest/function-_get.html) and [`_post($name = null)`](http://www.phplucidframe.com/api-doc/latest/function-_post.html) to accept name parameter
  * Add scope parameter to [`_autoloadDir($dir, $scope = '')`](http://www.phplucidframe.com/api-doc/latest/function-_autoloadDir.html).
  * Add explicit soft delete argument to [`db_delete()`](http://www.phplucidframe.com/api-doc/latest/function-db_delete.html) and [`db_delete_multi()`](http://www.phplucidframe.com/api-doc/latest/function-db_delete_multi.html).
  * Change [`_js()`](http://www.phplucidframe.com/api-doc/latest/function-_js.html), [`_css()`](http://www.phplucidframe.com/api-doc/latest/function-_css.html) and [`_img()`](http://www.phplucidframe.com/api-doc/latest/function-_img.html) helpers for path processing: `_css('jquery-ui')` changed to `_css('jquery.ui')` and `_js('jquery-ui')` changed to `_js('jquery.ui')`
  * Return empty if given time is empty in [`_ftimeAgo($time, $format = 'M j Y')`](http://www.phplucidframe.com/api-doc/latest/function-_ftimeAgo.html) helper
  * Return URI without query string from [`_rr()`](http://www.phplucidframe.com/api-doc/latest/function-_rr.html)
* Configuration changes
  * New config `$lc_assetVersion` in config
  * [Allow constants to define](https://phplucidframe.readthedocs.io/en/latest/configuration-and-parameters.html) in `/inc/constants.php`
  * Allow `route.config.php` and `constants.php` in app and sub-sites. [Check the documentation](https://phplucidframe.readthedocs.io/en/latest/configuration-and-parameters.html).
  * Include SSL configuration `$lc_ssl` which is configurable in `/inc/parameter/{env}.php`
* Pager changes
  * Add `className` property and set `htmlTag` without lt/gt char
  * Change `pager` class to `lc-pager`
  * Add `/app/pager_helpers` including pager display callback for bootstrap pagination [`pager_bootstrap()`](https://github.com/phplucidframe/phplucidframe/blob/master/app/helpers/pager_helper.php#L57),
  * Allow to add a callback function for Pager [`display()`](http://www.phplucidframe.com/api-doc/latest/class-LucidFrame.Core.Pager.html#_display) to customize pagination html
  * Pager saves the last page no in session and available from `session_set('lc_last_page')`
* JS changes
  * Upgrade to jquery 3.5.1 and jquery ui 1.12.1
  * Make `$lc_baseDir` available in js by `LC.vars.baseDir`
  * Create [`LC.List`](https://phplucidframe.readthedocs.io/en/latest/ajax-and-javascript-api.html#the-list) object to make list request, create/edit dialog and delete confirm dialog
  * Add optional `params` to ajax list request
  * Add `deleteCallback` option to ajax list init
  * Add js dependent updater [`LC.DependentUpdater`](https://phplucidframe.readthedocs.io/en/latest/ajax-and-javascript-api.html#lc-dependentupdater) in order to change another select dropdown upon on select dropdown change
  * Add a new js function `LC.Page.elementGroup.add()` to allow dynamic elements to add on the form
  * Allow update URL for ajax list js helper
  * Add `createCallback` option for ajax list js helper
  * Add `throbber` flag to list request js function so that it can be off for each request
* Base CSS Changes
  * Add new class `lc-form-input` for form input elements
  * Add `.red` class for button
  * Add spinner animation CSS with `.spinner` class
  * Add style to hide spinner for number inputs
  * Add bootstrap alert classes to message block
  * Change warning box border color

## Updates and fixes in Release 3.0.0

* Change default database collation and charset to `utf8mb4`
* Change `S_PREFIX` to ``__LC__``
* Fix PHP 7.3 warning: `continue` targeting switch is equivalent to "break" ([#3](https://github.com/phplucidframe/phplucidframe/issues/3))
* Rename `setReference()` to [`getReference()`](http://www.phplucidframe.com/api-doc/latest/class-LucidFrame.Core.Seeder.html#_getReference) in [Seeder](https://phplucidframe.readthedocs.io/en/latest/database-seeding.htm).
* Disable translation by default if not multilingual site
* Disable translation by default when only one language is defined
* Render 40* page directly without redirecting
* Remove `inc` schema extension for backward compatibility
* Remove backward compatibility `engine` from db config (use `driver` instead)
* Fix exception handler
* Fix query for duplicate username check validation
* Replace special chars with underscores for query placeholders
* Fix base CSS styles for responsive and other miscellaneous fixes
* Change database table and field name convention
* Fix `AsyncFileUploader` bug
* Fix `schema:update` command for line break parsing on sql statement
* Add `FOREIGN_KEY_CHECKS` in `sqlc` version file
* Add default data attribute for form dialog edit
* Make page loading message center from js instead of css
* Change to semi-colon for schema SQL statement parsing
* Fix file name detect logic in Seeder
* [Add sample auth middleware](https://github.com/phplucidframe/phplucidframe/blob/master/app/middleware/auth.php).
* Fix clear value bug on form clear
* Add condition array empty check in `andWhere()` and `orWhere()`
* Remove the deprecated `Form` and `Page` variables from LC.js
* Add more text inputs on keypress enter detection for form submit
* Bind bootstrap tooltip only for the list container
* Add return type for `db_save()`, `db_update()` and `db_insert()`
* Add example entity file `/app/entity/post.php`
* Make sure foreign key check working for every SQL batch execute
* Remove autofocus in form from js
* Fix recursive utility helpers include
* QueryBuilder: Fix select statement clause ordering
* Skip route matching for CLI commands
* Fix Router for route matching and request methods check
* Add null check in `db_update()`
* Typecast to array if object is given to the global `LC.vars`
* Fix `eval` usage in ajax request helper
* Add `upd_` prefix to placeholders in update query to avoid conflict from condition placeholders
* Fix QueryBuilder placeholder manipulation for condition IN case
* Make array mandatory validation working correctly
* Truncate and foreign key check off for db seeding
* Fix `1:1` relationship generation in SchemaManager
* Fix auto placeholder naming for IN operator
* Change `lc.inc` to `php` extension
* Move `_arg()` to security helper
* Fix `_get()` and `_post()` for two-dimensional array inputs
* Include `lc_namespace` parameter from AsynFileUploader to know where it is invoked from
* Change hook name parameter in AsynFileUploader
* Remove the config `$lc_nullFill` usages
* Fix naming convention for asset version config
* [ConsoleTable](http://www.phplucidframe.com/api-doc/latest/class-LucidFrame.Console.ConsoleTable.html): Fill up the header columns to max row column count
* Change default config date format `d-m-Y` to `d/m/Y`
