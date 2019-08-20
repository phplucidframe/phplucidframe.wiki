***
*This is only valid for the version >= 2.1*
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

- [Download the boilerplate code](https://github.com/phplucidframe/admin-boilerplate/archive/v2.1.0.zip) and extract it.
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

Change the default db source to `sample`.

	# $lc_defaultDbSource: The default database connection
	$lc_defaultDbSource = 'sample'; 

Note: As this is an example, we are using another new namespace `sample`. For real project, you can use the `default` namespace without adding a new one.   

## 4. Import the Database

Since PHPLucidFrame provides `/db/schema.sample.php`, open your command line or terminal based on the project root and run the following command to import the database structure:

	php lucidframe schema:load

## 5. Import the Sample Data

PHPLucidFrame also provides a set of sample data in `/db/seed/sample/`. Import them by running the command:

	php lucidframe db:seed


## 6. Configuration of Sub-directory for additional site root and namespace

Configure `$lc_sites` in `/inc/config.php` to consider the directory `/app/admin` as an additional site root and namespace. It lets PHPLucidFrame know to include the files in the following directories without specifying the directory name "/admin" explicitly in every include:

 *   `/app/admin/assets/css`
 *   `/app/admin/assets/js`
 *   `/app/admin/helpers`
 *   `/app/admin/inc`

For example, `_css('base.css')` will look for `/app/admin/assets/css/base.css` while you are in the directory `admin` and it will look for `/assets/css/base.css` while you are in the site root. This also makes the session apart from the site root.

      array(
          'virtual_folder_name (namespace)'  => 'physical_folder_name_directly_under_app_directory'
      )

Here is the default configuration:

    $lc_sites = array(
        /* 'virtual_folder_name (namespace)'  => 'path/to/physical_folder_name_directly_under_app_directory' */
        'admin' => 'admin'
    ); 

This will make admin panel accessible at http://localhost/phplucidframe/admin. 

If you want to make your admin path secret, let's say you want to access like http://localhost/phplucidframe/lcadm. 
You can change the settings as below:
- `'lcadm' => 'admin'` for `$lc_sites` in `/inc/config.php`
- `$lc_baseDir = 'lcadm';` in `/app/admin/inc/site.config.php`;

## 7. Configure Prerequisites for the Auth Module

You have to configure `$lc_auth` in `/inc/config.php`. According to the sample data provided, the configuration could be as below:

    # $lc_auth: configuration for the user authentication
    $lc_auth = array(
        'table' => 'user', // table name, for example, user
        'fields' => array(
            'id'    => 'uid',  // PK field name, for example, user_id
            'role'  => 'role'   // User role field name, for example, user_role
        ),
        'perms'  => array(
            // allowed permissions
        ),
        'block'  => array(
            // blocked permissions
        )
        /* // for example
            'perms' => array( // editor is not allowed for post deletion
                'editor' => array('post-list', post-add', 'post-edit'),
                'admin' => array('post-list', post-add', 'post-edit', 'post-delete')
            ),
            'block' => array( // editor is denied for post deletion
                'editor' => array('post-delete'),
                'admin' => array() // no action is blocked for admin
            )
            // you don't have to use both - "perms" and "block",
            // according to the above configuration, both are same concept
            // just pick up the one that suits to your need
        */
    );
    
That's all! You can browse and run `http://localhost/phplucidframe/admin` or `http://localhost/YourProjectName/admin`. The default sample admin username is `admin` and just leave password blank.