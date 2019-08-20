***
*This is only valid for PHPLucidFrame version 2.0 only*
***

PHPLucidFrame provides a sample administration module to try out and to check the code sample for scaffolding purpose. There are a few steps you have to do before try out:

1. Download Boilerplate Code
2. Create a New Database
3. Configure Database Setting
4. Import the Database
5. Import the Sample Data
6. Configuration of Sub-directory for additional site root and namespace
7. Configure Prerequisites for the Auth Module

## 1. Download Boilerplate Code

- [Download the boilerplate code 1.0](https://github.com/phplucidframe/admin-boilerplate/archive/v1.0.0.zip) and extract it.
- Change the directory name to `admin`
- Put it into your phplucidframe project `app` directory, so it should be `/YourProjectName/app/admin`

## 2. Create a New Database

Create a new database `lucid_sample`.
  

## 3. Configure Database Setting

Let's say, the db namespace is `sample`, add this in `/inc/parameters/development.php` for `db`:

		// ...
        'sample' => array(
            'engine'    => 'mysql',
            'host'      => 'localhost',
            'port'      => '',
            'database'  => 'your_db_name',
            'username'  => 'your_db_username',
            'password'  => 'your_db_pwd',
            'prefix'    => '',
            'collation' => 'utf8_general_ci'
        ),


And add this in `/inc/config.php` for `$lc_databases`

		// ..
	    'sample' => array(
	        'engine'    => _p('db.sample.engine'),
	        'host'      => _p('db.sample.host'),
	        'port'      => _p('db.sample.port'),
	        'database'  => _p('db.sample.database'),
	        'username'  => _p('db.sample.username'),
	        'password'  => _p('db.sample.password'),
	        'prefix'    => _p('db.sample.prefix'),
	        'collation' => _p('db.sample.collation')
	    ),

Change the default db source to `sample`.

	# $lc_defaultDbSource: The default database connection
	$lc_defaultDbSource = 'sample';    

## 4. Import the Database

Since PHPLucidFrame provides `/db/schema.sample.php`, open your command line or terminal based on the project root and run the following command to import the database structure:

	php lucidframe schema:load sample

## 5. Import the Sample Data

PHPLucidFrame also provides a set of sample data in `/db/seed/sample/`. Import them by running the command:

	php lucidframe db:seed sample


## 6. Configuration of Sub-directory for additional site root and namespace

Configure `$lc_sites` in `/inc/config.php` to consider the directory `/app/admin` as an additional site root and namespace. It lets PHPLucidFrame know to include the files in the following directories without specifying the directory name "/admin" explicitly in every include:

 *   `/app/admin/assets/css`
 *   `/app/admin/assets/js`
 *   `/app/admin/helpers`
 *   `/app/admin/inc`

For example, `_css('base.css')` will look for `/app/admin/assets/css/base.css` while you are in the directory `admin` and it will look for `/assets/css/base.css` while you are in the site root. This also makes the session apart from the site root.

#### Syntax
  	array(
  		'virtual_folder_name (namespace)'  => 'physical_folder_name_directly_under_app_directory'
  	)

Here is the default configuration:

  	$lc_sites = array(
  		'admin'  => 'admin'
  	)    
    
You could also set `'lc-admin' => 'admin'`, then you can access http://localhost/phplucidframe/lc-admin.

## 7. Configure Prerequisites for the Auth Module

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
    
That's all! You can browse and run `http://localhost/phplucidframe/admin` or `http://localhost/YourProjectName/admin`. The default sample admin username is `admin` and just leave password blank.