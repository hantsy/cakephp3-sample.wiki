#Create a CakePHP3 project

CakePHP3 embraced [Composer](http://getcomposer.org) and used it as  dependency management tool. 

## Install Composer

There are some several approaches to install [Composer](http://getcomposer.org).

* [Composer](http://getcomposer.org) official website provides an installer for Windows system, you can download it and install it globally. And it will append the `composer` command into your `PATH` environment variable.
* Or install it into your project root folder as need.
		
		curl -s https://getcomposer.org/installer | php

## Generate project skeleton

Now you can generate a new project via `Composer` command line.

	php composer.phar create-project --prefer-dist cakephp/app [app_name]

or 
		
	composer create-project --prefer-dist cakephp/app [app_name]
 
if you installed composer globally.

Please be patient, the whole progress could take some minutes, it depends on your network traffic. 

Composer will complete the following work for you.

1. Get the project template from remote server, and extract the files into your local system.
2. Install dependencies which is defined in the `composer.json` file.
3. Generate PSR-0 compatible `autoload` file for this project.

After it is done, your project folder structure should look like.

	/cake_install/
	    bin/
	    config/
	    logs/
	    plugins/
	    src/
	    tests/
	    tmp/
	    vendor/
	    webroot/ (this directory is set as DocumentRoot)
	    .gitignore
	    .htaccess
	    .travis.yml
	    composer.json
	    index.php
	    phpunit.xml.dist
	    README.md



## Configure database

1. Create a new database named `cake_blog` in MySQL server. Make sure MySQL is running, open your terminal, execute `mysql` command to start up MySQL console.

		mysql -uroot -p #<press enter to input root password> 
        create database cake_blog default charset utf8 COLLATE utf8_general_ci;

		grant all on cake_blog.* to 'cakeuser'@'localhost' identified by 'cakepwd';

2. Execute the following the scripts in MySQL console to create `articles` table and add some initial data.

		
		/* First, create our articles table: */
		CREATE TABLE articles (
		    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
		    title VARCHAR(50),
		    body TEXT,
		    created DATETIME DEFAULT NULL,
		    modified DATETIME DEFAULT NULL
		);
		
		/* Then insert some articles for testing: */
		INSERT INTO articles (title,body,created)
		    VALUES ('The title', 'This is the article body.', NOW());
		INSERT INTO articles (title,body,created)
		    VALUES ('A title once again', 'And the article body follows.', NOW());
		INSERT INTO articles (title,body,created)
		    VALUES ('Title strikes back', 'This is really exciting! Not.', NOW());
	
3. Edit `config/app.php` file, and modify database configuration.


		return [
		    // More configuration above.
		    'Datasources' => [
		        'default' => [
		            'className' => 'Cake\Database\Connection',
		            'driver' => 'Cake\Database\Driver\Mysql',
		            'persistent' => false,
		            'host' => 'localhost',
		            'username' => 'cakeuser',
		            'password' => 'cakepwd',
		            'database' => 'cake_blog',
		            'encoding' => 'utf8',
		            'timezone' => 'UTC'
		        ],
		    ],
		    // More configuration below.
		];


  	Configure `Security.salt`.

		
		'Security' => [
		    'salt' => 'something long and containing lots of different values.',
		],	

   	By default, if you created the project skeleton  from `bake` command line, the	`Security.salt` should be generated and set for you.
   
	    'Security' => [
	        'salt' => '68ddfbeff8d441267375691c0cf7479734e18978eb1e272f2a83c0f39d93c77c',
	    ],

Now you can run the project in built-in web server via `bin/cake server`. Then navigate to [http://localhost:8765](http://localhost:8765), the home page will display all configurations for this project. If there are errors in configuration, some errors will be displayed. Fix your errors, and fresh the home pages to verify it works.


![homepage](home.png)


## Troubleshooting

1. For Linux or Mac user, if you got some errors indicate you have no privileges of `tmp` and `logs`. Please make sure that `tmp` and `logs` folder can be written, execute the following commands to change the owner and privileges of these two folders.

	chown -R www-data tmp
    chown -R www-data logs
    chmod a+rwx -R tmp 
    chmod a+rwx -R logs