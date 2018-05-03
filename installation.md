# installation 

***

First, pull in the package through Composer.

`composer require webazin/Comment`
or add this in your project's composer.json file .

`"require": {`
  `"webazin/Comment": "dev-master",`
`}`
And then include the service provider within **app/config/app.php**.

`'providers' => [`
    `webazin\Comment\CommentServiceProvider::class`
`];`