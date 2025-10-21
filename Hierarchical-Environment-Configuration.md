Configuration management augments the built-in [Mako configuration management](https://makoframework.com/docs/11.4/getting-started:configuration).

The base configuration is stored in `app/config/` and can be overridden by environment-specific files in `config/<env_name>/`. The hierarchical pattern is accomplished by referencing the parent (usually base) config, and changing only the necessary values. For example, `app/config/dev/application.php` should look like this:

```php
<?php
return (function() {
	$application = require(__DIR__.'/../application.php');
	$application['timezone'] = 'America/Denver';
	return $application;
})();
```

This pattern uses an immediately-invoked function expression (IIFE) to avoid defining a global function, but still allows loading the base config, modifying it, and returning the new config array.