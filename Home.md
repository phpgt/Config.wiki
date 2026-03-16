[PHP.Gt/Config](https://php.gt/config) provides a simple way to manage application configuration with INI files, override files and environment variables. It keeps configuration grouped into named sections, gives you typed access to values, and provides tools for loading and writing config from both PHP code and the command line.

Configuration tends to spread quickly as applications grow. Here we can keep default values in version control, layer environment-specific overrides on top, and still hand only the relevant section of configuration to the part of the application that needs it.

The library has four main areas:

### 1. Load configuration from files

The `ConfigFactory` looks for a project's `config.ini` files, parses them, and combines them in the correct order.

```php
use Gt\Config\ConfigFactory;

$config = ConfigFactory::createForProject(__DIR__);
```

### 2. Read values safely

The `Config` object supports dot notation and typed getters.

```php
$host = $config->get("database.host");
$port = $config->getInt("database.port");
$debug = $config->getBool("app.debug");
```

### 3. Work with sections

Configuration can be split into logical groups, and an individual `ConfigSection` can be passed to a service that only needs one area of configuration.

```php
$dbConfig = $config->getSection("database");
$password = $dbConfig?->get("password");
```

### 4. Generate or write config files

Deployment config can be created from CI scripts using the bundled `config-generate` command, or by writing a `Config` object back to disk in PHP.

```bash
vendor/bin/config-generate deploy "database.host=staging-db.internal"
```

***

To begin, let us look at some [[Example config files]].
