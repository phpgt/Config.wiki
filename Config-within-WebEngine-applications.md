`PHP.GT/WebEngine` uses this library to load project configuration during the request lifecycle. The framework supplies its own default config first, then your application's config files are layered on top.

In WebEngine, configuration is loaded with `ConfigFactory::createForProject()` using:

+ `vendor/phpgt/webengine/config.default.ini`
+ your project's `config.ini`
+ any local override files such as `config.dev.ini` or `config.production.ini`
+ matching environment variables

This means your application usually does not need to manually create a `Config` object. Instead, WebEngine constructs it and makes it available through the service container.

## Accessing config in page logic

In a page logic class, the config object is available as `$this->config`.

```php
namespace App\Page;

class Checkout {
	public function go():void {
		$currency = $this->config->get("app.currency");
		$isProduction = $this->config->isProduction();
	}
}
```

Here we can see that page logic can read individual values directly, including whether the application is currently running in production mode.

## Injecting config into services

WebEngine's default service loader can also inject the `Config` object into your own classes. This is useful when a service needs multiple values or an entire section.

```php
use GT\Config\Config;
use GT\Config\ConfigSection;

class PaymentGateway {
	public function __construct(
		private ConfigSection $stripeConfig,
	) {}
}
```

Then in a service loader:

```php
use GT\Config\Config;

class ServiceLoader {
	public function __construct(
		private Config $config,
	) {}

	public function loadPaymentGateway():PaymentGateway {
		$stripeConfig = $this->config->getSection("stripe");
		if(!$stripeConfig) {
			throw new RuntimeException("Missing [stripe] config section.");
		}

		return new PaymentGateway(
			$stripeConfig,
		);
	}
}
```

Passing the smallest useful section helps keep services focused. A payment service rarely needs the entire application config, and this style keeps that boundary clear.

## Database integration

WebEngine's default service loader already reads values from the `[database]` section to construct the database connection:

+ `database.driver`
+ `database.schema`
+ `database.host`
+ `database.port`
+ `database.username`
+ `database.password`

Because of that, the most common use of this library inside WebEngine is simply maintaining accurate INI files in the project root.

## Production mode in WebEngine

WebEngine no longer needs an inherited `production=false` setting. Use an application-level `config.dev.ini` to select development explicitly. Without a development file or an explicit false production flag, Config uses production behaviour.

Only one development, staging or production file may be present. Staging has `isStaging() === true` and retains `isProduction() === true`. See [[Automatically loading config]] for aliases and conflict checks.

The WebEngine application-generation follow-up is tracked in [WebEngine #747](https://github.com/phpgt/WebEngine/issues/747).

***

From here, it is useful to return to the main API and continue with [[Working with the Config object]].
