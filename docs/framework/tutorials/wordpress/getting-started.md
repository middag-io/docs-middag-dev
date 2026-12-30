---
title: 'wordpress adapter — Getting Started'
---

# Getting started with the WordPress adapter

In this tutorial you build a small WordPress plugin, **Acme Hello**, on top of `middag-io/wordpress`. At the end the plugin has its own kernel, reads configuration through the adapter's config resolver, and answers two REST routes:

- `GET /wp-json/acme-hello/v1/hello`, open to everyone.
- `GET /wp-json/acme-hello/v1/me`, for users who hold the plugin's `acme_hello_read` capability.

The adapter is a library, not a plugin. Your plugin declares one kernel class and the adapter's base kernel does the rest: it builds and caches the container, finds your services, registers the REST routes through the framework's access gate and runs the activation, deactivation and uninstall steps. [Reference — WordPress Adapter](../../reference/adapters/wordpress/) describes what the adapter is; this page walks you through a first working plugin.

::: tip Prefer a complete example?
The [WordPress plugin boilerplate](https://github.com/middag-io/wp-plugin-middag-boilerplate) is a full plugin on the same model: a custom table, REST and admin pages, a settings page, a queued recurring command and an uninstall policy. Start from it with `git clone https://github.com/middag-io/wp-plugin-middag-boilerplate.git`, then `composer install` and `composer init-plugin`. This tutorial builds the smallest plugin by hand, so you see every piece.
:::

## What you need

| Item      | Version                                                                                  |
| --------- | ---------------------------------------------------------------------------------------- |
| PHP       | `^8.3` (8.3, 8.4, 8.5 and 8.6), with the `intl`, `json`, `mbstring` and `pdo` extensions |
| WordPress | 7.0 or 7.1, with pretty permalinks                                                       |
| Composer  | 2.x                                                                                      |

The adapter needs `json`, and `middag-io/framework`, which Composer installs with it, needs `intl`, `mbstring` and `pdo`. The full requirements table is in [Requirements and install](../../reference/adapters/wordpress/#requirements-and-install).

You also need a WordPress site you can install plugins on, a user with the `administrator` role, and [WP-CLI](https://wp-cli.org/) for the checks at the end.

## 1. Create the plugin and install the adapter

Create the plugin folder `wp-content/plugins/acme-hello/` and, inside it, a `composer.json` that maps your namespace to `src/`:

```json
{
  "name": "acme/hello",
  "type": "wordpress-plugin",
  "require": {
    "php": "^8.3"
  },
  "autoload": {
    "psr-4": {
      "Acme\\Hello\\": "src/"
    }
  }
}
```

Install the adapter:

```bash
cd wp-content/plugins/acme-hello
composer require middag-io/wordpress
```

Composer also installs `middag-io/framework`, which the adapter depends on, and the framework's own dependencies, `middag-io/ui` and the Symfony components among them.

## 2. Declare the plugin's facade and model bases

Every plugin has its own facade slot and its own Model slot, so two plugins on one site never read each other's container. Declare the three small classes the kernel names. They hold no code of their own.

`src/Core/HelloFacade.php`:

```php
<?php

declare(strict_types=1);

namespace Acme\Hello\Core;

use Middag\Framework\Kernel\Facade\AbstractFacade;

abstract class HelloFacade extends AbstractFacade
{
    protected static function facadeSlot(): string
    {
        return self::class;
    }
}
```

`src/Core/HelloHookFacade.php`:

```php
<?php

declare(strict_types=1);

namespace Acme\Hello\Core;

use Middag\Framework\Kernel\Facade\HookFacade;

final class HelloHookFacade extends HookFacade
{
    protected static function facadeSlot(): string
    {
        return HelloFacade::class;
    }
}
```

`src/Core/HelloModel.php`:

```php
<?php

declare(strict_types=1);

namespace Acme\Hello\Core;

use Middag\Framework\Persistence\Model;
use Middag\Framework\Persistence\OwnsModelSlot;

abstract class HelloModel extends Model
{
    use OwnsModelSlot;
}
```

## 3. Write the kernel

The kernel is the one class that boots the plugin. It extends the adapter's `WpKernel` and only supplies the plugin's values. Create `src/Core/Kernel.php`:

```php
<?php

declare(strict_types=1);

namespace Acme\Hello\Core;

use Acme\Hello\Http\HelloController;
use Middag\Framework\Bus\DependencyInjection\MessengerOptions;
use Middag\Framework\Kernel\Contract\ConfigResolverInterface;
use Middag\Framework\Kernel\ServiceDiscovery;
use Middag\WordPress\Config\WpConfigResolver;
use Middag\WordPress\Http\Routing\RestRouteRegistrar;
use Middag\WordPress\Runtime\WpKernel;
use Middag\WordPress\Runtime\WpPluginOptions;
use Middag\WordPress\Security\CapabilityRegistrar;
use Middag\WordPress\Security\WpCapabilityMap;
use Symfony\Component\DependencyInjection\ContainerBuilder;

final class Kernel extends WpKernel
{
    /** The domain key an #[Auth] names; the capability map turns it into a WordPress capability. */
    public const string READ_KEY = 'hello.read';

    protected static function plugin(): WpPluginOptions
    {
        return new WpPluginOptions(
            pluginFile: \dirname(__DIR__, 2) . '/acme-hello.php',
            componentName: 'acme-hello',
            tablePrefix: 'acme_hello_',
            capabilities: new WpCapabilityMap(
                [self::READ_KEY => 'acme_hello_read'],
                self::capabilities()->declared(),
            ),
        );
    }

    protected static function facadeBase(): string
    {
        return HelloFacade::class;
    }

    protected static function hookFacade(): string
    {
        return HelloHookFacade::class;
    }

    protected static function modelBase(): string
    {
        return HelloModel::class;
    }

    protected static function messengerOptions(): MessengerOptions
    {
        return new MessengerOptions();
    }

    protected static function moduleDirectories(): array
    {
        return [[
            \dirname(__DIR__, 2),
            'Acme\Hello\\',
            'exclude' => [...ServiceDiscovery::DEFAULT_EXCLUDE, 'Core'],
        ]];
    }

    protected static function services(ContainerBuilder $builder): void
    {
        // ACME_HELLO_* environment variables first, then acme_hello_* options.
        $builder->register(ConfigResolverInterface::class, WpConfigResolver::class)
            ->setArguments(['ACME_HELLO_', 'acme_hello_']);
    }

    protected static function onActivate(): void
    {
        self::capabilities()->register();
    }

    protected static function onDeactivate(): void
    {
        self::capabilities()->unregister();
    }

    protected function wire(): void
    {
        $this->on('rest_api_init', static function (): void {
            $rest = static::get(RestRouteRegistrar::class);
            $rest->addController(HelloController::class);
            $rest->register();
        });
    }

    private static function capabilities(): CapabilityRegistrar
    {
        return new CapabilityRegistrar(['administrator' => ['acme_hello_read']]);
    }
}
```

What each part does:

- **`plugin()`** returns the plugin's identity as a `WpPluginOptions`: the main file (its header gives the version), the component name (the REST namespace `acme-hello/v1`, the menu slugs, the text domain), the prefix of the plugin's tables and the **capability map**. The map turns each domain key your code names into a WordPress capability of your own; its second argument is the list of capabilities the plugin grants, taken from the same `CapabilityRegistrar`, so the two cannot drift.
- **`facadeBase()`, `hookFacade()` and `modelBase()`** name the classes of step 2.
- **`messengerOptions()`** declares the plugin's queues. This plugin has none yet; [Queue work and run recurring commands](../../how-to/wordpress/queue) adds one.
- **`moduleDirectories()`** tells the framework's `ServiceDiscovery` where your classes are. Every class under `src/` becomes a service, except `Core/`, the composition root.
- **`services()`** holds the definitions you write by hand. They win over discovery and over the adapter's defaults. Here it writes out the prefixes of the settings, which are the ones the adapter makes of the component name; change them there if you want others ([Configuration resolution](../../reference/adapters/wordpress/configuration#configuration-resolution)).
- **`onActivate()` and `onDeactivate()`** run on activation and deactivation, without a container. They grant and revoke the capability.
- **`wire()`** adds the plugin's entry hooks through `$this->on()`. It runs once, after a good boot. `static::get()` reads a service by id; the adapter's registrars, the router and the settings registrar can be read this way, and so can any id you list in `hostEntries()`.

## 4. Write the REST controller

The controller lists its routes and declares who may call them. It never writes a permission callback: the framework's access gate reads `#[Auth]`. Create `src/Http/HelloController.php`:

```php
<?php

declare(strict_types=1);

namespace Acme\Hello\Http;

use Acme\Hello\Core\Kernel;
use Middag\Framework\Http\Attribute\Auth;
use Middag\Framework\Kernel\Contract\ConfigResolverInterface;
use Middag\WordPress\Http\Contract\RestControllerInterface;
use Middag\WordPress\Http\Controller\AbstractWpRestController;
use Middag\WordPress\Http\Routing\RestRoute;

#[Auth(capabilities: [Kernel::READ_KEY])]
final class HelloController extends AbstractWpRestController implements RestControllerInterface
{
    public function __construct(
        private readonly ConfigResolverInterface $config,
    ) {}

    public function routes(): array
    {
        return [
            new RestRoute('/hello', 'GET', 'hello'),
            new RestRoute('/me', 'GET', 'me'),
        ];
    }

    /** @return array{greeting: string} */
    #[Auth(login: false)]
    public function hello(): array
    {
        return ['greeting' => $this->config->get('greeting', default: 'Hello from Acme')];
    }

    /** @return array{id: int, login: string} */
    public function me(): array
    {
        $user = wp_get_current_user();

        return ['id' => $user->ID, 'login' => $user->user_login];
    }
}
```

- The class-level `#[Auth]` asks for the `hello.read` key, so `/me` needs a logged-in user who holds `acme_hello_read`.
- `#[Auth(login: false)]` on `hello()` opens that one action to everyone. An opt-out counts only in the controller's own body.
- A route that requires login must name a capability: a route with a bare `#[Auth]`, or no `#[Auth]` at all, fails the container build instead of running open to every logged-in user.
- An action returns an array or a Symfony `Response`. An array becomes a JSON response.

Discovery makes the controller a service, and a class that implements `RestControllerInterface` is tagged as a REST controller automatically.

## 5. Write the main plugin file and the uninstall file

The main file loads the autoloader, registers the lifecycle hooks and boots the kernel on `plugins_loaded`. Create `acme-hello.php`:

```php
<?php
/**
 * Plugin Name:       Acme Hello
 * Description:       A first plugin built on the MIDDAG WordPress adapter.
 * Version:           0.1.0
 * Requires at least: 7.0
 * Requires PHP:      8.3
 * Text Domain:       acme-hello
 */

declare(strict_types=1);

use Acme\Hello\Core\Kernel;

defined('ABSPATH') || exit;

require __DIR__ . '/vendor/autoload.php';

register_activation_hook(__FILE__, [Kernel::class, 'activate']);
register_deactivation_hook(__FILE__, [Kernel::class, 'deactivate']);

add_action('plugins_loaded', [Kernel::class, 'init']);
```

WordPress runs `uninstall.php` when the plugin is deleted. Create it next to the main file:

```php
<?php

declare(strict_types=1);

use Acme\Hello\Core\Kernel;

if (!defined('WP_UNINSTALL_PLUGIN')) {
    exit;
}

require __DIR__ . '/vendor/autoload.php';

Kernel::uninstall();
```

Your plugin now looks like this:

```text
acme-hello/
├── acme-hello.php
├── uninstall.php
├── composer.json
├── src/
│   ├── Core/
│   │   ├── HelloFacade.php
│   │   ├── HelloHookFacade.php
│   │   ├── HelloModel.php
│   │   └── Kernel.php
│   └── Http/
│       └── HelloController.php
└── vendor/
```

## 6. Activate the plugin and call it

Activate **Acme Hello** in **Plugins**, or with WP-CLI:

```bash
wp plugin activate acme-hello
```

Activation runs `onActivate()`, so administrators now hold `acme_hello_read`. Call the public route. Replace `https://example.test` with your site's URL:

```bash
curl -s https://example.test/wp-json/acme-hello/v1/hello
```

```json
{ "greeting": "Hello from Acme" }
```

Change the greeting through the config resolver. The option `acme_hello_greeting` is the key `greeting` under your option prefix:

```bash
wp option update acme_hello_greeting 'Hi there'
curl -s https://example.test/wp-json/acme-hello/v1/hello
```

The response now carries `"greeting": "Hi there"`. An environment variable `ACME_HELLO_GREETING` takes priority over the option.

Call the protected route without logging in:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://example.test/wp-json/acme-hello/v1/me
```

```text
401
```

The body is WordPress's REST error with the code `unauthorized`.

A logged-in user without `acme_hello_read` gets `403 forbidden`. An administrator who calls `/me` from the browser gets `{"id": 1, "login": "admin"}`; a browser write would also need the REST nonce ([Call a route from the browser](../../how-to/wordpress/rest-controllers#5-call-a-route-from-the-browser)).

## What can go wrong

- **`Class "Acme\Hello\Core\Kernel" not found`.** The autoloader does not know your namespace. Check the `autoload` block in `composer.json` and run `composer dump-autoload`.
- **The plugin does nothing and an administrator notice says it is inactive.** The boot failed. A boot failure is kept: the plugin stays inert for the request instead of breaking the site, and the cause is in the PHP error log. A common one is a REST route that requires login and declares no capability. Fix it and reload.
- **The route answers `404` with `rest_no_route`.** The kernel did not boot, or `wire()` did not add the controller. Check the `plugins_loaded` action in `acme-hello.php`.
- **`The service "..." cannot be read through ...\Kernel::get(): it reads only facade accessors and ids tagged ...`.** You read one of your own services by id. Inject it into the class that needs it, or list its id in `hostEntries()`.
- **An administrator gets `403`.** The capability was not granted: the plugin was active before you added `onActivate()`. Deactivate and activate it again.
- **Permalinks are plain.** `/wp-json/` needs pretty permalinks. Without them, call `https://example.test/?rest_route=/acme-hello/v1/hello`.

## Next steps

- [REST controllers and routes](../../how-to/wordpress/rest-controllers): attribute routes, request payloads, nonces and bearer tokens.
- [Persistence](../../how-to/wordpress/persistence) and [Repositories](../../how-to/wordpress/repositories): custom tables, posts, users and metadata.
- [Hooks](../../how-to/wordpress/hooks), [Queue work and run recurring commands](../../how-to/wordpress/queue), [Mail](../../how-to/wordpress/mail), [Definitions and settings](../../how-to/wordpress/settings) and [Boot diagnostics](../../how-to/wordpress/diagnostics).
- [Configuration & Identity](../../reference/adapters/wordpress/configuration): the kernel's slots, the boot and lifecycle, and the neutral defaults.
