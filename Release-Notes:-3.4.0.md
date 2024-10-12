## Download

Download at http://www.phplucidframe.com/downloads

## What's New in Release 3.4.0

* A new helper function `_curl()` helper
* A new helper function `_mime2ext()` is added to convert MIME type to file extension.
* A new helper function `db_findColumn()` is added to get a column result value of a single entity result from a database query.
* A new helper function `form_select()` is added to render HTML select dropdown easily for array.
* A new method `getList()` in QueryBuilder to to perform a query on the database and return key/value array list.
* A new method `getResultArray()` is added to QueryBuilder to perform a query on the database and return the array of all results in associate array
* A new config `$lc_sharedNamespaces` is added to share auth session name for each sub-site such as
```
$lc_sharedNamespaces = array(
    /* 'virtual_folder_name (namespace)'  => 'shared namespace' */
    // 'admin' => 'default', // if you enable this, the admin site will use 'default' for session name group, otherwise 'admin' as defined above
);
```
* A new option `modalStyle` is added to `LC.List` for bootstrap modal support. The option allows the value to be one of `jquery` or `bootstrap`. Default is `jquery`
```
LC.List.init({
    // ...
    modalStyle: 'bootstrap', // or jquery
    // ...
});
```
* `parameter.env.inc` is renamed to `env.inc`.
* A new option `host` is added to `.env.inc` so that `_host()` helper returns it as fallback.
* The second argument `$data` array for default data is accepted in `_entity()` helper
* The default value `#list-confirm-delete` for confirm delete modal id is added.
* The `data` property (array of data that need to send to the client) is added to Form helper.
* The data type `tinyint` is added to the schema data types
* Default `null` for the `boolean` field type is allowed.
* Error logging is implemented in production mode or when error reporting is off
* Mandatory check for command required option is added.
* HTML return option in `flash_get()` is added as second argument. Default is `true`.
* The env mode is made available to Javascript.
* An boolean option `return` is added to the `_json()` helper. Default is `false`.
* Router is improved for closure page callback. The closure callback is allowed for static page rendering, for example,

```
route('lc_about')->map('/about', function() {
    # /about maps to /app/example/pages/about.php
    $pageTitle = _t('About');
    _app('title', $pageTitle);

    return _app('view')->block('example/pages/about');
});
```


## Updates and fixes in Release 3.4.0

* Default OG image is added.
* Default session lifetime duration is added - 24 minutes for `gc_maxlifetime` and 180 minutes for `cookie_lifetime`.
* Default time zone in config is fixed
* File existence check is added in View block.
* Regex pattern for URL validation rule is fixed.
* [selectize js](https://selectize.dev/) dropdown is included in AJAX form value clear process.
* Unix timestamp is allowed in `_fdatetime()` helper
* Session loadable check is added for CLI commands
* The command `lucidframe` argv check is added
* Directory to the project root is changed from CLI execute
* HTTP header status code is sent from `_page40x()` helpers
* Test cases are added for URL validation
* File extension is forced to set if it is empty in file upload
* Backslashes are escaped in directory path processing for `$lc_site`.
* HTML tags are striped from page title display helper
* Translation is forced to be enabled even if only language configured
* The form token format is changed
* Deprecated meta keywords is removed
* QueryBuilder is updated to check if a field value has quoted table name and field name
* Asset version is appended to image path from the `_img()` helper
* `LC.sites` value is encoded.
* Deprecated warning to `__script()` hook removal is added.
* Page title is set by default for SEO meta tag title.
* Check for `HTTP_USER_AGENT` is added.
* Query condition builder for multiple conditions is fixed.
* The `_g()` helper is made available ASAP on bootstrap.
* Autoload directory in recursive way.
* Default value type in schema diff is fixed.
* File name parsing in log helper is fixed.
* Default array structure for `flash_set()` is fixed
* Middleware class is now behaved as singleton.
* The namespace for File classes is changed to `LucidFrame\Core` from `LucidFrame\File`.

