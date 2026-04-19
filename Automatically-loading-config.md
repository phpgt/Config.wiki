The easiest way to use this library is through `ConfigFactory`. It looks for known config files, parses each one, and combines them into a single `Config` object.

```php
use GT\Config\ConfigFactory;

$config = ConfigFactory::createForProject(__DIR__);
```

Under the hood, file parsing is performed by `IniParser`, but in most applications there is no need to instantiate the parser directly because the factory already handles file discovery and merge order.

## Load order

Files are loaded in this order:

+ `config.default.ini`
+ `config.ini`
+ `config.dev.ini`
+ `config.deploy.ini`
+ `config.production.ini`

Later files take priority over earlier files. Internally, each later file becomes the base configuration, and any missing values are filled from earlier files.

This means that if `config.ini` contains:

```ini
[database]
host=localhost
schema=myapp
```

and `config.dev.ini` contains:

```ini
[database]
host=dev-db.internal
```

the final values will be:

+ `database.host = dev-db.internal`
+ `database.schema = myapp`

## Loading project defaults first

`createForProject()` accepts a second argument for a default config file outside the project root. This is useful when a framework or shared package wants to supply a baseline config.

```php
$config = ConfigFactory::createForProject(
	__DIR__,
	__DIR__ . "/vendor/example/framework/config.default.ini"
);
```

Any project file can then override those defaults as usual.

## Loading a single file directly

If you want to parse one INI file without the automatic project lookup, call `createFromPathName()` instead.

```php
$config = ConfigFactory::createFromPathName(__DIR__ . "/config.ini");
```

If the file does not exist, `null` is returned.

## Environment variable overrides

Whenever a value is read through `Config::get()`, the environment is checked first. The key name uses underscores instead of dots, so:

+ `app.namespace` becomes `app_namespace`
+ `database.password` becomes `database_password`

For example, here we can override the password without changing any file:

```php
putenv("database_password=super-secret");
echo $config->get("database.password");
```

Non-empty environment variable values take precedence over the INI files.

## Automatic production detection

When `config.production.ini` is part of the loaded set, the factory automatically sets `app.production=true` unless that key is already defined somewhere else.

This gives two ways to decide production mode:

+ define `app.production` explicitly yourself
+ allow the presence of `config.production.ini` to imply production mode

The resulting `Config` object exposes this through `isProduction()`.

***

Now that the config is loaded, the next step is [[Working with the Config object]].
