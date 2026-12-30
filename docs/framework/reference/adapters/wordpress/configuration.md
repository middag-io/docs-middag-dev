---
title: 'wordpress adapter — Configuration & Identity'
---

# Configuration & Identity

Reference for how a WordPress plugin declares itself to `middag-io/wordpress`: the plugin kernel, its options, the boot and the lifecycle, the injected component identity, configuration and the neutral defaults. Backs [WP-011](https://github.com/middag-io/middag-php-wordpress/blob/main/docs/decisions/WP-011-runtime-container-events-and-facades.md) (runtime, container, events and facades) and [WP-002](https://github.com/middag-io/middag-php-wordpress/blob/main/docs/decisions/WP-002-config-resolver-neutral-default-prefix.md) (injected per-plugin identity, neutral defaults), which apply [FW-015](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-015-hosts-are-adapters-of-framework-ports.md) and [FW-016](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-016-statics-as-a-bounded-exception.md) to WordPress. A first plugin built step by step is in [Getting started](../../../tutorials/wordpress/getting-started).

## Why it is shaped this way

Several WordPress plugins built on the adapter run in one PHP process and one request. Anything process-wide, such as a static property, a single identity slot or a shared prefix, is shared by all of them, and the last writer wins. So each plugin has its own kernel instance, its own container, its own facade and Model slots and its own names, and the adapter keeps no other per-plugin state.

## The plugin kernel

`Runtime\WpKernel` (`@api`, abstract) is the adapter's base kernel. It implements the framework's `HostKernelInterface` and owns the boot, the container, the failure boundary and the lifecycle. Each plugin declares one `final class Kernel extends WpKernel` and supplies its values. The base keeps one instance per plugin class, so two plugins never share a kernel or a container; a static entry called on `WpKernel` itself throws `LogicException`.

### What the plugin supplies

| Member | Required | Returns |
| --- | --- | --- |
| `plugin(): WpPluginOptions` | yes | the plugin's values ([below](#plugin-options)) |
| `facadeBase(): string` | yes | the plugin's abstract facade base, an `AbstractFacade` subclass whose `facadeSlot()` returns its own class |
| `hookFacade(): string` | yes | a `HookFacade` subclass whose `facadeSlot()` returns the facade base |
| `modelBase(): string` | yes | an abstract `Model` subclass that uses `OwnsModelSlot`; every model of the plugin extends it |
| `messengerOptions(): MessengerOptions` | yes | the bus transports and routing; `new MessengerOptions()` for none ([Queue work](../../../how-to/wordpress/queue)) |
| `moduleDirectories(): array` | yes | rows `[root, namespace]` for the framework's `ServiceDiscovery`, with the optional keys `exclude` (globs, `ServiceDiscovery::DEFAULT_EXCLUDE` when absent) and `sourceDirectory` (`src` when absent) |
| `wire(): void` | yes | the plugin's entry hooks, added with `$this->on()` and `$this->shortcode()` |
| `schemaClasses(): array` | no | the classes that carry the schema attributes of the plugin's tables ([Persistence](../../../how-to/wordpress/persistence)) |
| `hostEntries(): array` | no | the ids of the plugin's own services that WordPress callbacks read with `Kernel::get()` |
| `services(ContainerBuilder $builder): void` | no | explicit definitions; they win over discovery and over the adapter's defaults |
| `beforeSchemaUpgrade(int $fromVersion, int $toVersion, WpdbConnectionAdapter $connection): void` | no | the plugin's own step of a schema upgrade, inside its lock, before the adapter compares the tables; on a first install only over tables that already exist ([Persistence](../../../how-to/wordpress/persistence#2-let-the-adapter-create-and-upgrade-it)) |
| `onActivate(): void` | no | static activation step, run without a container |
| `onDeactivate(): void` | no | static deactivation step, run without a container |
| `onUninstall(): void` | no | static uninstall step, run without a container |

Every concrete `AbstractModule` that discovery finds is a module: its `register()` and then its `boot()` run in dependency order at boot. Every discovered class that implements the framework's `HookRegisterInterface` is a hook class ([Hooks](../../../how-to/wordpress/hooks)).

### Static entries

All are `final` and late-bound to the plugin's class.

| Entry | Use |
| --- | --- |
| `Kernel::init()` | hook on `plugins_loaded`; boots once per process. A boot failure is caught, logged and kept: the plugin stays inert for the process, users who can activate plugins see a notice, and no later call boots again |
| `Kernel::activate(bool $networkWide = false)` | register with `register_activation_hook()` |
| `Kernel::deactivate(bool $networkWide = false)` | register with `register_deactivation_hook()` |
| `Kernel::uninstall()` | call from `uninstall.php` |
| `Kernel::handle()` | the plugin's entry for the current action: the admin entry on `admin_init`, the front entry on `template_redirect`; on any other action it throws `LogicException` ([Routing Surfaces](./routing-surfaces)) |
| `Kernel::get(string $id): object` | a service read by id: a facade accessor or an id tagged `middag.host_entry` (the adapter's own entries and the ids of `hostEntries()`); any other id throws `ServiceNotFoundException` |
| `Kernel::container()` | the plugin's container |
| `Kernel::swap(string $id, object $instance)` | replace a facade accessor's instance for every later resolution, in this plugin only (tests) |
| `Kernel::dispatch(object $event, ?string $eventName = null)` | dispatch an event through the plugin's event dispatcher |

`container()`, `get()` and `dispatch()` throw `KernelBootException` before a boot and after a failed one. Inside `wire()`, `$this->on($hook, $callback, $priority = 10, $acceptedArgs = 1)` adds an action or filter and `$this->shortcode($tag, $callback)` a shortcode; `$this->component()` returns the plugin's `HostComponentContextInterface`.

The library ids a plugin reads with `Kernel::get()` include `RestRouteRegistrar`, `RestRouteAttributeRegistrar`, `WpRestKernel`, `AdminRouteRegistrar`, `PublicRouteRegistrar`, `WpRouter`, `WpRouteAccessReport`, `SettingsPageRegistrar`, `PrivacyRegistrar`, `WpCallbackGate`, `MessengerConsole`, `ConnectionAdapterInterface` and `LoggerInterface`.

### The main file

```php
use Acme\Notes\Core\Kernel;

defined('ABSPATH') || exit;

require __DIR__ . '/vendor/autoload.php';

register_activation_hook(__FILE__, [Kernel::class, 'activate']);
register_deactivation_hook(__FILE__, [Kernel::class, 'deactivate']);
add_action('plugins_loaded', [Kernel::class, 'init']);
```

`uninstall.php` checks `WP_UNINSTALL_PLUGIN`, loads the autoloader and calls `Kernel::uninstall()`.

### Boot

`init()` runs these steps in order:

1. reports `wp_get_environment_type()` to the framework;
2. compares the versions of the `middag-io` and Symfony packages in the plugin's `vendor/` with the ones the process loaded, and warns administrators about a mismatch ([One copy of the library](./#requirements-and-install));
3. brings the plugin's schema up to date (`WpSchemaUpgrader::forPlugin()`), before any hook is added;
4. loads the compiled container from its dump, or builds and dumps it;
5. binds the plugin's facade slot and Model slot to the container;
6. runs the modules (`register()`, then `boot()`), then every hook class's `register()`;
7. adds the library's hooks: the messenger and the session;
8. runs `wire()`.

Every service is private. The container publishes only the facade accessors and the ids tagged `middag.host_entry`. A plugin injects its services; it lists in `hostEntries()` only the ids a WordPress callback must read by id. No code of the adapter looks a service up with `has()`.

### Lifecycle

None of the lifecycle entries reads the container.

| Entry | What the adapter does on each site | Then |
| --- | --- | --- |
| `activate()` | brings the schema and the failure table up to date and deletes the rewrite fingerprint so the next `init` flushes the plugin's rules; then runs `onActivate()`; then restores the parked WP-Cron messages and schedules the session sweep | `onActivate()` runs before the scheduling |
| `deactivate()` | clears the container dump, the rewrite fingerprint and `rewrite_rules`, the session sweep and the recurring schedule, and parks the pending WP-Cron messages | `onDeactivate()` |
| `uninstall()` | removes the plugin's queued actions, events, options and failure table, and the dump directory; keeps the protected store and the schema version | `onUninstall()` |

- **Multisite.** WordPress passes `$network_wide` to the activation and deactivation hooks. A network activation or deactivation runs the whole step on every site of the current network, and the uninstall on every site of every network. `onActivate()`, `onDeactivate()` and `onUninstall()` therefore run once per site, on the site switched to: never loop over the network in them. A site created while the plugin is network-active is activated, and a deleted site loses the adapter's state and the plugin's tables. A network deactivation leaves a site that activated the plugin by itself.
- **An activation that throws.** When `onActivate()` throws, WordPress leaves the plugin inactive with its tables and schema version only, and nothing of the plugin scheduled. The next activation runs again from the start, so `onActivate()` must be idempotent. A network activation runs the schema and `onActivate()` on every site before it schedules anything on any site.
- **Uninstall that needs services.** A plugin whose uninstall needs its services implements `Runtime\Contract\PluginUninstallInterface` (`uninstall(): void`) and registers its class under that interface's id in `services()` (`$builder->register(PluginUninstallInterface::class, AcmeUninstall::class)->setAutowired(true)`) and lists the id in `hostEntries()`. `Kernel::uninstall()` then boots once and runs that entry first; a failed boot or a throwing entry is logged, and the cleanup still runs.
- **Data.** The uninstall removes only what the adapter owns. The plugin's tables, its own options, the schema version and the protected store stay unless `onUninstall()` removes them; the boilerplate purges only when the site owner opts in with a constant.

## Plugin options

`Runtime\WpPluginOptions` (`@api`, `final readonly`) carries the plugin's values. The constructor validates each one and throws `InvalidArgumentException`.

| Parameter | Default | Meaning |
| --- | --- | --- |
| `$pluginFile` | required | the main plugin file; its header gives the version, its directory the base path |
| `$componentName` | required | `^[a-z][a-z0-9_-]{0,39}$`; names the REST namespace, menu slugs, query variable, nonce actions and the hook prefix |
| `$tablePrefix` | required | `[a-z0-9_]+`; the prefix of the plugin's tables after `$wpdb->prefix` |
| `$schemaVersion` | `0` | the schema version of the plugin's tables; `0` means no tables |
| `$capabilities` | empty map | the `WpCapabilityMap`; an empty map grants nothing |
| `$cacheGroup` | component name, `-` as `_` | the object cache group of `cache.app` |
| `$textDomain` | component name | the translator's text domain |
| `$failureTable` | `false` | `true` when the plugin has an async transport; the table is `<tablePrefix>messenger_failures` and needs `$schemaVersion` 1 or more |
| `$bearerTokenCheck` | `null` | `Closure(): ?int`, the user a bearer token of this request authenticated ([REST](../../../how-to/wordpress/rest-controllers#6-accept-bearer-tokens)) |
| `$vendorDirectory` | `<plugin>/vendor` | the plugin's own `vendor/` |
| `$containerDirectory` | `<uploads>/middaglib-cache/<plugin-slug>/container` | where the compiled container is dumped |
| `$flashBag` | `FlashBag` | the session's flash bag: `FlashBag` or `AutoExpireFlashBag` |
| `$privateDirectory` | `<uploads>/middaglib-private/<plugin-slug>-<segment>` | the protected file store |
| `$maxRedeliveries` | `5` | how many times a message whose run died is redelivered before it goes to the failure table; 1 to 50 |

`versionOption()` returns the option that holds the schema version, `<tablePrefix>schema_version`.

### The capability map

`Security\WpCapabilityMap` (`@api`) maps domain keys, the names `#[Auth]` and the registrars use, to the plugin's own WordPress capabilities: `new WpCapabilityMap(array $capabilities, array $own, array $objectScoped = [])`. It is a bijection onto `$own`, the capabilities the plugin grants, and it refuses a WordPress core or WooCommerce capability. Pass `$registrar->declared()` as `$own`, called on the same `CapabilityRegistrar` instance that grants the capabilities on activation, so the two never drift. `$objectScoped` lists the keys whose check carries a WordPress object id.

### Container dump

The compiled container is dumped under the uploads directory by default, in a directory the adapter creates with deny files for Apache and IIS. On nginx, add a rule to the site's `server` block, or set `$containerDirectory` and `$privateDirectory` outside the web root:

```nginx
location ~* /wp-content/uploads/middaglib-cache/ {
    deny all;
    return 403;
}
location ~* /wp-content/uploads/middaglib-private/ {
    deny all;
    return 403;
}
```

The dump key covers the plugin version, the library versions, the environment and `WP_DEBUG`, so a deploy rebuilds it. Without a usable directory, the kernel compiles in memory on every request, logs one warning and shows administrators a notice. Deactivation removes the dump files, and a site owner can delete the directory at any time.

## Component identity

`Runtime\WpComponentContext` (`@api`, `final readonly`) implements the framework's `HostComponentContextInterface` with `componentName()`, `assetVersion()` and `basePath()`. The kernel builds it from `WpPluginOptions` (the component name, the version of the plugin header and the plugin directory) and binds it in the plugin's container; a plugin does not build it. It is never registered in the framework's process-wide `HostContext` slot: with several plugins in one process that slot would hold only the last writer's identity.

| Service | Reads | For |
| --- | --- | --- |
| `RestRouteRegistrar`, `RestRouteAttributeRegistrar` | `componentName()` | REST namespace `{component}/{version}` |
| `AdminRouteRegistrar` | `componentName()` | menu slug `{component}`, submenu slugs `{component}-{suffix}` |
| `PublicRouteRegistrar` | `componentName()` | query variable `{component}_route` |
| `WpHostEventBridge` | `componentName()` | hook prefix `{component}/` |
| `InertiaAdapter` | `componentName()`, `assetVersion()` | mount node, CSRF nonce action and asset version |
| `EmailTemplateBuilder` | `basePath()` | email templates under `{basePath}/templates/emails/` |
| `WpTranslator` | `componentName()` | the text domain, unless `$textDomain` is set |

## Configuration resolution

`Config\WpConfigResolver` (`@api`, `final readonly`) implements the framework's `ConfigResolverInterface`.

- **Constructor:** `__construct(string $envPrefix, string $optionPrefix)`. Neither has a default, so two plugins do not read the settings of each other by accident.
- **`WpConfigResolver::forComponent($component)`** makes the prefixes of a component: `acme-shop` reads `ACME_SHOP_*` and `acme_shop_*`.
- **Order per key:** the environment variable `{envPrefix}{KEY}` (upper-cased), then the `wp_options` row `{optionPrefix}{key}` (lower-cased), then the caller's default. Empty values count as absent.
- **Per-entity keys:** `get($key, $entitySlug, $default)` tries `{key}_{slug}` first, then `{key}`.
- `has($key, $entitySlug)` is `get(...) !== ''`.
- Environment variables can come from `putenv()` in `wp-config.php`, a `.env` loader, the container's environment or the web server (`SetEnv`).

The adapter binds `WpConfigResolver` with the prefixes of the component name, so a plugin that wants those registers nothing. One that wants others binds them in `services()`:

```php
protected static function services(ContainerBuilder $builder): void
{
    $builder->register(ConfigResolverInterface::class, WpConfigResolver::class)
        ->setArguments(['ACME_', 'acme_']);
}
```

The names `MIDDAGLIB_*` and `middaglib_*`, which every plugin shared before 2.0.0-rc.23, are not read from 2.0.0-rc.24 on. Save each setting under the name of the plugin before the update. A test site needs `ACME_SHOP_MAIL_SAFE_ADDRESS` or `acme_shop_mail_safe_address`: without it, the plugin sends no e-mail there.

## Neutral defaults

A default in the adapter names no plugin: a plugin that configures nothing does not inherit another vendor's names, and two unconfigured plugins collide only on a marker that says "came from this library, not configured". `middaglib` is that marker.

| Class | Default | Set it with |
| --- | --- | --- |
| `WpConfigResolver` | the component name, `ACME_SHOP_` / `acme_shop_` | its constructor, in `services()` |
| `WpHookfileLoader` | filter `middaglib_hookfiles`, file `middaglib_hooks.php` | `$filterName` and `$hookfileName` (by name: `$hookfileName` comes after other arguments), in `services()` |
| `WpHostEventBridge` | `middaglib/` as a class default; the kernel binds `{component}/` | the component name |
| `WpTranslator` | the component name | `WpPluginOptions::$textDomain` |
| `WpObjectCacheAdapter` (`cache.app`) | the component name, `-` as `_` | `WpPluginOptions::$cacheGroup` |
| `DiagnosticsRegistry` | filter `middaglib_diagnostics` | its constructor ([Boot diagnostics](../../../how-to/wordpress/diagnostics)) |
| `DoctorCommandRegistrar` | WP-CLI root `middaglib` (`wp middaglib doctor`) | its constructor |
| Container dump and protected store | `middaglib-cache/` and `middaglib-private/` under uploads | `WpPluginOptions::$containerDirectory` and `$privateDirectory` |

Every plugin, MIDDAG's own included, passes its own values.

## Process state

The adapter's process state is a closed list of static properties of `WpKernel`: the instance map keyed by the plugin kernel class and the records of the serving plugin of the request. No other class of `src/` declares a static property, so per-plugin state lives on instances each plugin builds in its own container. What two plugins on one site share is the library classes themselves, the first copy loaded, and WordPress's `wp_rest` nonce.
