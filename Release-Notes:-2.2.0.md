## Download

Download at http://www.phplucidframe.com/downloads

## What's New in Release 2.2

* Allow console command definition as class. You can now implement your own console command in two ways - a callback function or a class. [Check the documentation](https://phplucidframe.readthedocs.io/en/latest/the-lucidframe-console.html#creating-a-basic-command).

## Updates and fixes in Release 2.2.0

* Add prefix parameter to `_randomCode()` utility function
* Print out table seeded information from seeder
* Fix `db_insert()` to check `created` and `updated` fields are provided explicitly
* Remove deprecated config `$lc_user_DBAutoFields`
* Remove `mcrypt` extension requirement from composer
* Fix `env` command to allow test environment
* Fix error handling