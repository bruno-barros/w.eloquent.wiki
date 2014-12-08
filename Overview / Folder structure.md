We have Wordpress and Laravel ready to go, but the main goal is to use Wordpress as CMS and the base theme as our main application. So the WP template files will work as they normally do. They will be our first controllers.

If you don't want to use Laravel at all, go ahead and delete the `app` folder, which is the Laravel framework. It has nothing to do with the Laravel components.

The `cms` folder is the Wordpress installation. You shouldn't touch on it.

Your focus will be on `src` folder where the framework and the base theme are.

If you want to use Laravel as API or as part of your application (rendering views), it should work as it normally does. Just point your browser to `/app`. You're running on Laravel with the Wordpress API available inside it. See the `app/index.php`. 

You could change the folder name, or create a virtual host pointing to this folder.
 `app.mydomain.com -> mydomain.com/app`

## Folder structure

```
/app // Laravel framework
/cms // Wordpress installation

/src/framework // w.eloquent framework, classes, support, plugins etc
/src/themes/base // Your app, configs, controllers, models, views, assets etc
/src/languages // Wordpress i18n
/src/mu-plugins // Wordpress must use plugins initializations
/src/plugins // Wordpress plugins
/src/storage // All sort of cached files
/src/uploads // Uploaded contents
```