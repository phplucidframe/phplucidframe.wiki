## Download

Download at http://phplucidframe.sithukyaw.com/downloads

## What's New in Release 1.2.0

* `db_and()` and `db_or()`, formerly `db_conditionAND()` and `db_condtionOR()`, are fully integrated into `db_update()`, `db_delete()` and `db_delete_multi()`. `db_select()` is WIP.
* Improved query condition builder with complex condition of `AND/OR`.
* Added more operators for query condition builder - `IN`, `NOT IN`, `NOT NULL`, `BETWEEN`, `NOT BETWEEN`, `LIKE`, `NOT LIKE`.
* Added `db_extract()` to perform a database query and get an array of all results, that's for the ones who don't care about extra looping performance and want to set a variable array to view.
* Added `db_prq()` to print the built query without executing the query for debugging and testing. This enables the next call `db_query()` to return the query built rather than executing the query until `db_prq(false)` is invoked. `db_queryStr()` is an alternative way, but it should only be called just after executing the query with`db_query()`.
* Simpler and faster output flush method which also adds HTML attributes - `class` for IE, `lang` and microdata to `<html>` tag. (IE conditional statements are removed).
  * `class="[user-class] ie ieX [lang]"` where `[user-class]` is the already-provided class (if any), `X` is the IE version using, `[lang]` is the current language code if it is a multi-lingual site. This was formerly done by IE conditional statements which hard-coded IE versions. Now, IE version is parsed from the user agent string.
  * `lang="xx"` where `xx` is the current language code if it is a multi-lingual site.
  * The default microdata `itemscope itemtype="http://schema.org/WebPage"` which can be overridden by each page.
* New function `_minifyHTML()`, which was formerly embedded in the core, can be called externally.
* HTML data attribute `data-date-format` is allowed to customize jquery datepicker `dateFormat` option.
* AJAX form compatible with CKEditor.
* Added Google+ markup template.
* The hook `__flush` now behaves like the override.

## Minor Changes & Bug Fixes

* Fixed dot notation access to overwrite the existing key simply rather than pushing into the array.