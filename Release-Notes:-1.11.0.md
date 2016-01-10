## Download

Download at http://phplucidframe.sithukyaw.com/downloads

## What's New in Release 1.11.0

* The LucidFrame Console is added. See [the section 16 of the documentation](http://phplucidframe.sithukyaw.com/cookbook).
* The helper functions for the `Form` helper class are added in replacement of static class method usage. You can continue to use the static class methods, but the `Form` class will be defined in a namespace and then you will have to import it using `use` statement in the next version. So, you are recommended to change the usage as below:
  * `Form::validate()` to `form_validate()`
  * `Form::token()` to `form_token()`
  * `Form::respond()` to `form_respond()`
  * `Form::set()` to `form_set()`
  * `Form::htmlValue()` to `form_htmlValue()`
  * `Form::selected()` to `form_selected()`
  * `Form::checked()` to `form_checked()` 
* The helper functions for the `Validation` helper class are added in replacement of static class method usage. You can continue to use the static class methods, but the `Validation` class will be defined in a namespace in the next version. So, you are recommended to change the usage as below: 
  * `Validation::check()` to `validation_check()`
  * `Validation::addError()` to `validation_addError()` 
  * `Validation::set()` to `validation_set()`
  * `Validation::get()` to `validation_get()`
* The helper functions for the `File` and `AsynFileUploader` classes - `_fileHelper()`, `_asynFileUploader()` are added:
  * `new File()` to `_fileHelper()`
  * `new AsynFileUploader()` to `_asynFileUploader()`
* The helper function for the Pager helper class - `_pager()` is added. You should change `new Pager()` to `_pager()`, but you can still use the instance creation. The `Pager` class will be defined in a namespace in the next version though.
* A helper function to get the current version - `_version()` is added.
* The library files in the directory `/lib` are organized. The directory `helpers` is moved into `/lib`.

## Documentation Update

The following are new updates in [PDF documentation](http://phplucidframe.sithukyaw.com/cookbook).  

* `[new section added]` 16. The LucidFrame Console
