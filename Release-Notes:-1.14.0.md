## Download

Download at http://phplucidframe.github.io/downloads

## What's New in Release 1.14.0

* Add a new feature **Schema Manager** to manger your database schema. It allows multiple database schema to define in `/db`. Example `/db/schema.sample.php`.
* Add a new feature **Database Seeding** for the initial seeding of your database with default or sample data. Example `/db/seed/sample`
* Add a new feature to enable **layout mode** and to use layout file - `$lc_layoutMode` and `$lc_layoutName`.
* All `css`, `js` and `images` directories are moved into a new directory `/assets`
* Add a utility function `_json()` to send the header as JSON
* Add a utility function `_dir()` that returns the full system directory path

## Minor Updates

* Add functionality to run `tests/lib.php` and `tests/app.php` separately for library and application respectively
* Make all custom global Javascript variables in `LC.vars`
* Ignore `.secret` from version control.

## Documentation Update

The following are new updates in [PDF documentation](http://phplucidframe.github.io/doc).
- [new section added] 5.3. Layout Mode
- [new section added] 10.10. Schema Manager
- [new section added] 10.11. Database Seeding