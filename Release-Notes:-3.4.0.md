## Download

Download at http://www.phplucidframe.com/downloads

## What's New in Release 3.4.0

* Accept default data array in `_entity()` helper
* Add default og image
* Fix default session lifetime duration
* Fix default time zone
* Add `_curl()` helper
* Fix confirm delete modal id for default value
* Add `form_select()` helper to render dropdown easily
* Add file exist check in View block
* Fix regex pattern for URL validation rule
* Add `getList()` in QueryBuilder to return key/value array list
* Include selectize js dropdown in form value clear process
* Allow timestamp in `_fdatetime()` helper
* Add check for session loadable for CLI commands
* Fix lucidframe argv check
* Change directory to the project root from CLI execute
* Send header status code from `_page40x()` helpers
* Add data property to Form helper
* Add test case for URL validation
* Add `tinyint` to schema data types
* Allow default null for `boolean` field type
* Add helper to convert MIME type to file extension
* Force file extension to set if it is empty in file upload
* Change default gc_maxlifetime value
* Escape slashes in directory path processing for `$lc_site`
* Strip tags from page title display helper
* Make translation enabled even if only language configured
* Change form token format
* Remove meta keywords
* Add `db_findColumn()` helper to fetch a single field
* Add `$lc_sharedNamespaces` config to share auth session name
* Update QueryBuilder to check if a field value has quoted table name and field name
* Implement error logging in production mode or error reporting off
* Allow asset version appended to image path from `_img()` helper
* Encode `LC.sites` value
* Add deprecated warning to `__script()` hook removal
* Set page title by default for SEO meta tag title
* Add check for `HTTP_USER_AGENT`
* Add mandatory check for command required option
* Fix query condition builder for multiple conditions
* Make `_g()` helper available ASAP on bootstrap
* Add `host` option to `env` so that `_host()` helper returns it as fallback
* Rename `parameter.env.inc` to `env.inc`
* Autoload directory in recursive way
* Fix default value type in schema diff
* Fix file name parsing in log helper
* Add `getResultArray()` method to QueryBuilder
* Fix flash set default structure and add html return option in flash get
* Make env mode available to js
* Add return option to `_json()` helper
* Update router for closure page callback

## Updates and fixes in Release 3.4.0

* Fix router to find `view.php` earlier

