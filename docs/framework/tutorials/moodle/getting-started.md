---
title: 'moodle adapter — Getting Started'
---

# Getting started with the Moodle adapter

In this tutorial you build a small Moodle plugin, **Acme Hello** (`local_acmehello`), on top of `middag-io/moodle`. At the end the plugin has its own kernel, reads its configuration through the adapter's config resolver, and answers two JSON routes under its own entry script:

- `GET /local/acmehello/index.php/api/hello`, open to everyone.
- `GET /local/acmehello/index.php/api/me`, for users who hold the plugin's `local/acmehello:read` capability.

The adapter is a library, not a plugin. Your plugin declares one kernel class and one composition root. The adapter's base kernel does the rest: it boots the container once per request, keeps it apart from every other plugin's, routes the request through the framework's access gate and emits the response through Moodle. [Reference — Moodle Adapter](/framework/reference/adapters/moodle/) describes what the adapter is; this page walks you through a first working plugin.

::: tip Prefer a complete example?
The [Moodle plugin boilerplate](https://github.com/middag-io/moodle-local_middagboilerplate) is a full plugin on the same model: an Inertia page rendered with React, a JSON API, a queued command, a recurring command, typed table descriptors and a privacy provider. Start from it with `git clone https://github.com/middag-io/moodle-local_middagboilerplate.git`, then `composer install` and `composer init-plugin`. This tutorial builds the smallest plugin by hand, so you see every piece.
:::

## What you need

| Item     | Version                                                                                                  |
| -------- | -------------------------------------------------------------------------------------------------------- |
| PHP      | `^8.3`, within the PHP versions your Moodle supports, with the `intl`, `json`, `mbstring` and `pdo` extensions |
| Moodle   | 4.5 (from 4.5.17), 5.1, 5.2 or 5.3                                                                       |
| Composer | 2.x                                                                                                      |

The adapter needs `json`, and `middag-io/framework`, which Composer installs with it, needs `intl`, `mbstring` and `pdo`. The full table is in [Requirements and install](/framework/reference/adapters/moodle/#requirements-and-install).

You also need a Moodle site you can install plugins on, an administrator account, shell access to run Moodle's CLI scripts, and `curl` for the checks at the end.

::: info Moodle 5.1 and later
Moodle 5.1 serves its code from `public/`. There, the plugin goes in `public/local/acmehello/` and the CLI scripts are under `public/admin/cli/`. The paths below are the Moodle 4.5 ones.
:::

## 1. Create the plugin and install the adapter

Create the plugin folder `local/acmehello/` in the Moodle code and, inside it, a `composer.json`:

```json
{
  "name": "acme/moodle-local_acmehello",
  "type": "moodle-local",
  "require": {
    "php": "^8.3",
    "middag-io/moodle": "^2.0.0-rc.23"
  },
  "minimum-stability": "RC",
  "prefer-stable": true,
  "config": {
    "platform": {
      "php": "8.3.0"
    },
    "allow-plugins": false
  }
}
```

- `minimum-stability` is `RC` while `2.0` is a release candidate: `middag-io/framework` and `middag-io/ui`, which come with the adapter, are release candidates too.
- The `platform` pin makes Composer resolve for PHP 8.3, the version Moodle 4.5 runs. A `vendor/` resolved on PHP 8.4 or later installs Symfony 8, which PHP 8.3 cannot run.
- There is no `autoload` block: Moodle autoloads the plugin's own classes from `classes/`.

Install the dependencies:

```bash
cd local/acmehello
composer install
```

## 2. Declare the plugin's identity

Every Moodle plugin has a `version.php`. Create it:

```php
<?php

defined('MOODLE_INTERNAL') || die();

$plugin->component = 'local_acmehello';
$plugin->version = 2026121500;
$plugin->requires = 2024100700; // Moodle 4.5.0; the adapter is tested from 4.5.17.
$plugin->supported = [405, 503];
$plugin->maturity = MATURITY_ALPHA;
$plugin->release = '0.1.0';
```

Declare the capability the protected route needs in `db/access.php`:

```php
<?php

defined('MOODLE_INTERNAL') || die();

$capabilities = [
    'local/acmehello:read' => [
        'captype' => 'read',
        'contextlevel' => CONTEXT_SYSTEM,
        'archetypes' => ['manager' => CAP_ALLOW],
    ],
];
```

Declare a cache area in `db/caches.php`. The plugin's container uses it as its application cache, so it lives in Moodle's cache store instead of a temporary directory:

```php
<?php

defined('MOODLE_INTERNAL') || die();

$definitions = [
    'app' => [
        'mode' => cache_store::MODE_APPLICATION,
    ],
];
```

Add the strings in `lang/en/local_acmehello.php`:

```php
<?php

defined('MOODLE_INTERNAL') || die();

$string['pluginname'] = 'Acme Hello';
$string['acmehello:read'] = 'Read the Acme Hello API';
$string['cachedef_app'] = 'Acme Hello application cache';
```

## 3. Declare the facade and model bases

Every plugin has its own facade slot and its own Model slot, so two plugins on one site never read each other's container. Declare the three small classes the kernel names. They hold no code of their own.

`classes/app/PluginFacade.php`:

```php
<?php

declare(strict_types=1);

namespace local_acmehello\app;

use Middag\Framework\Kernel\Facade\AbstractFacade;

abstract class PluginFacade extends AbstractFacade
{
    protected static function facadeSlot(): string
    {
        return self::class;
    }
}
```

`classes/app/PluginHookFacade.php`:

```php
<?php

declare(strict_types=1);

namespace local_acmehello\app;

use Middag\Framework\Kernel\Facade\HookFacade;

final class PluginHookFacade extends HookFacade
{
    protected static function facadeSlot(): string
    {
        return PluginFacade::class;
    }
}
```

`classes/app/PluginModel.php`:

```php
<?php

declare(strict_types=1);

namespace local_acmehello\app;

use Middag\Framework\Persistence\Model;
use Middag\Framework\Persistence\OwnsModelSlot;

abstract class PluginModel extends Model
{
    use OwnsModelSlot;
}
```

## 4. Write the kernel

The kernel is the class every entry point calls. It extends the adapter's `Runtime\Kernel` and only names the plugin's pieces. Create `classes/app/Kernel.php`:

```php
<?php

declare(strict_types=1);

namespace local_acmehello\app;

use Closure;

// Moodle may load this class before lib.php (a task, the privacy API):
// register the Composer autoloader first. It boots nothing.
require_once __DIR__ . '/../../vendor/autoload.php';

final class Kernel extends \Middag\Moodle\Runtime\Kernel
{
    public const string COMPONENT = 'local_acmehello';

    /** The domain key an #[Auth] names; the capability map turns it into a Moodle capability. */
    public const string READ_KEY = 'hello.read';

    protected static function componentName(): string
    {
        return self::COMPONENT;
    }

    protected static function facadeBase(): string
    {
        return PluginFacade::class;
    }

    protected static function modelBase(): string
    {
        return PluginModel::class;
    }

    protected static function builder(): Closure
    {
        return Bootstrap::build(...);
    }
}
```

- **`componentName()`** is the plugin's frankenstyle name.
- **`facadeBase()` and `modelBase()`** name the classes of step 3. The boot refuses a facade base that does not declare its own slot and a Model base that does not use `OwnsModelSlot`.
- **`builder()`** names the composition root of the next step. The kernel calls it once, on the first static call of a request.

Every public method of the base is static and reaches the instance of your class only: `Kernel::handle()`, `Kernel::get()`, `Kernel::dispatch()` and `Kernel::decideForAction()` never touch another plugin's kernel.

## 5. Write the composition root

The adapter ships no composition root: the plugin owns it. Create `classes/app/Bootstrap.php`:

```php
<?php

declare(strict_types=1);

namespace local_acmehello\app;

use LogicException;
use local_acmehello\http\HelloController;
use Middag\Framework\Kernel\Container\HostVisibilityPass;
use Middag\Framework\Kernel\Container\KernelPasses;
use Middag\Framework\Kernel\FrameworkDefaults;
use Middag\Framework\Kernel\ServiceDiscovery;
use Middag\Framework\Shared\Util\Environment;
use Middag\Moodle\Cache\MoodleMucAdapter;
use Middag\Moodle\Http\Contract\RouterInterface;
use Middag\Moodle\Runtime\MoodleBootstrap;
use Middag\Moodle\Runtime\MoodleContainerCache;
use Middag\Moodle\Security\MoodleCapabilityMap;
use Psr\Container\ContainerInterface;
use Symfony\Component\DependencyInjection\ContainerBuilder;
use Symfony\Component\DependencyInjection\ContainerInterface as SymfonyContainerInterface;
use Symfony\Component\Routing\RouteCollection;

final class Bootstrap
{
    /** The queue's failure table. This plugin has no queue yet, so the table does not exist yet. */
    public const string FAILURE_TABLE = 'local_acmehello_failed';

    /** Domain key => Moodle capability of db/access.php. */
    public const array CAPABILITIES = [Kernel::READ_KEY => 'local/acmehello:read'];

    /** The controllers whose #[Route] attributes the router loads. */
    public const array CONTROLLERS = [HelloController::class];

    /**
     * The dumped container on a warm boot; otherwise built, compiled and dumped now.
     * Then the router and its routes are handed in.
     */
    public static function build(RouterInterface $router): ContainerInterface
    {
        $cache = new MoodleContainerCache(Kernel::COMPONENT, Environment::getEnvironment(), MoodleContainerCache::debug());
        $container = $cache->load();

        if ($container === null) {
            $builder = self::definitions();
            $builder->compile();
            $cache->dump($builder);
            $container = $builder;
        }

        if (!$container instanceof SymfonyContainerInterface) {
            throw new LogicException('The container of ' . Kernel::COMPONENT . ' cannot take synthetic services.');
        }

        $container->set(RouterInterface::class, $router);

        foreach (self::CONTROLLERS as $controller) {
            $router->scanAnnotations($container, $controller);
        }

        $container->set(RouteCollection::class, $router->getRoutes());

        return $container;
    }

    private static function definitions(): ContainerBuilder
    {
        $builder = new ContainerBuilder();
        $builder->setResourceTracking(MoodleContainerCache::debug());

        // 1. What the kernel hands in at boot: the router and its routes.
        $builder->register(RouterInterface::class)->setSynthetic(true)->addTag(HostVisibilityPass::HOST_ENTRY_TAG);
        $builder->register(RouteCollection::class)->setSynthetic(true)->addTag(HostVisibilityPass::HOST_ENTRY_TAG);

        // 2. The framework defaults, the capability map, then the Moodle bindings.
        $facades = FrameworkDefaults::register($builder, [PluginHookFacade::class], false);
        $builder->register(MoodleCapabilityMap::class, MoodleCapabilityMap::class)
            ->setArguments([self::CAPABILITIES]);
        (new MoodleBootstrap(Kernel::COMPONENT, failureTable: self::FAILURE_TABLE, facadeBase: PluginFacade::class))
            ->configure($builder);
        $builder->register('cache.app', MoodleMucAdapter::class)
            ->setArguments([Kernel::COMPONENT, 'app']);

        // 3. Every class under classes/ becomes a service, except the kernel and its slot classes.
        $facades = [
            ...$facades,
            ...ServiceDiscovery::register($builder, \dirname(__DIR__, 2), Kernel::COMPONENT, [
                ...ServiceDiscovery::DEFAULT_EXCLUDE,
                'app/{Kernel,Bootstrap,PluginFacade,PluginHookFacade,PluginModel}.php',
            ], sourceDirectory: 'classes'),
        ];

        // 4. The framework passes, last before the compile.
        KernelPasses::register($builder, $facades);

        return $builder;
    }
}
```

What each part does:

- **`MoodleContainerCache`** dumps the compiled container under `$CFG->localcachedir`, never in the plugin folder. The dump is keyed on the plugin version: with Moodle's developer debugging shown it refreshes when a source file changes; otherwise it is trusted until the version changes or the caches are purged.
- **The synthetic router and routes.** The kernel creates the router; `build()` hands it in and loads the routes of each controller in `CONTROLLERS`.
- **`FrameworkDefaults::register()`** binds the framework's defaults. Every binding is guarded, so the Moodle bindings that follow win.
- **`MoodleCapabilityMap`** maps each domain key your code names to a Moodle capability of the plugin. It must be registered before `MoodleBootstrap`; a key nobody mapped is denied.
- **`MoodleBootstrap::configure()`** binds the framework's ports to Moodle: the database connection, the config resolver, the authenticator, the sesskey check, the session, the translator, mail and the HTTP client. The failure table name is required; it is only read once the plugin has a queue ([Run scheduled and queued work](/framework/how-to/moodle/tasks-and-queue)).
- **`cache.app`** is the plugin's own MUC area, the `app` definition of `db/caches.php`.
- **`ServiceDiscovery::register()`** makes every class under `classes/` a service. The kernel and the classes of step 3 are excluded.
- **`KernelPasses::register()`** adds the framework's compiler passes and the HTTP kernel. It comes last.

## 6. Write the controller

The controller declares its routes and who may call them with attributes. It writes no `require_login()` and no `has_capability()`: the framework's access gate reads `#[Auth]`. Create `classes/http/HelloController.php`:

```php
<?php

declare(strict_types=1);

namespace local_acmehello\http;

use local_acmehello\app\Kernel;
use Middag\Framework\Http\Attribute\Auth;
use Middag\Framework\Kernel\Contract\ConfigResolverInterface;
use Middag\Moodle\Http\Controller\AbstractApiController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\Routing\Attribute\Route;

#[Auth(capabilities: [Kernel::READ_KEY])]
#[Route('/api', name: 'acmehello_api_')]
final class HelloController extends AbstractApiController
{
    public function __construct(
        private readonly ConfigResolverInterface $config,
    ) {}

    #[Auth(login: false)]
    #[Route('/hello', name: 'hello', methods: ['GET'])]
    public function hello(): JsonResponse
    {
        return $this->jsonResponse(['data' => [
            'greeting' => $this->config->get('greeting', default: 'Hello from Acme'),
        ]]);
    }

    #[Route('/me', name: 'me', methods: ['GET'])]
    public function me(): JsonResponse
    {
        global $USER;

        return $this->jsonResponse(['data' => [
            'id' => (int) $USER->id,
            'username' => $USER->username,
        ]]);
    }
}
```

- The class-level `#[Route]` gives every action the path prefix `/api` and the route name prefix `acmehello_api_`, so the routes are `acmehello_api_hello` and `acmehello_api_me`.
- The class-level `#[Auth]` requires login and the `hello.read` key, so `/me` needs a logged-in user who holds `local/acmehello:read` in the system context.
- `#[Auth(login: false)]` on `hello()` opens that one action to everyone. An opt-out counts only in the controller's own body.
- An `AbstractApiController` answers JSON on every request, a refusal included. `jsonResponse()` adds `"success": true` to the payload.
- `ConfigResolverInterface` reads the plugin's own config (`get_config('local_acmehello', ...)`). Discovery makes the controller a service and injects it.

## 7. Write the entry script and the library file

The entry script hands every request to the kernel. Create `index.php`:

```php
<?php

require_once __DIR__ . '/../../config.php';
require_once __DIR__ . '/lib.php';

\local_acmehello\app\Kernel::handle();
```

`Kernel::handle()` routes the path after `index.php` (`/api/hello`), runs the access gate, emits the response and returns; it never calls `exit`. Only the plugin's own entry script may call it, once per request.

Create `lib.php`. It registers the autoloader and adds the status check that compares the plugin's library versions with the other framework-based plugins of the site. It boots nothing:

```php
<?php

defined('MOODLE_INTERNAL') || die();

// Moodle loads every plugin's lib.php: without vendor/ the site would fail on
// every admin page, not only on this plugin's.
if (is_readable(__DIR__ . '/vendor/autoload.php')) {
    require_once __DIR__ . '/vendor/autoload.php';
}

/**
 * @return list<\Middag\Moodle\Runtime\MoodleLibraryVersionCheck>
 */
function local_acmehello_status_checks(): array
{
    return [new \Middag\Moodle\Runtime\MoodleLibraryVersionCheck(\local_acmehello\app\Kernel::class)];
}
```

Your plugin now looks like this:

```text
local/acmehello/
├── classes/
│   ├── app/
│   │   ├── Bootstrap.php
│   │   ├── Kernel.php
│   │   ├── PluginFacade.php
│   │   ├── PluginHookFacade.php
│   │   └── PluginModel.php
│   └── http/
│       └── HelloController.php
├── db/
│   ├── access.php
│   └── caches.php
├── lang/en/local_acmehello.php
├── composer.json
├── index.php
├── lib.php
├── version.php
└── vendor/
```

## 8. Install the plugin and call it

Run Moodle's upgrade from the Moodle code directory:

```bash
php admin/cli/upgrade.php --non-interactive
```

It installs the plugin and its capability. Call the public route. Replace `https://moodle.example.test` with your site's `wwwroot`:

```bash
curl -s https://moodle.example.test/local/acmehello/index.php/api/hello
```

```json
{ "data": { "greeting": "Hello from Acme" }, "success": true }
```

Change the greeting through the config resolver. It reads the plugin's config key `greeting`:

```bash
php admin/cli/cfg.php --component=local_acmehello --name=greeting --set='Hi there'
curl -s https://moodle.example.test/local/acmehello/index.php/api/hello
```

The response now carries `"greeting": "Hi there"`.

Call the protected route without logging in:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://moodle.example.test/local/acmehello/index.php/api/me
```

```text
401
```

The body is the framework's JSON error envelope, with `"success": false` and `"error": "unauthorized"`.

Log in as the administrator and open `https://moodle.example.test/local/acmehello/index.php/api/me` in the same browser. The answer carries your user id and username. A logged-in user whose roles do not grant `local/acmehello:read` gets `403` with `"error": "forbidden"`; the `manager` archetype holds it by default.

## What can go wrong

- **`Failed opening required '.../vendor/autoload.php'`.** `composer install` did not run in the plugin folder. Run it and reload.
- **`The kernel of local_acmehello\app\Kernel failed to boot: ...`** (`KernelBootException`). The container could not be built. The message carries the cause, such as a constructor argument with no service. The failure is kept for the request, so every later call of the plugin rethrows it.
- **The route answers `404`.** The controller is not in `Bootstrap::CONTROLLERS`, or the web server does not pass the path after `index.php` to PHP.
- **A code change has no effect.** The container dump is trusted until the plugin version changes. Purge the caches with `php admin/cli/purge_caches.php`, or raise `$plugin->version`.
- **`Call the plugin's own Kernel class, not Middag\Moodle\Runtime\Kernel`.** Code called a static method on the adapter's base class. Call your plugin's `Kernel`.
- **`::handle() emits the response, so only the host entry of the serving plugin may call it, once`.** `Kernel::handle()` ran outside the plugin's entry script, or twice. Elsewhere, call `Kernel::handleReturning()` or `Kernel::handleRequest()`.
- **A logged-in user gets `403` on `/me`.** No role of the user grants `local/acmehello:read` in the system context. Grant it to a system role in **Site administration > Users > Permissions > Define roles**, or assign the user the manager role at system level.
- **A route answers `403` for everyone, administrators included.** Its `#[Auth]` names a key that `Bootstrap::CAPABILITIES` does not map (the plugin's logger records a `warning` that names the key), or the mapped capability is not installed yet. Map the key to a capability of `db/access.php`, raise `$plugin->version` and run the upgrade.

## Next steps

- [Add routes and controllers](/framework/how-to/moodle/routes-and-controllers): pages, forms posted with the sesskey, typed input, token clients and access checks outside a route.
- [Store data in your plugin's tables](/framework/how-to/moodle/persistence) and [Render a React page with Inertia](/framework/how-to/moodle/inertia-pages).
- [Run scheduled and queued work](/framework/how-to/moodle/tasks-and-queue), [Connect to Moodle hooks, callbacks and events](/framework/how-to/moodle/hooks-and-events), [Declare admin settings](/framework/how-to/moodle/settings) and [Implement the privacy provider](/framework/how-to/moodle/privacy).
- [Reference — Moodle Adapter](/framework/reference/adapters/moodle/): the public surface, the requirements and the reference pages.
