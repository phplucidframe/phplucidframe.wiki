## Upgrading from Previous Versions

From time to time, there will be minor updates to LucidFrame core. If the release is designated as a security update, you should apply the update as soon as you can. Otherwise, you may choose to apply the update at any time to receive the bug fixes it contains. There are also major release upgrades; these you may want to apply so you have all the new and powerful features.

This document describes generally how to update/upgrade your LucidFrame site from one version to another version; for example, from **1.2.0** to **1.3.0**, or from **1.0.0** to **1.3.0**. There may be specific document for upgrading from a specific version to another version.

### Definitions

* If you are upgrading to LucidFrame version **x.y.z**, then **x** is known as the major version number, and **y.z** is known as the minor version number. The download file will be named **LucidFrame-x.y.z.zip** (or **LucidFrame-x.y.z.tar.gz**).
* All directories mentioned in this document are relative to the directory of your LucidFrame installation.

## How to Upgrade

1. Make a full backup of all files, directories, and your database(s) before starting, and save it outside your current LucidFrame installation directory.
2. Check your current version in the file `VERSION` located in your current LucidFrame installation directory. If you are using LucidFrame **1.11.0 and above**, you can run `php lucidframe --version` in CLI.
3. Remove all files located in LucidFrame's root directory:
   * `.editorconfig`
   * `.gitattributes` (**>=1.11.0**)
   * `.gitignore`
   * `.htaccess` (any modification to this file will have to be re-applied manually after the step 9)
   * `.jshintrc` (**>=1.5.0**)
   * `bootstrap.php` (**>=1.3.0**)
   * `CONTRIBUTING.md`
   * `index.php`
   * `LICENSE`
   * `lucidframe` (**>=1.11.0**)
   * `robots.txt` (any modification to this file will have to be re-applied manually after the step 9)
   * `VERSION`
4. Remove the original install files in the `css` directory. If you added any custom files in that directory, keep them otherwise you can remove the entire `css` directory.
5. Remove the `helpers` directory or for **>=1.11.0**, remove the `lib` directory.
6. Remove the original install files in the `images` directory. If you added any custom files in that directory, keep them otherwise you can remove the entire `images` directory.
7. Remove the `/inc/tpl` directory.
8. Remove the following files of the `inc` directory:
   * `asyn-file-uploader.php` (**>=1.3.0** and **<=1.10.0**)
   * `bootstrap.php` (**<=1.10.0**)
   * `config.default.php` (**>=1.1.0-rc**)
   * `lc.inc`
   * `README.txt`
   * `site.config.default.php` (**>=1.1.0-rc**)  

   Keep the other files such as `.secret` (or `security.salt` in **<=1.1.0 beta**), `config.php`, `site.config.php` and any custom files you added in the `inc` directory.  

   For the version **<=1.1.0 beta**, remove `config.php` and `site.config.php` and any modification made to those files such as database settings, language settings, etc. will have to be re-applied after the step 9. 

   For the version **<=1.0.0**, there is no directory `/inc/tpl` and all files in that directory are relative directly to `/inc`.

9. If you don't have any custom files added in the `js` directory, remove the entire `js` directory, otherwise just remove the following directory and files:
   * `vendor/` (**>=1.5.0**)
   * `jquery-x.y.z.min.js` (**<=1.3.0**)
   * `jquery-ui-x.y.z.custom.js` (**<=1.3.0**)
   * `jquery-ui-x.y.z.custom.min.js` (**<=1.3.0**)
   * `LC.js`
10. Download the latest recommended LucidFrame release from http://phplucidframe.github.io to a directory outside of your web root. Extract the archive. Copy the files (mentioned in the step 3) and the following directories into your LucidFrame directory:
   * `css` 
   * `helpers` or `lib` (as of version 1.11.0, `helpers` is moved into `lib`)
   * `images`
   * `inc`   
   * `js`
11. Re-apply any modifications to files such as `.htaccess` or `robots.txt`.
12. Compare the changes of `/inc/config.default.php` (or `inc/config.php` in **<=1.1.0 beta**) from the previous version. If there is any changes, apply them to your `/inc/config.php`. You can also use an external diff tool such as [WinMerge](http://winmerge.org/), [KDiff3](http://kdiff3.sourceforge.net/), etc.
13. Compare the changes of `/inc/site.config.default.php` (or `inc/site.config.php` in **<=1.1.0 beta**) from the previous version. If there is any changes, apply them to your `/inc/site.config.php`.
14. Compare the changes of `/inc/tpl/head.php` (or `inc/head.php` in **<=1.0.0**) from the previous version. If there is any changes, apply them to your `/app/inc/tpl/head.php` (or `/app/inc/head.php` in **<=1.0.0**).
15. If you used and updated the original install `/css/base.css`, compare the changes of `/css/base.css` from the previous version and if there is any changes, apply them to your `/css/base.css`.

## Comparing Changes

You can compare the changes across the release versions by going to `https://github.com/phplucidframe/phplucidframe/compare/{from-version}...{to-version}`, for example, if you are comparing the changes between v1.10.0 and v1.11.0, you should go to https://github.com/phplucidframe/phplucidframe/compare/v1.10.0...v1.11.0 and check the "File changed"  tab.

![Comparing Changes](http://phplucidframe.sithukyaw.com/images/lucidframe-comparing-changes.png)

---------------------------
## Download

Download at http://phplucidframe.github.io/downloads