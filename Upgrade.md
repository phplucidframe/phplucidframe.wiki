## Upgrading from Previous Versions

From time to time, there will be minor updates to LucidFrame core. If the release is designated as a security update, you should apply the update as soon as you can. Otherwise, you may choose to apply the update at any time to receive the bug fixes it contains. There are also major release upgrades; these you may want to apply so you have all the new and powerful features.

This document describes how to update/upgrade your LucidFrame site from one version to another version; for example, from **1.2.0** to **1.3.0**, or from **1.0.0** to **1.3.0**.

### Definitions

* If you are upgrading to LucidFrame version **x.y.z**, then **x** is known as the major version number, and **y.z** is known as the minor version number. The download file will be named LucidFrame-x.y.z.zip (or LucidFrame-x.y.z.zip).
* All directories mentioned in this document are relative to the directory of your LucidFrame installation.
* Make a full backup of all files, directories, and your database(s) before starting, and save it outside your LucidFrame installation directory.

## How to Upgrade

1. Make a full backup of all files, directories, and your database(s) before starting, and save it outside your current LucidFrame installation directory.
2. Remove all files located in LucidFrame's root directory:
   * `.editorconfig`
   * `.gitignore`
   * `.htaccess` (any modification to this file will have to be re-applied manually later)
   * `bootstrap.php`
   * `CONTRIBUTING.md`
   * `index.php`
   * `LICENSE`
   * `robots.txt` (any modification to this file will have to be re-applied manually later)
   * `VERSION`
3. Remove the original install files in the `css` directory. If you added any custom files in that directory, keep them otherwise you can remove the entire `css` directory.
4. Remove the `helpers` directory.
5. Remove the original install files in the `images` directory. If you added any custom files in that directory, keep them otherwise you can remove the entire `images` directory.
6. Remove the `/inc/tpl` directory and remove the following files of the `inc` directory:
   * `asyn-file-uploader.php`
   * `bootstrap.php`
   * `config.default.php`
   * `lc.inc`
   * `README.txt`
   * `site.config.default.php`  

   Keep the other files such as `.secret`, `config.php`, `site.config.php` and any custom files you added in the `inc` directory.
7. If you don't have any custom files added in the `js` directory, remove the entire `js` directory, otherwise just remove the following files:
   * `jquery-x.y.z.min.js`
   * `jquery-ui-x.y.z.custom.js`
   * `jquery-ui-x.y.z.custom.min.js`
   * `LC.js`
8. Download the latest recommended LucidFrame release from http://phplucidframe.sithukyaw.com to a directory outside of your web root. Extract the archive. Copy the files (mentioned in the step 2) and the directories `css`, `helpers`, `images`, `inc`, `js` into your LucidFrame directory.
9. Re-apply any modifications to files such as `.htaccess` or `robots.txt`.
10. Compare the changes of `/inc/config.default.php` from the previous version. See the figure below. If there is any changes, apply them to your `/inc/config.php`.
11. Compare the changes of `/inc/site.config.default.php` from the previous version. See the figure below. If there is any changes, apply them to your `/inc/site.config.php`.
12. Compare the changes of `/inc/tpl/head.php` from the previous version. See the figure below. If there is any changes, apply them to your `/app/inc/tpl/head.php`.
13. If you used and updated the original install `/css/base.css`, compare the changes of `/css/base.css` from the previous version and if there is any changes, apply them to the file.

![Comparing Changes](http://phplucidframe.sithukyaw.com/images/lucidframe-comparing-changes.png)
