---
title: 'Reference — WordPress Adapter'
---

# Reference — WordPress Adapter

Reference for `middag-io/wordpress` (`middag-php-wordpress`), the OSS adapter that plugs a WordPress host into `middag-io/framework`. Backs [WP-003](https://github.com/middag-io/middag-php-wordpress/blob/main/docs/decisions/WP-003-wordpress-is-an-adapter-of-framework-ports.md) (WordPress is an adapter of the framework's ports), which applies [FW-015](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-015-hosts-are-adapters-of-framework-ports.md) to WordPress.

::: info Status
These pages state the `2.x` line of the library family. Support starts at `2.0.0`.
:::

## Who it is for

Developers of a WordPress plugin built on `middag-io/framework`, and developers who maintain the adapter itself. The adapter is a library: each plugin declares its own kernel class on the adapter's base kernel ([What the adapter is](#what-the-adapter-is)).

## Requirements and install

| Item              | Value                                                                                                                                                                                                                 |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Package           | `middag-io/wordpress` ([middag-php-wordpress](https://github.com/middag-io/middag-php-wordpress)), Apache-2.0                                                                                                         |
| PHP               | `^8.3`: 8.3, 8.4, 8.5 and 8.6, within the PHP versions the WordPress version supports; with the `json` extension                                                                                                      |
| Symfony           | `^7.4 \|\| ^8.1` for every Symfony component it requires. PHP 8.3 resolves Symfony 7.4; PHP 8.4 to 8.6 can resolve 8.x                                                                                                |
| Sibling libraries | `middag-io/framework` `^2.0`; `middag-io/ui` comes with the framework                                                                                                                                                 |
| WordPress         | 7.0 and 7.1: the latest major and the previous one. The previous major leaves 6 months after the new major ships; a courtesy backport from WordPress does not extend that. The CI runs the integration suite on each |
| Database          | MySQL 8.0 and 8.4, MariaDB 10.11 and 11.4 (the LTS series of each); the CI runs the integration suite on each                                                                                                         |
| Optional          | `woocommerce/action-scheduler`, for recurring commands on a cron expression or a calendar frequency ([Queue and recurring commands](#queue-and-recurring-commands))                                                    |

```bash
composer require middag-io/wordpress
```

The platform rules behind these values are in [Platform](/libraries/reference/platform) and [Versioning and compatibility](/libraries/reference/versioning-and-compatibility#compatibility-matrix), which also states when a WordPress major leaves the range. Declaring a plugin on the adapter is in [Configuration & Identity](./configuration).

**One copy of the library per PHP process.** Every plugin on a site loads the same `middag-io/wordpress` classes, and PHP keeps the copy of the first autoloader that resolves them. The version that loads first serves every plugin on the site, so each plugin must accept the loaded version: keep every `middag-io` library at the version, and every Symfony package at the minor, of the other plugins on the site. At boot the kernel compares the plugin's own `vendor/` with what the process loaded and shows administrators a notice for a different `middag-io` version or a different Symfony minor. The [boot diagnostics](#boot-diagnostics) report shows the file each package's entry class was loaded from.

## Public surface

- Support covers the types tagged `@api` only. Anything tagged `@internal` may change in any release, and a type with neither tag counts as `@internal`. There is no third tier.
- [`API-STABILITY.md`](https://github.com/middag-io/middag-php-wordpress/blob/main/API-STABILITY.md) in the repository lists every `@api` type by namespace and points to [Versioning and compatibility](/libraries/reference/versioning-and-compatibility#supported-surface) for the support rules.
- The `@api` surface is what a plugin codes against, listed type by type in [The public surface](https://github.com/middag-io/middag-php-wordpress/blob/main/API-STABILITY.md#the-public-surface). A plugin starts from the base kernel `Runtime\WpKernel`, `Runtime\WpPluginOptions` and `Runtime\Contract\PluginUninstallInterface`, the two controller bases, `Security\WpCapabilityMap` and `Security\CapabilityRegistrar`. A namespace can hold `@internal` types beside its `@api` ones, so read the tag of each type, not of its namespace.
- To depend on an `@internal` type, open an issue to have it promoted to `@api`; promotion is an additive change for a MINOR.

The rules for extending, from [Extending](https://github.com/middag-io/middag-php-wordpress/blob/main/API-STABILITY.md#extending):

- **Using never breaks in a MINOR.** Calling, instantiating, type-hinting and catching an `@api` type keep working across MINOR and PATCH releases.
- **Implementing and extending bind both sides.** For an `@api` interface, or an `@api` class that is open to extension, a new method or a new parameter on an overridable method (even an optional one) is a **MAJOR** change. A new optional parameter is a MINOR change only on a `final` class, its constructor included.
- **Extension points carry the full promise.** The classes open to extension are the bases extended in production by the WordPress plugins built on the adapter, `Http\Controller\AbstractWpController` and `Http\Controller\AbstractWpRestController`. Their overridable signatures change only in a MAJOR. `Runtime\WpKernel` is extended too, by the plugin's `final class Kernel`, and is `@api`: its public and protected members change only in a MAJOR. `Database\Schema\Conformance\PluginSchemaConformanceTestCase` is abstract and is extended in a plugin's own test suite. `Persistence\VersionTracker` and `Exception\WordPressAdapterException` are not `final`, but they are not extension points.
- **The host wrappers are a second tier.** The other `@api` classes of `Support`, `Domain` and `Settings`, the wrappers and value objects over a WordPress API, are `final`. Call and instantiate them; do not extend them. Their signatures may change in a MINOR when WordPress changes the API they wrap.
- **Parameter names.** Parameter names of `@api` methods are part of the contract: callers may pass named arguments, so renaming a parameter is a breaking change. The one exception is a parameter its docblock marks as an internal test seam (the last three of `Http\Session\WpSessionStorage`'s constructor; `$sapi` of `Http\WpResponseEmitter` and `Http\WpRestKernel`; `$end` of `Admin\AdminRouteRegistrar` and `Http\Routing\PublicRouteRegistrar`): it may change in a MINOR, and a plugin leaves it at its default.

## Changelog, decisions and help

- [`CHANGELOG.md`](https://github.com/middag-io/middag-php-wordpress/blob/main/CHANGELOG.md) records every release; [Releases](https://github.com/middag-io/middag-php-wordpress/releases) carry the tags. release-please cuts every release from Conventional Commits; there are no manual tags.
- The adapter shares only the MAJOR with the rest of the family: its MINOR and PATCH releases are its own, and its supported WordPress versions belong to it. What each kind of release may carry is in [Versioning and compatibility](/libraries/reference/versioning-and-compatibility), with the rare exception for [when a host breaks](/libraries/reference/versioning-and-compatibility#when-a-host-breaks).
- The decision records live in [`middag-php-wordpress/docs/decisions`](https://github.com/middag-io/middag-php-wordpress/tree/main/docs/decisions).
- Questions and bugs: [issues of `middag-php-wordpress`](https://github.com/middag-io/middag-php-wordpress/issues). Security reports: [`SECURITY.md`](https://github.com/middag-io/middag-php-wordpress/blob/main/SECURITY.md); do not open a public issue for a vulnerability.

## Pages

- [Configuration & Identity](./configuration): the plugin kernel, its options, the boot and the lifecycle, component identity, config prefixes and neutral defaults.
- [Routing Surfaces](./routing-surfaces): the REST, admin and front surfaces, the access gate, and callbacks outside the kernel.
- [Controller Bases](./controller-bases): the page-controller base, the REST base, and why they do not share a parent.

Guides that put this reference to work:

- [Getting started with the WordPress adapter](../../../tutorials/wordpress/getting-started): a first plugin with its kernel, the config resolver and a REST controller.
- How-to: [REST controllers and routes](../../../how-to/wordpress/rest-controllers), [Persistence](../../../how-to/wordpress/persistence), [Repositories](../../../how-to/wordpress/repositories), [Hooks](../../../how-to/wordpress/hooks), [Queue work and run recurring commands](../../../how-to/wordpress/queue), [Mail](../../../how-to/wordpress/mail), [Definitions and settings](../../../how-to/wordpress/settings) and [Boot diagnostics](../../../how-to/wordpress/diagnostics).
- The [WordPress plugin boilerplate](https://github.com/middag-io/wp-plugin-middag-boilerplate) is a complete plugin on the adapter; start from it with `git clone`.

## What the adapter is

- A library, not a plugin. It ships no plugin: each WordPress plugin declares `final class Kernel extends WpKernel` and supplies its values; the base kernel builds and caches the container, binds the ports, finds the plugin's services and runs the lifecycle ([Configuration & Identity](./configuration)).
- It implements framework ports with native WordPress APIs. `Runtime\WpBootstrap` binds the WordPress implementation of each port in the plugin's container from the plugin's options. The full port table, with the OSS default and the Moodle and WordPress implementation of each port, is in [Bridge Contracts](../../bridge-contracts).
- Access is the framework's: every REST route, admin page and front route is decided by the framework's access gate from the action's `#[Auth]` and `#[Csrf]`, over the WordPress user and the plugin's capability map ([Routing Surfaces](./routing-surfaces)).
- It never imports proprietary MIDDAG code. A guard test fails the build on a MIDDAG namespace other than the OSS framework and UI libraries.

## Bridges are native first

Where WordPress already has the mechanism a port describes, the adapter maps the port onto it:

| Port | Adapter class | WordPress mechanism |
| --- | --- | --- |
| `ConnectionAdapterInterface`, `SqlDialectInterface` | `WpdbConnectionAdapter`, `WpdbSqlDialect` | global `$wpdb` ([Database](#database-wpdb)) |
| `HostEventBridgeInterface` | `WpHostEventBridge` | `do_action()` / `add_action()` under the hook prefix `{component}/` |
| `HookfileLoaderInterface` | `WpHookfileLoader` | a hookfile in `WP_CONTENT_DIR`, then in the active theme, then the paths of a filter ([neutral defaults](./configuration#neutral-defaults)) |
| Symfony Mailer `TransportInterface` | `WpMailTransport` | one `wp_mail()` call per message; the framework binds Symfony's `Mailer` over it ([Mail](../../../how-to/wordpress/mail)) |
| Symfony `HttpClientInterface` | the framework's guarded client with a WordPress destination guard | WordPress's URL validation, `http_request_host_is_external`, `WP_HTTP_BLOCK_EXTERNAL` and the `WP_PROXY_*` constants |
| `cache.app` (PSR-6) | `WpObjectCacheAdapter` | the object cache, or transients without a persistent one |
| `FilesystemInterface` | `WpPrivateFilesystem` | a protected directory under uploads, with deny files |
| `TranslatorInterface` | `WpTranslator` | `__()` / `_n()` in the plugin's text domain |
| `UserContextResolverInterface` | `WpUserContext` | the current WordPress user, or none in WP-Cron, WP-CLI and Action Scheduler runs |
| `VersionTrackerInterface` | `VersionTracker` | a `wp_options` row |

The HTTP client refuses a private destination. Allow an internal host on purpose through `http_request_host_is_external`, and set a proxy with `WP_PROXY_*`. Link-local addresses and the known cloud metadata addresses stay refused for every host, and the `proxy`, `no_proxy` and `bindto` options are refused in a request.

## Support layer

`src/Support/` holds thin static seams over WordPress functions. Each isolates a group of host functions so the rest of the adapter never calls them directly, and each degrades to a no-op, or an empty or false result, when WordPress is not loaded. They hold no state.

| Class | Wraps |
| --- | --- |
| `AdminSupport` | wp-admin menu and notice APIs |
| `CacheSupport` | the object cache (`wp_cache_*`) |
| `MetaSupport` | the Metadata API for every meta type |
| `OptionSupport` | `get_option()` |
| `PostTypeSupport` | `register_post_type()` / `register_taxonomy()` |
| `ShortcodeSupport` | the Shortcode API; a shortcode's output is filtered with `wp_kses_post()` unless the handler carries the framework's `#[TrustedOutput]` attribute |
| `TransientSupport` | the Transients API |
| `UploadSupport` | `wp_upload_dir()` |

Those eight are `@api`. The other classes of `src/Support/` are `@internal`: they serve the adapter, and a plugin calls the WordPress functions directly.

## Queue and recurring commands

The bus is Symfony Messenger. A plugin declares its transports in `messengerOptions()`:

- **`wp-action-scheduler://default`** queues each message as one Action Scheduler action on the hook `<component>_messenger_envelope`, in the group `<component>`. Without Action Scheduler on the site it falls back to WP-Cron single events, each with a lease that redelivers it when its run dies. The action's whole argument, encoded as JSON, is at most 7936 characters: the encoded message body and its headers (stamps included) with the envelope's id, origin, transport and redelivery count, which leaves room for a redelivery copy within the 8000 characters Action Scheduler stores. No PHP serialization is written or read.
- **`wp-failure://default?table=<tablePrefix>messenger_failures`** is the durable failure transport, a table the schema step creates when the plugin passes `failureTable: true` to the `WpPluginOptions` constructor; `WpPluginOptions::$failureTable` then holds the table name (`null` when the plugin has none). The container build fails when a host transport has no durable failure transport.
- A queued command implements the framework's `CommandInterface` (`toPayload()`, `fromPayload()`). It runs as the user who dispatched it, or with no user when it was dispatched from WP-Cron, WP-CLI or a queue runner.
- `#[RecurringCommand]` with a fixed frequency of 60 seconds or more runs on WP-Cron. A cron expression or a calendar frequency runs on Action Scheduler and needs the `woocommerce/action-scheduler` package loaded before `plugins_loaded`.
- `MessengerCommandRegistrar` adds `wp <root> failed show|retry|remove` and `wp <root> recurring run <command>`.
- Delivery is at least once: keep handlers idempotent.

The plugin's own work, one-off or recurring, runs as commands on the bus. The how-to is [Queue work and run recurring commands](../../../how-to/wordpress/queue).

## WooCommerce

WooCommerce is optional and never a Composer dependency.

- `Domain\WooCommerce\WooCommerceAvailability::isAvailable()` probes at run time.
- `Security\Enum\WooCommerceCapability` lists the native WooCommerce capability strings next to `WpCapability`, for `CapabilityRegistrar`. A plugin's capability map never names one: it maps domain keys to the plugin's own capabilities.
- `Domain\WooCommerce\OrderReference` and `ProductReference` are `@internal`.

Payments, webhooks and store integrations are not in this adapter.

## Database ($wpdb)

- **`Database\WpdbConnectionAdapter`** (`@api`) is the only object that knows `$wpdb`. Everything above it (query builders, repositories, models) depends on the framework's `ConnectionAdapterInterface`. Rows come back as associative arrays.
- **`Database\WpTableNames`** (`@api`) maps a logical table name to `$wpdb->prefix . <tablePrefix> . <name>`, read on each call so it follows `switch_to_blog()`. Names are logical only: one that already carries the prefix is prefixed again. The dialect's `table()` and the schema chain use it, so they agree on one physical name. A name that is not a bare identifier is refused.
- **`Database\WpdbSqlDialect`** (`@api`) is MySQL and MariaDB.
- **Schema.** The plugin's tables are declared with the framework's schema attributes on the classes of `schemaClasses()` and applied through `dbDelta()` by `Database\Schema\WpSchemaUpgrader`, at activation and at boot, when the stored version is behind `WpPluginOptions::$schemaVersion`. The upgrade is additive and fails closed: a type or default change of an existing column throws before anything is applied, even when nothing else changes, and the stored version does not advance ([Persistence](../../../how-to/wordpress/persistence)).
- **Capabilities reported by `supports()`:**

| `Capability` | Reported | Why |
| --- | --- | --- |
| `Transactions` | yes | `START TRANSACTION` / `COMMIT` / `ROLLBACK`; meaningful only on InnoDB |
| `JsonWhere` | yes | MySQL 8.0 and MariaDB 10.11 JSON functions |
| `Upsert` | yes | `INSERT ... ON DUPLICATE KEY UPDATE` |
| `RowLock` | yes | InnoDB `SELECT ... FOR UPDATE` |
| `Streaming`, `Returning`, `SchemaDiff` | no | results are buffered; MySQL has no `RETURNING`; WordPress owns its schema through `dbDelta()` |
| `UpdateLimit` | yes | MySQL and MariaDB accept `UPDATE ... LIMIT`; the query builder's `update()` honours `limit()`, and `updateOrInsert()` changes one of several matching rows |

- **Native content.** `Domain\Post\PostRepository`, `PostMetaRepository`, `Domain\User\UserRepository` and `UserMeta` cover posts, post meta, users and user meta; `Persistence\PostQueryBuilder` builds `WP_Query` reads ([Repositories](../../../how-to/wordpress/repositories)).

## Boot diagnostics

`Diagnostics\` answers "did my package boot?" from the command line, so a health check or a pipeline can gate on it. A URL that answers `200` does not prove that a plugin booted.

- **Registration.** `DiagnosticsRegistry` holds a WordPress filter name ([neutral default](./configuration#neutral-defaults) `middaglib_diagnostics`). `register(PackageProbe $probe)` adds the probe on that filter, so every plugin that shares the filter name meets in one report.
- **`PackageProbe`.** A package name, its version, its kernel class, an optional entry class, extra checks and an optional autoloader path. It holds names only: declare it in the main plugin file, before the kernel boots, so a failed boot shows up as a failed check instead of a missing package.
- **`BootReport`.** Per package, it checks that the entry class resolves and from which file, that the kernel booted (it never boots it) and that a version was declared. Then it runs the package's own checks, then the checks the kernel's options imply: `failure-table` when the plugin has a failure table, and `permalink-structure`. A check that throws becomes a failure and the next check still runs.
- **Host-level checks.** `Contract\DiagnosticCheckInterface`, with `CallbackCheck` as a closure shorthand, adds a check with a `CheckScope` of `Boot` or `Render`. Until a render check runs, the report says that it covers boot only.
- **WP-CLI.** `DoctorCommandRegistrar` registers `wp <root> doctor`. The command takes `--expect=a,b`, `--strict` (warnings fail too) and `--format=text|json`, and exits `0` when healthy, `1` when broken and `2` on a bad `--format`. Outside WP-CLI, `register()` does nothing.

The how-to is [Boot diagnostics](../../../how-to/wordpress/diagnostics).

## Out of scope by design

- **Token authentication.** No bearer-token or JWT code ships here. A token plugin authenticates the request through WordPress's `determine_current_user`, and a plugin that accepts its bearer tokens confirms them with `WpPluginOptions::$bearerTokenCheck` ([REST controllers](../../../how-to/wordpress/rest-controllers#6-accept-bearer-tokens)).
- **Governed concerns.** Item storage, query engine, audit and activity feeds, outbox, tenancy, rate limits, payments, webhooks and CRM live in proprietary packages downstream.
- **Widgets.** No `register_widget()` / `WP_Widget` surface. A plugin reaches the front end through the routing surfaces, shortcodes and the Inertia glue.
- **Callbacks the adapter does not gate.** The adapter registers no block `render_callback`, no `register_rest_field()` callback, no meta `auth_callback` and no heartbeat handler. A plugin that registers one gates it itself ([Routing Surfaces](./routing-surfaces#callbacks-outside-the-kernel)).
