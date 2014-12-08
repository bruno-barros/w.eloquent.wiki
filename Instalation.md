## 1. Clone repo
`git clone https://github.com/bruno-barros/w.eloquent.git`

## 2. Run composer
`composer install`

## 3. Create the .env file.

For `local` environment: `.env.local.php`

For `production` environment: `.env.php`

* These files shouldn't be versioned.

```
<?php
return array(
        
	// these are required

	// if the .env.local.php is present the environment will be set to 'local'
	// by default, but you can set a personal environment configuration for some
	// part of the application
	'APP_ENV'     => 'local',

	'APP_THEME'   => 'base',

	'DB_NAME'     => 'weloquent',
	'DB_USER'     => 'root',
	'DB_PASSWORD' => '',
	'DB_HOST'     => 'localhost',
	'DB_PREFIX'   => 'wp_',
	'WP_HOME'     => 'http://localhost/weloquent',
	'WP_SITEURL'  => 'http://localhost/weloquent/cms',

	// from now on make the variables you want

	'my-private-key' => 'foo',

);
```

## 4. Install Wordpress
Access your home url and install Wordpress.

You are done!