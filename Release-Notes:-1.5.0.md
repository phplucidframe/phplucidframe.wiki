## Download

Download at http://phplucidframe.sithukyaw.com/downloads

## What's New in Release 1.5.0

* **SECURITY**: Improve sanitizing methods for `GET` and `POST`.
* **SECURITY**: Improve XSS protection.
* Added database session management. `$lc_session['type']` now accepts two options - `default` or `database`. See [the section 10.8 of the documentation](http://phplucidframe.sithukyaw.com/cookbook).
* Added a new function `db_switch()` to connect different databases. See [the section 10.7 of the documentation](http://phplucidframe.sithukyaw.com/cookbook).
* Upgraded to jquery 1.11.2 and jquery-ui 1.11.4. Moved all jQuery related files into `/js/vendor`.
* Added anonymous closure to the core javascript library. Deprecated usage of `Page` and `Form` must be replaced with `LC.Page` and `LC.Form`
* Added [JSHint](http://jshint.com/docs/). Check out `.jshintrc` in the project root for configuration.
* Added `Form::htmlValue()` that permits you to set the value to a rich text editor or any input where HTML source is required to be rendered.
* Accept array of messages passed to `flash_set()`.
* Added a new function `_host()`.
* Currently connected database name is now available in a global variable `$_DB`.

## Minor Changes & Bug Fixes

* Rename `$lc_defaultDbConnection` to `$lc_defaultDbSource`.
* Added an example page for generic form usage and handling.
* Added more example menus.
* Moved site and environment configuration variables to the top to make them prominent.
* Removed the deprecated `$.browser` usage of jQuery.
* Fixed javascript errors of **AsynFileUploader** in legacy IE versions.
* File existence check in routing.
* The absolute file path is by-passed in `_url()` as it is given.
* Strict usage of some `$_SERVER` variables which are not available in running script in CLI.
* Minimize the method calls of checking language code in URL for better performance.
* A new table `lc_sessions` is added in the sample schema [sample_db_1.5.sql](http://phplucidframe.sithukyaw.com/download/sql/latest) to try out database session.

## Deprecated

* The directory `xhr` to be removed from the core in the future versions.
* `db_conditionAND()` since 1.2.x.
* `db_conditionOR()` since 1.2.x.

## Coding Standard Update

Spaces around control structures are required.
```
# incorrect
if($a){
    foo();
}elseif($b){
    bar();
}else{
    car();
}

# correct
if ($a) {
    foo();
} elseif ($b) {
    bar();
} else {
    car();
}
```
```
# incorrect
while($a){
    foo();
}

# correct
while ($a) {
    foo();
}
```
```
# incorrect
foreach($array as $a){
    echo $a;
}

# correct
foreach ($array as $a) {
    echo $a;
}
```

## Documentation Update

The following are new updates in [PDF documentation](http://phplucidframe.sithukyaw.com/cookbook).  

* `[new section added]` 10.7. Connecting to Multiple Databases
* `[new section added]` 10.8. Database Session

## Next Up

We know that [PHP 5.3 has reached its end of life](http://php.net/supported-versions.php), however, the current minimum PHP requirement of LucidFrame, 5.2 is super-old and super-outdated. Nowadays we believe almost all hosting providers support at least PHP 5.3.x. Thus, **the next version will be changed along with the minimum requirement of PHP to 5.3.x**.
