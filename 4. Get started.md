## About environment

To the framework the environment is set by the presence of the .env*.php file on the root folder.

```
.env.local.php === local
.env.php === production
```
### Get environment anywhere on the application
```
(new \Framework\Config\Environment(dirname(ABSPATH)))->which()); // local || production
// or
App::getFacadeApplication()['env']; // local || production
```