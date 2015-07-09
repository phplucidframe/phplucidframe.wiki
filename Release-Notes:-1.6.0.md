## Download

Download at http://phplucidframe.sithukyaw.com/downloads

## What's New in Release 1.6.0

* `Form::validate()` can be now used for input validation by given the array of validations as argument such as `Form:validate($validations)`.
* The File class extends the `SplFileInfo` class that offers a high-level object oriented interface to information for an individual file. `@see` http://php.net/manual/en/class.splfileinfo.php
* Added a default image filter setting applicable to image upload - `$lc_imageFilterSet` in `config.default.php`.
* File API changed for file upload:
  - The uploaded file name fully uses a unique ID instead of original file name + dimension + random 5-letter alphanumeric string.
  - It uses the global setting `$lc_imageFilterSet` by default.
  - The primary image with unique ID name is stored in the given upload directory and thumbnails are created in the new directories according to the configured dimensions.
* Added `AsynFileUploader::getDirFormRequest($name)` to get the upload directory path from REQUEST.
* Added a default translation po file - `\i18n\default.en.po`.
* A new configuration `$lc_auth['block']` and a new function `auth_block($perms)` are added.

## Minor Changes & Bug Fixes

* Removed the deprecated directory `/xhr`.
* Removed the deprecated functions `db_conditionAND()` and `db_conditionOR()`. Use `db_and()` and `db_or()` instead.

## Coding Standard Update

* Replaced tab with 4 spaces for indentation in favor of [PSR-2](http://www.php-fig.org/psr/psr-2/).
* Fixed coding spacings and function/method opening brace position in favor of [PSR-2](http://www.php-fig.org/psr/psr-2/).
