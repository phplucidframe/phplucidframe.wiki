[Savant](http://phpsavant.com/) is a powerful but lightweight object-oriented template system for PHP. Unlike other template systems, Savant by default does not compile your templates into PHP; instead, it uses PHP itself as its template language so you don't need to learn a new markup system.

You can easily integrate it into LucidFame. Here are the few steps you need to do:

## Download Savant

Download Savant3 at http://phpsavant.com/download. Extract the archive download into the directory `/vendor` making sure there is `/vendor/Savant/Savant3.php`.

## Auto-load Savant

Make it available throughout your site by using `_loader()` in `/inc/autoload.php`:

    _loader('Savant3', VENDOR . 'Savant/');

##  Define your template file path

If you have a separate directory for your template view files, define the `template_path`.

	$lc_savantOptions = array(
		'template_path' => array('path/to/view')
	);
    
If your template file is at the same location with your controller logic, define the `template_path` with the current route using `_r()`.

	$lc_savantOptions = array(
		'template_path' => array(_r())
	);
    
It should be defined in `/inc/site.config.php` or `/app/inc/site.config.php`.
    
## Controller Logic

Assuming that you have a page http://www.example.com/books and you could have a directory `/app/books/` and the file `/app/books/index.php` which is the business logic script. It creates or accesses data, manipulates the data, and then sends the data to the template. You could also have `/app/books/query.php` to be included in `/app/books/index.php`.


    <?php
    /** 
     * /app/books/index.php
     */
    
	// Ceate an Savant3 instance.
	$tpl = new Savant3($lc_savantOptions);

	// Create a title.
	$name = "Some Of My Favorite Books";

	// Generate an array of book authors and titles.
	$booklist = array(
		array(
			'author' => 'Hernando de Soto',
			'title' => 'The Mystery of Capitalism'
		),
		array(
			'author' => 'Neal Stephenson',
			'title' => 'Cryptonomicon'
		),
		array(
			'author' => 'Milton Friedman',
			'title' => 'Free to Choose'
		)
	);

	// Assign values to the Savant instance.
	$tpl->title = $name;
	$tpl->books = $booklist;

	// Display a template using the assigned values.
	$tpl->display('books.tpl.php');
    

## View Logic: books.tpl.php

This is the template script; it takes the data passed to it by the controller logic and formats it for display. The following code is the "books.tpl.php" file called by `$tpl->display()` above.

    <!DOCTYPE html>
	<html>
	<head>
		<title><?php echo _title($this->title); ?></title>
		<?php include( _i('inc/tpl/head.php') ); ?>
	</head>
	<body>
		<?php include( _i('inc/tpl/header.php') ); ?>
		<h1>This is Savant3 template integration</h1>

		<?php if (is_array($this->books)): ?>

			<!-- A table of some books. -->
			<table class="list" cellspacing="0" cellpadding="0">
				<tr>
					<th class="tableLeft">Author</th>
					<th>Title</th>
				</tr>
				<?php foreach ($this->books as $key => $val): ?>
					<tr>
						<td><?php echo $this->eprint($val['author']); ?></td>
						<td><?php echo $this->eprint($val['title']); ?></td>
					</tr>
				<?php endforeach; ?>
			</table>

		<?php else: ?>

			<p>There are no books to display.</p>

		<?php endif; ?>
		<?php include( _i('inc/tpl/footer.php') ); ?>
	</body>
	</html>