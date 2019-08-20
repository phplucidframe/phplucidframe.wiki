## Download

Download at http://www.phplucidframe.com/downloads

## Updates and fixes in Release 2.1.0

* Remove deprecated config `$lc_homeRouting`
* Fix default length for decimal and float data type in SchemaManager
* Remove `inc/site.config.php` support to encourage to use `app/inc/site.config.php`
* Use db config from parameters so that `$lc_databases` in config.php is not needed to fix anymore
* Fix `inputSelection` method access level
* Make `1:m` definition format to allow one-level table name array
* Remove PHP 5.4 usage
* Add PHP extension requirements in composer.json
* Add more bot strings