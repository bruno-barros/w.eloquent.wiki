1. Create the .env file.

For local environment: `.env.local.php`
For production: `.env.php`

.env*.php example
`
<?php
return array(

	'APP_ENV'     => 'local',

	'APP_THEME'   => 'base',

	'DB_NAME'     => 'weloquent',
	'DB_USER'     => 'root',
	'DB_PASSWORD' => '',
	'DB_HOST'     => 'localhost',
	'DB_PREFIX'   => 'w_',
	'WP_HOME'     => 'http://localhost/weloquent',
	'WP_SITEURL'  => 'http://localhost/weloquent/cms',

);
`