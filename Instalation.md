# 1. Create the .env file.

For local environment: `.env.local.php`

For production: `.env.php`

.env*.php example
```
<?php
return array(

	'APP_ENV'     => 'local',

	'APP_THEME'   => 'base',

	'DB_NAME'     => 'weloquent',
	'DB_USER'     => 'root',
	'DB_PASSWORD' => '',
	'DB_HOST'     => 'localhost',
	'DB_PREFIX'   => 'wp_',
	'WP_HOME'     => 'http://localhost/weloquent',
	'WP_SITEURL'  => 'http://localhost/weloquent/cms',

);
```

# 2. Install Wordpress
Access your home url and install Wordpress.

You are done!