## Download

Download at http://www.phplucidframe.com/downloads

## What's New in Release 3.5.0

* Minimum PHP requirement is updated to 7.1
* The`orderRand()` function is added in **QueryBuilder**
* **ConsoleTable** updates are added:
  * [Allow to add footer](https://github.com/phplucidframe/console-table/commit/8a3a571f6523e323f28d3a31d9991394c9db75f8) 
  * [Add column alignment feature](https://github.com/phplucidframe/console-table/commit/843bb69c55b9e28519e9e6530b1881eaa072dc7c)
  * [Fix warning "Implicitly marking parameter $data as nullable is deprecated"](https://github.com/phplucidframe/console-table/commit/c903f3147fff746d170de58a29c99689e02ffd0a) (PHP 7.1 required)
* Myanmar phone validate rule is added
* Raw SQL condition is allowed in quick db helper find functions

## Updates and fixes in Release 3.5.0

* A empty string value is skipped for `slugify()`
* The namespace is set for CLI mode
* Autoload `cmd` directories only for cli mode
* The route mismatch error message is updated with more details
* The command list is sorted by alphabetically
* The form modal container exist check is added for default jQuery modal mode
* The `auth_roles()` helper now accepts an array or a list of strings as arguments
* Fix the deprecated warning of null given to `stripos()`
* Cache is disabled for ajax form requests by default.
* Security improvement:
  * Default password hashing is used.
  * The md5 fallback is removed from the encrypt/decrypt process to encourage security secret.
  * CSRF token validation is improved for more security.
  * Weak default secret is removed to encourage using the provided `secret:generate` tool.
  * The hardcoded dev credentials are removed.
  * Session ID on login is regenerated to prevent session fixation.
  * Session security is improved with `secure` and `samesite` flags.
  * The config `$lc_debugLevel` value is moved to each environment parameters.