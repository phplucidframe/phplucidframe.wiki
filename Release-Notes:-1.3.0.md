## What's New in Release 1.3.0

* Added **AsynFileUploader** (Asynchronous File Uploader) which is Ajax-like file uploader with instant preview and that is compatible with Ajax form. See its usage in [the section 11.2 of the documentation](http://phplucidframe.sithukyaw.com/cookbook) and [example code](https://github.com/cithukyaw/LucidFrame/tree/dev/app/example/asyn-file-uploader).
* Added file upload error handling and returning error API, e.g., `$instance->getError()`.
* Changed `@return` API of `File->upload()` returning the complete file upload information of `name`, `fileName`, `extension`, `dir` and `uploads` - ```array('name' => 'Name of the input element', 'fileName' => 'The original file name', 'extension' => 'The selected and uploaded file extension', 'dir' => 'The uploaded directory', 'uploads' => array('dimension (WxH) or index' => 'The uploaded file name like return from basename()'));```
* Added general Getter function to the File class such as `$instance->get('propertyName')`.
* Added a private property `name` to the File class, which can be set via the constructor and can be get through `$instance->get('name')`.
* Added a private property `originalFileName` to the File class, which can be get through `$instance->get('originalFileName')`.
* A script out of auto-bootstrap is allowed to bootstrap explicitly using `chdir('/path/to/root');` and `require_once('bootstrap.php');`.
* Added a global variable of clean route without query string which could be accessible through `_cfg('cleanRoute')` in PHP and `LC.cleanRoute` in JS.
* `db_extract()` returns an array of key/value list only when the query given has two fields to be retrieved and they have the field aliases `"key"` and `value` respectively.

## Minor Changes & Bug Fixes

* Return `false` from `db_extract()` when there is no record found.
* Added logo 180x180px.
* Removed special characters from the uploaded file name.
* Renamed the routes configuration variable according to the standard.
* Skip validations if the option `rules` is not provided
* Added VeriSign user agent identification check in `_isBot()`.
* Fixed CSS for thumbnail, font-size, table div.
* Updated social icons including [new Google+ icon](http://goo.gl/PCfSvO).