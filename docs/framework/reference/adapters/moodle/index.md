---
title: 'Reference — Moodle Adapter'
---

# Reference — Moodle Adapter

Implementation reference for `middag-io/moodle` ([middag-php-moodle](https://github.com/middag-io/middag-php-moodle)), the OSS adapter that plugs Moodle into the framework's ports. This page is the entry point of the adapter: what it is, what it needs, where its public surface is listed, then the reference pages grouped by topic (the sidebar uses the same clustering). Pages marked **downstream** document mechanisms that live in proprietary packages built on the adapter, not in the adapter itself.

## What it is and who it is for

- A library, not a Moodle plugin. It implements the framework's ports with Moodle APIs: bootstrap, configuration, user context, translation, mail, cache, the database connection, the filesystem, the HTTP entry and emitter, the session, the access strategies, the Messenger transports, the maintenance gate and the host event bridge ([Adapter Port Catalog](../../bridge-contracts), Moodle column).
- It ships no composition root. Each Moodle plugin built on it is a product: it declares `final class Kernel extends \Middag\Moodle\Runtime\Kernel`, names its component, its facade base, its Model base and its composition root, and every entry point (`index.php`, `lib.php` callbacks, tasks, the privacy provider) calls a static method of that class. Two products on one site never share a container, a facade slot, a Model slot or a component identity.
- It carries no product feature and imports no proprietary MIDDAG code ([Boundary & Whitelist](./boundary-whitelist)).
- For developers of a Moodle plugin built on `middag-io/framework`, and for developers who maintain the adapter itself.

## Requirements and install

| Item              | Value                                                                                                                                                       |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Package           | `middag-io/moodle` ([middag-php-moodle](https://github.com/middag-io/middag-php-moodle)), Apache-2.0                                                         |
| PHP               | `^8.3`: 8.3, 8.4, 8.5 and 8.6, within the PHP versions the Moodle version supports; with the `json` extension                                               |
| Symfony           | `^7.4 \|\| ^8.1` for every Symfony component it requires (contracts and polyfills keep their own ranges)                                                    |
| Sibling libraries | `middag-io/framework` and `middag-io/ui`, each `^2.0`                                                                                                       |
| Moodle            | 4.5 from 4.5.17 (PHP 8.3), 5.1, 5.2 and 5.3 (PHP 8.3 and 8.4); 4.5.17 is the lowest 4.5 release the integration job installs                                |
| Database engines  | PostgreSQL, MySQL and MariaDB, as supported by the Moodle version; SQL Server and Oracle are outside the range                                              |

```bash
composer require "middag-io/moodle:^2.0@RC"
```

The `@RC` flag (or `"minimum-stability": "rc"` in the plugin's `composer.json`) is needed while `2.0` is a release candidate. The require pulls `middag-io/framework` and `middag-io/ui`. The product's composition root builds the container with `Runtime\MoodleBootstrap` and lets `Runtime\MoodleContainerCache` dump it under `$CFG->localcachedir`. Moodle 4.5 runs up to PHP 8.3, so a plugin that ships its `vendor/` to a Moodle 4.5 site resolves it on PHP 8.3: a `vendor/` resolved on PHP 8.4 or later installs Symfony 8.x, which PHP 8.3 cannot run.

Two framework-based products work in one Moodle request when both ship the same versions of the `middag-io/*` libraries and the same minor of every `symfony/*` package. The kernel checks this at its first boot, and the plugin's status check (`Runtime\MoodleLibraryVersionCheck`) reports a difference in Moodle's status report.

The platform rules behind these values are in [Platform](/libraries/reference/platform) and [Versioning and compatibility](/libraries/reference/versioning-and-compatibility#compatibility-matrix). Moodle bundles some namespaces that the adapter's dependency tree also uses: see [Shared-Namespace Dependencies](./shared-namespace-dependencies).

## Public surface

Support covers the types tagged `@api` only ([Supported surface](/libraries/reference/versioning-and-compatibility#supported-surface)). Every type carries exactly one of `@api` or `@internal`, and a test fails on a type without one. [`API-STABILITY.md`](https://github.com/middag-io/middag-php-moodle/blob/main/API-STABILITY.md) in the repository is the one list of the public surface, by namespace, and a test fails when it and the tags in `src/` differ; it also holds the port classes, the security guarantees and the host exceptions to Symfony. All names below are relative to the `Middag\Moodle\` namespace.

| Area                      | `@api` types                                                                                                                                                                                                                                                                                    |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Domain model              | `Domain\*` entities, DTOs and enums for courses, users, enrolments, groups, roles, contexts, grades, completion, calendar, messages, files, custom fields, events and the platform; the domain `Contract\` interfaces (the `*ServiceInterface` types and `FileAreaHandlerInterface`) and their `final` `*Service` concretes, which a consumer registers by name |
| Settings and definitions  | `Settings\*` (the admin setting types under `Settings\Type`, `Settings\Page`, `Settings\SettingsResolver`) and `Definition\*` (the declarative plugin definitions, with `Definition\Contract\DefinitionInterface`)                                                                              |
| Moodle API wrappers       | `Support\Moodle` (the static aggregator) and the `Support\*` wrappers, one per Moodle API, listed in the [API coverage](./api-coverage-inventory); the bridges `Support\DiBridgeSupport` ([DI bridge](./di-bridge-mechanics)) and `Support\RouterBridgeSupport` ([routing bridge](./routing-bridge-maturity)) |
| Security and privacy      | `Security\MoodleCapabilityChecker`, `Security\MoodleCapabilityMap`, `Http\Security\MoodleAuthenticator`, the `Security\ValueObject\Capability` and `Security\ValueObject\Sesskey` value objects, the `Security\Enum\CapabilityRisk` and `Security\Enum\CapabilityType` enums; `Privacy\Contract\*` and `Privacy\PrivacyProvider` |
| HTTP and output           | the controller bases `Http\Controller\AbstractController` and `Http\Controller\AbstractApiController`, `Http\Contract\MoodleControllerInterface`, `Http\Contract\RouterInterface`, `Http\MoodleResponseEmitter`, `Http\MoodleInputTimeZoneProvider`, `Http\Session\MoodleSessionStorage`, `Output\Contract\ViewAdapterInterface`, `Output\MoodleView`, `Output\MoodleRenderer`, `Output\NavbarService`, `Output\AbstractBlock`, the `Output\Table` helpers and `WebService\AbstractExternal` |
| Queue and schedule        | `Bus\MoodleAdhocTransport`, `Bus\AbstractMessengerAdhocTask`, `Bus\MoodleFailureTransport`, `Bus\FailedMessagesCli`, `Bus\ScheduledTaskProjection`, `Bus\AbstractRecurringCommandTask`, `Bus\MoodleUserContext` and `Bus\MoodleHostEventBridge` |
| Infrastructure            | `Cache\MoodleMucAdapter`, `Mail\MoodleMailTransport`, `Filesystem\MoodledataFilesystem`, `Translation\MoodleTranslator`, `Logging\MoodleLogger`, `Logging\MoodleActorResolver`, `Logging\MoodleOriginResolver`, `Database\Schema\XmldbSchemaAdapter`, `Persistence\VersionTracker`, `Persistence\Query\SqlGenerator`, `Persistence\UpgradeHelper` |
| Forms                     | `Form\DraftFileValueMapper`, which maps the `uploadToken` of a `middag-io/ui` `FileValue` to a Moodle draft area and back. The `Form\Mform*` field mapper and renderer are `@internal`                                                                                                        |
| Exceptions                | `Exception\EmailNotSentException`, `Exception\KernelBootException`, `Exception\LoginAsDispatchException`, `Exception\MoodleAdapterException`, `Exception\MoodleConfigurationException`, `Exception\MoodleTransportException` and `Exception\MoodleVersionException`                                                                  |
| Composition root          | `Runtime\MoodleBootstrap`, `Runtime\MoodleContainerCache`, `Runtime\HostCallback`, `Runtime\MoodleEnvironmentHint`, `Runtime\MoodleLibraryVersionCheck`, `Runtime\MoodleHostContext`, `Runtime\Loader\MoodleHookfileLoader`, `Shared\Enum\TextFormat` and `Shared\Util\Debug`                |

The composition-root concretes are public because a consumer must name them when it builds the container, not because their shape is a contract. Type your own code against the framework contract each one implements. The product kernel base `Runtime\Kernel`, the facade loader `Runtime\Loader\FacadeLoader`, `Runtime\MoodleComponentNameResolver` and `Database\TransactionManager` implement framework ports and are `@api` with the full promise: there is no experimental tier ([`API-STABILITY.md`](https://github.com/middag-io/middag-php-moodle/blob/main/API-STABILITY.md)).

Registering the adapter's `src/` by scanning the directory is not supported: register by name the services you use. `Http\Routing\RouteLoader`, `Http\Routing\PluginAwareUrlGenerator` and `Http\Routing\MoodleRouter`, which the kernel builds itself, are `@internal` (depend on `Http\Contract\RouterInterface`).

The concrete classes are `final`, except the named extension points: the abstract bases (the controller bases, `Domain\AbstractMoodleEntity`, `WebService\AbstractExternal`, `Output\AbstractBlock` and the `Bus` task bases), the product kernel base and three host wrappers, `Support\SettingsSupport`, `Support\NotificationSupport` and `Support\ThemeSupport`. Two `@internal` classes, `Output\Widget` and `Shared\Util\Helper`, are not `final` either, and are not extension points. The other host wrappers are a second tier: not for extension, and their signatures may change in a minor when Moodle changes the API they wrap.

What stays `@internal` is the wiring a consumer never names: the database connection adapter and SQL dialect, the config resolver, the maintenance gate, the container factory, the router and route loader, the destination guard of the HTTP client, the Inertia bridge and the convention helper `Support\CrudConventionResolver`. The framework contracts the adapter implements are in the [Adapter Port Catalog](../../bridge-contracts) and in the ports table of [`API-STABILITY.md`](https://github.com/middag-io/middag-php-moodle/blob/main/API-STABILITY.md#ports). The generated reference of the `@api` surface is described in [Documentation publication](/libraries/reference/publication#generated-api-reference); the reference pages below describe the adapter's mechanisms.

## Changelog, decisions and help

- [`CHANGELOG.md`](https://github.com/middag-io/middag-php-moodle/blob/main/CHANGELOG.md) records every release; [Releases](https://github.com/middag-io/middag-php-moodle/releases) carry the tags and the consumer impact of each release. [`UPGRADING.md`](https://github.com/middag-io/middag-php-moodle/blob/main/UPGRADING.md) starts at `2.0.0`.
- release-please cuts every release from Conventional Commits; there are no manual tags. The adapter shares only the MAJOR with the rest of the family: its MINOR and PATCH releases are its own, and its supported Moodle versions belong to it ([Lifecycle](/libraries/reference/versioning-and-compatibility#lifecycle)). There is a rare exception for [when a host breaks](/libraries/reference/versioning-and-compatibility#when-a-host-breaks).
- The decision records behind these pages live in [`middag-php-moodle/docs/decisions`](https://github.com/middag-io/middag-php-moodle/tree/main/docs/decisions).
- Questions and bugs: [issues of `middag-php-moodle`](https://github.com/middag-io/middag-php-moodle/issues). Security reports: [`SECURITY.md`](https://github.com/middag-io/middag-php-moodle/blob/main/SECURITY.md) (security@middag.io); do not open a public issue for a vulnerability. Contact: opensource@middag.io for open-source questions, services@middag.io for services.

## Boundary & Coverage

- [Support Layer & Anti-Patterns](./support-class-inventory)
- [Boundary & Whitelist](./boundary-whitelist)
- [API Coverage & Version Gates](./api-coverage-inventory)
- [Shared-Namespace Dependencies](./shared-namespace-dependencies)

## DI & Events

- [DI Bridge](./di-bridge-mechanics)
- [Event Observation](./event-observation-detail)

## Routing & Navigation

- [Routing Bridge Maturity](./routing-bridge-maturity)
- [Navigation Integration](./navigation-integration-detail)
- [File Areas & Pluginfile Routing](./file-areas-pluginfile-routing)

## Config & Cache

- [Settings & Config Keys](./settings-and-config-keys)
- [Config Schema Inventory](./config-schema-inventory) (downstream)
- [Cache Decorator](./cache-decorator) (downstream)

## External Services & Data Migration

- [External Services & Mobile API](./external-services-migration)
- [Import Repository (Backup/Restore)](./import-repository-contract) (downstream)

## Frontend & Codegen

- [Frontend Build & Theme Bridge](./frontend-build-detail)
- [Statics Generation](./statics-generation)

Related framework pages: [Adapter Port Catalog](../../bridge-contracts) (the Moodle column, including the transaction mapping) and [Module Layout Convention](../../module-layout-convention#moodle-adapter-host-domain-surface).
