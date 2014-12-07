## 1. Clone repo
`git clone https://github.com/bruno-barros/w.eloquent.git`

## 2. Run composer
`composer install`

## 3. Create the .env file.

For local environment: `.env.local.php`

For production: `.env.php`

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

## 4. Install Wordpress
Access your home url and install Wordpress.

You are done!