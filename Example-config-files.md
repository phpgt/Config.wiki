An application's configuration is stored in INI files. Each file is split into sections, and each section contains key-value pairs.

Here is a simple `config.ini`:

```ini
[app]
namespace=MyApp
debug=true

[database]
driver=mysql
host=localhost
schema=myapp
port=3306
username=app_user
password=app_pass

[stripe]
api_key=pk_test_80dbaff1f54f61fe104ce87832ae6c4e
secret_key=sk_test_de297e4be8dbc589d309ba04541d58db
```

In this example we can see three sections:

+ `[app]` for application-wide settings
+ `[database]` for connection details
+ `[stripe]` for payment platform API credentials

The keys within a section are later accessed using dot notation such as `database.host` or `stripe.secret_key`.

## Override files

Most applications need different configuration in different environments. Rather than duplicating the entire config file, this library allows smaller override files to replace only the values that change.

For example, a production override file might look like this:

```ini
[database]
host=live-db.example.com
username=live-example
password=260d153ad1bc8b5b

[stripe]
api_key=pk_live_b3d585b7ef94ba3f2fe0645e046834e2
secret_key=sk_live_322c5de70ec80aa99c33280b0b8516fe
```

Only the keys that need to change have to be present. Everything else is inherited from the earlier config files.

> [!NOTE]
> It's important to not store API keys within version control. In the examples above, we're assuming the config values are placed in override files manually, or generate on-the-fly by the `config-generate` script.

## Typed values

When the INI files are parsed, PHP's typed INI scanner is used. This means values such as booleans and integers are preserved rather than always being treated as plain strings.

For example:

```ini
[app]
debug=true
workers=4
cache_ttl=60
```

These can then be read with typed getters:

```php
$debug = $config->getBool("app.debug");
$workers = $config->getInt("app.workers");
$cacheTtl = $config->getInt("app.cache_ttl");
```

## Naming conventions

The factory looks for config files in a fixed order:

+ `config.default.ini`
+ `config.ini`
+ one development file (`config.dev.ini` or `config.development.ini`), if selected
+ `config.deploy.ini`
+ one staging or production file, if selected

Development, staging and production files are mutually exclusive, including aliases. See [[Automatically loading config]] for the complete rules.

If an environment variable exists for a key, it takes precedence over the file value. Dots are replaced with underscores, so `database.password` becomes `database_password`.

***

In the next section we will look at [[Automatically loading config]].
