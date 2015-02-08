LucidFrame includes the sample administration module to try out and to check the code sample for scaffolding purpose. The code is in the directory `/app/admin` and you can browse http://localhost/LucidFrame/admin where "LucidFrame" could be your project name.

However, there are a few steps you have to do before try out:

1. Download [sample_db.sql](https://github.com/cithukyaw/LucidFrame/releases/latest) and install it.
2. Configure `$lc_databases` in `/inc/config.php`.
3. Configure `$lc_sites` in `/inc/config.php`.
4. Configure `$lc_auth` in `/inc/config.php` or `/inc/site.config.php`.

**Note**: To try this with data from **sample_db.sql**, you have to keep the content in `/inc/security.salt` unchanged. But, if you work with your own data, you should change it for your security.

## 1. Download sample.db.sql

Download [sample_db.sql](https://github.com/cithukyaw/LucidFrame/releases/latest) and import it via phpMyAdmin or any other GUI tool. The sample database contains the following table structure and a few sample data, but data is not stated here:

	--
	-- Table structure for table `category`
	--

	DROP TABLE IF EXISTS `category`;
	CREATE TABLE IF NOT EXISTS `category` (
	  `catId` int(10) unsigned NOT NULL AUTO_INCREMENT,
	  `slug` varchar(255) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `catName` varchar(200) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `catName_en` varchar(200) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `catName_my` varchar(200) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `created` datetime DEFAULT NULL,
	  `updated` datetime DEFAULT NULL,
	  `deleted` datetime DEFAULT NULL,
	  PRIMARY KEY (`catId`)
	) ENGINE=InnoDB  DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci AUTO_INCREMENT=5 ;
    
	--
	-- Table structure for table `post`
	--

	DROP TABLE IF EXISTS `post`;
	CREATE TABLE IF NOT EXISTS `post` (
	  `postId` int(11) unsigned NOT NULL AUTO_INCREMENT,
	  `slug` varchar(255) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `uid` int(10) unsigned NOT NULL,
	  `postTitle` varchar(255) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `postTitle_en` varchar(255) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `postTitle_my` varchar(255) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `catId` int(10) unsigned DEFAULT NULL,
	  `postBody` text COLLATE utf8_unicode_ci,
	  `postBody_en` text COLLATE utf8_unicode_ci,
	  `postBody_my` text COLLATE utf8_unicode_ci,
	  `created` datetime DEFAULT NULL,
	  `updated` datetime DEFAULT NULL,
	  `deleted` datetime DEFAULT NULL,
	  PRIMARY KEY (`postId`),
	  KEY `uid` (`uid`),
	  KEY `catId` (`catId`)
	) ENGINE=InnoDB  DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci AUTO_INCREMENT=3 ;    
    
	--
	-- Table structure for table `user`
	--

	DROP TABLE IF EXISTS `user`;
	CREATE TABLE IF NOT EXISTS `user` (
	  `uid` int(10) unsigned NOT NULL AUTO_INCREMENT,
	  `slug` varchar(40) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `fullName` varchar(50) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `username` varchar(20) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `password` varchar(45) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `email` varchar(100) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `role` varchar(10) COLLATE utf8_unicode_ci DEFAULT NULL,
	  `isMaster` tinyint(1) unsigned NOT NULL DEFAULT '0',
	  `created` datetime DEFAULT NULL,
	  `updated` datetime DEFAULT NULL,
	  `deleted` datetime DEFAULT NULL,
	  PRIMARY KEY (`uid`)
	) ENGINE=InnoDB  DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci AUTO_INCREMENT=3 ;    

## 2. Configure Database Setting

Configure `$lc_databases` in `/inc/config.php` with your database name and your database settings, for example,

	$lc_databases = array(
		'default' => array(
			'engine' 	=> 'mysqli',
			'host'		=> 'localhost',
			'database'	=> 'lucid_blog',
			'username'	=> 'root',
			'password'	=> '',
			'prefix'	=> '',
			'collation'	=> 'utf8_general_ci'
		)
	);
    
## 3. Configuration of Sub-directory for additional site root and namespace

Configure `$lc_sites` in `/inc/config.php` to consider the directory `/app/admin` as an addtional site root and namespace and to let LucidFrame know to include the files from the directories below without specifying the directory name "admin" explicilty in every include:

 *   /app/admin/css
 *   /app/admin/inc
 *   /app/admin/helpers
 *   /app/admin/js

For example, `_css('base.css')` will look for `/app/admin/base.css` while you are in the directory `admin` and it will look for `/css/base.css` while you are in the site root. This also makes the session apart from the site root.

#### Syntax
  	array(
  		'virtual_folder_name (namespace)'  => 'physical_folder_name_directly_under_app_directory'
  	)

Here is the configuration needed:

  	$lc_sites = array(
  		'admin'  => 'admin'
  	)    
    
You could also set `'lc-admin' => 'admin'`, then you can access http://localhost/LucidFrame/lc-admin.

## 4. Configure Prerequisites for the Auth Module

You must configure `$lc_auth` in `/inc/config.php` or `/inc/site.config.php`, but the recommended way is to copy `$lc_auth` from `/inc/config.php` to `/inc/site.config.php` and then configure in `site.config.php`.

According to the sample data provided, the configuration could be as below:

	$lc_auth = array(
		'table' => 'user', // table name, for example, user
		'fields' => array(
			'id'	=> 'uid', 	// PK field name, for example, user_id
			'role'  => 'role'	// User role field name, for example, user_role
		),
		'perms'	=> array()
	);
    
The default sample user is username: `admin` and password: `password`. As the passwords of the default users are encrypted with the default security salt, you have to keep the salt unchanged to try out.

That's all! You can browse and run http://localhost/LucidFrame/admin or http://localhost/YourProjectName/admin