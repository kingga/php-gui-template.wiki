# GTool
GTool is a command line interface which helps you do things quickly. Rather than creating a controller manually you could type `php gtool make controller ControllerName "Long Description"` (the long description is optional). Alternatively, you can create your own custom commands and register them as well.

## Existing Commands
### Make
* php gtool make controller ControllerName "Controller description"
* php gtool make model TableName "Models description"
### Build
* php gtool build
  * This command generates a PHAR file from the PHP sources and copies the supporting files into the build directory.

## Registering Custom Commands
To create a command I would recommend you read up on the symfony/console composer library ([link](https://symfony.com/doc/current/components/console.html)).

Once you have created your custom command, open `gtool` in your editor of choice and add the following line:
```php
$app->add(new Namespace\CommandName);
```