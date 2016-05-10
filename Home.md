<h3>Swagervel Installation </h3>
<p> <strong>Installation</Strong>

Add the package to composer.json:

"jlapp/swaggervel": "1.0.*@dev"

Then run <> composer update <> command in you cmd

Afterwards Update your service providers require class in your app/config/app.php to

 Jlapp\Swaggervel\SwaggervelServiceProvider::class,

<b>Hurrah!!!</b> you have installed swagger in your laravel project.