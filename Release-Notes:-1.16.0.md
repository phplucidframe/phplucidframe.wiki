## Download

Download at http://www.phplucidframe.com/downloads

## What's New in Release 1.15.0

* Add a new command `php lucidframe schema:build`.
* Add client-side sluggable function `LC.Form.slug(str)`.
* Add a utility function `_cr()`, alias of `_cfg('cleanRoute')` to get the clean routing path.
* Allow custom override view. If you set `_cfg('view', 'example')`, then `view_example.php` will be included.

## Minor Updates and Bug Fixes

* Force layout mode off for error pages.
* Check database schema manager object existence in `db_insert()` and `db_update()`.
* Fix menu bar style.
* Fix `twitter:site` meta tag value generation.
* Make sure to return the actual mapped route from `_r()`.
* Fix file include hierarchy manipulation.
* Add form token validation error.
* Allow custom form helper file include.
* Form responder sets form errors.
* Ajax form clear on success if it is not redirected.