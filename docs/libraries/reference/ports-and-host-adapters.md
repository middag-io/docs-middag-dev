---
title: 'Ports and host adapters'
---

# Ports and host adapters

Which ports each library defines or implements, and how a host adapter binds them. Each library fills only its own section. Related: [Documentation minimum](./documentation-minimum), [PHP Libraries](../).

## ui

`middag-io/ui` defines no framework port and implements none: it is the foundation layer, with no dependency but PHP, and it imports nothing from the rest of the stack. It defines a few contracts that it does not implement, and the framework, a host adapter or a product implements them. These are the cross-package seams; the normative list is [The cross-package seams](https://github.com/middag-io/middag-php-ui/blob/main/API-STABILITY.md#the-cross-package-seams).

| Contract (under `Middag\Ui`) | Implemented by | Role |
| ----------------------------- | -------------- | ---- |
| `Form\Contract\FormRendererInterface` | `middag-io/framework` (the Inertia renderer) and the host adapters | Turns a `Form` contract into transport output for one `RenderTarget`. |
| `Form\Contract\FormInterface` | The form classes of the framework and adapter layers, and of products | The form lifecycle: schema, hydration, validation, submission. `ui` ships no implementation. |
| `Form\Contract\FieldInterface` | The field classes of the framework and adapter layers | A field of a form schema. `ui` ships no implementation. |
| `Navigation\Contract\NavigationRegistryInterface` | The host adapter | Registers the navigation tree, filters it by capability and resolves the active node. `ui` ships only the tree value objects. |
| `Action\Contract\ActionInterface` | Any consumer, for example a host-specific action that wraps `Action` | The marker for an action; an implementation must serialize to a valid wire payload. |

`PageInterface` is a marker: a page class implements it by extending `AbstractPage`, and how a host finds, registers or routes page classes is up to the host. The other interfaces under `Contract/` are implemented by value objects of the package (`PageBuilderInterface`, `BlockDescriptorInterface`, `CrudBuilderInterface`, `RegionBuilderInterface`) and are not extension points.

**Promise.** `NavigationRegistryInterface` and the builder interfaces follow the rule of [Builders are a call surface](https://github.com/middag-io/middag-php-ui/blob/main/API-STABILITY.md#builders-are-a-call-surface): a MINOR may add a method or an optional parameter, so an implementation keeps up. A host value travels as an opaque, host-neutral field that the adapter maps: a pending upload is `FileValue::$uploadToken`, and a `capability` is a token that `ui` never resolves.

## framework

`middag-io/framework` defines the ports and ships the standalone default of each; a host adapter implements the same contracts and the framework never calls a host API directly. A Symfony contract is the port wherever one fits. Every type carries `@api`, `@internal` or `@experimental`; the matrix in [`API-STABILITY.md`](https://github.com/middag-io/middag-php-framework/blob/main/API-STABILITY.md) says which class each contract is in. The rules are in [FW-015](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-015-hosts-are-adapters-of-framework-ports.md) and [FW-024](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-024-ports-stability-and-conformance-kit.md).

| Class | Rule | Promise | Examples |
| ----- | ---- | ------- | -------- |
| A | Common ports: the standalone default and both adapters implement them. | `@api`, a conformance test is required. | `BootstrapInterface`, `ConfigResolverInterface`, `ConnectionAdapterInterface` with `SqlDialectInterface`, `FilesystemInterface`, `AuthenticatorInterface` with `CapabilityCheckerInterface`, `CsrfTokenVerifierInterface`, `ResponseEmitterInterface`, the Symfony mail transport, translator, cache adapter and HTTP client |
| B | Host-side ports with no standalone default. Two ends make it `@api`; one end makes it `@experimental`. | `@api` or `@experimental`. | `HostEventBridgeInterface`, `ConditionCompilerInterface`, `SchemaBuilderAdapterInterface`, `HostSessionStorage`; one end: `TransactionManagerInterface`, `ComponentNameResolverInterface`, `FacadeLoaderInterface` |
| C | Services the standalone provides and the host may override. | `@api`. | `PasswordHasherInterface`, `SignatureVerifierInterface`, `SecretRedactorInterface`, `ErrorReporterInterface`, the Messenger transports |
| D | Concepts both adapters have and the framework has no port for. | `@api` of the adapter that owns it. The framework does not promise portability. | The router, capability registries, settings screens, privacy providers, host CSRF attributes |
| E | Asymmetric between hosts. | `@experimental`. | `KernelInterface`, `ModuleLoaderInterface`, `ServiceLoaderInterface` |

**Conformance kit.** Each port a host implements has an abstract PHPUnit test case in a `Conformance` namespace inside `src/`, so an adapter's own suite can extend it. The host supplies factories and a few capability answers; the clauses are `final`, so a subclass cannot weaken one.

| Port | Kit class (under `Middag\Framework`) |
| ---- | ------------------------------------- |
| Access: authenticator and capability checker | `Http\Security\Conformance\AccessConformanceTestCase`, `AccessInvariantConformanceTestCase`, `UnknownCapabilityDeniesConformanceTestCase` |
| CSRF token verifier | `Http\Security\Conformance\CsrfTokenVerifierConformanceTestCase` |
| Host session storage | `Http\Session\Conformance\HostSessionStorageConformanceTestCase` |
| HTTP client decorator | `Http\Client\Conformance\HttpClientDecoratorConformanceTestCase` |
| Response emitter | `Http\Conformance\ResponseEmitterConformanceTestCase` |
| Mail transport | `Mail\Conformance\MailTransportConformanceTestCase` |
| Cache adapter | `Cache\Conformance\CacheAdapterConformanceTestCase` |
| Translator | `Translation\Conformance\TranslatorConformanceTestCase` |
| Connection and dialect | `Database\Conformance\ConnectionDialectConformanceTestCase` |
| Version tracker | `Database\Conformance\VersionTrackerConformanceTestCase` |
| Filesystem | `Filesystem\Conformance\FilesystemConformanceTestCase` |
| Config, maintenance gate, hookfile loader, host context, bootstrap | `Kernel\Conformance\*ConformanceTestCase` |
| User context, host receiver, host task failure | `Bus\Conformance\*ConformanceTestCase` |
| Router surface | `Http\Routing\Conformance\RouterSignatureConformanceTestCase` |

The framework runs each kit class against its own defaults in CI, and an adapter release is cut only when its subclasses pass.

**One kernel per plugin.** A plugin is the unit with its own composition root. On Moodle and WordPress, each plugin boots its own kernel, container, facade slot, Model slot and component context, and injects its own `HostComponentContextInterface`. The default slots serve the standalone runtime only. See [FW-016](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-016-statics-as-a-bounded-exception.md).

## Moodle adapter

`middag-io/moodle` defines no framework port: it implements the framework's contracts on Moodle's APIs, and a Symfony contract is the port wherever one fits. Every type carries `@api`, `@internal` or `@experimental`; a type with no tag is `@internal`. The rule per class, as it applies here, is in the [ports table](https://github.com/middag-io/middag-php-moodle/blob/main/API-STABILITY.md#ports):

| Class | What the Moodle adapter does | Promise here |
| ----- | ---------------------------- | ------------ |
| A | Implements the common ports on Moodle: bootstrap, config, connection and dialect, version tracker, filesystem (`moodledata`), authenticator and capability checker, sesskey verifier, response emitter, mail transport (`email_to_user()`), cache adapter (MUC), translator (`get_string()`), the HTTP client guard (Moodle's cURL security), user context, maintenance gate, hookfile loader and host context. Each runs the framework's conformance kit in `tests/`. | The implementing class keeps its own tag; type your code against the framework contract. |
| B | Implements the host-side ports: host event bridge, condition compiler, schema builder (XMLDB) and host session storage. | Same as A. |
| B with one end, E | Implements framework ports the framework marks `@experimental` (the host kernel, the facade loader, the component-name resolver, the transaction manager). | A Moodle type that implements an `@experimental` framework port is `@experimental` too: a closed list in [`API-STABILITY.md`](https://github.com/middag-io/middag-php-moodle/blob/main/API-STABILITY.md#experimental-types), and its shape may change in a MINOR. |
| C | The standalone services are not reimplemented: Moodle already owns login, password policy and sessions. The Messenger transports are Moodle's adhoc queue (`moodle-adhoc://`) and failure table (`moodle-failed://`). | `@api`. |
| D | Host-specific concepts: `Http\Contract\RouterInterface`, the controller bases, `Security\MoodleCapabilityMap`, the settings types, the plugin definitions, the privacy contracts and the `Domain\*\Contract` services. | `@api` of this adapter, label "host-specific"; no portability promise, and the `Domain` contracts are never framework ports. |

**One kernel per plugin.** Each Moodle plugin built on the adapter declares `final class Kernel extends \Middag\Moodle\Runtime\Kernel`; the base keeps one instance per plugin class, so two plugins on one site never share a container, a facade slot, a Model slot or a component. See [MDL-026](https://github.com/middag-io/middag-php-moodle/blob/main/docs/decisions/MDL-026-container-boot-and-host-visibility.md).

## WordPress adapter

`middag-io/wordpress` defines no framework port: it implements the framework's contracts on WordPress's APIs, and a Symfony contract is the port wherever one fits. Every type carries `@api` or `@internal`; a type with no tag is `@internal`. The normative list is [`API-STABILITY.md`](https://github.com/middag-io/middag-php-wordpress/blob/main/API-STABILITY.md#the-public-surface).

| Class | What the WordPress adapter does | Promise here |
| ----- | ------------------------------- | ------------ |
| A | Implements the common ports on WordPress: bootstrap (`WpBootstrap`), config (`WpConfigResolver`), connection and dialect over `$wpdb`, version tracker (a `wp_options` row), protected filesystem under uploads, authenticator and capability checker over the plugin's `WpCapabilityMap`, nonce verifier (`wp_rest` and route tokens), response emitter, mail transport (`wp_mail()`), cache adapter (object cache or transients), translator (`__()`), the HTTP client (the framework's guarded client with a WordPress destination guard) and the user context. | `@api`. |
| B | Implements the host-side ports: host event bridge (native `do_action()` under `{component}/`), condition compiler, schema builder (`dbDelta()`), transaction manager, component-name resolver, the host kernel (`WpKernel`) and the facade loader, and host session storage. | `@api`. |
| C | The standalone services are not reimplemented: WordPress already owns login, passwords and its auth cookie. The Messenger transports are Action Scheduler with a WP-Cron fallback (`wp-action-scheduler://`) and a failure table (`wp-failure://`). | `@api`. |
| D | Host-specific concepts: `Http\Contract\RouterInterface`, the controller bases, the REST, admin and front registrars, `Security\WpCapabilityMap` and `WpCallbackGate`, the settings and definition builders, the privacy contracts and the `Domain` repositories. | `@api` of this adapter; no portability promise. |

**One kernel per plugin.** Each WordPress plugin built on the adapter declares `final class Kernel extends \Middag\WordPress\Runtime\WpKernel` and returns its values from `plugin()` as a `WpPluginOptions`; the base keeps one instance per plugin class, so two plugins on one site never share a container, a facade slot, a Model slot, a REST namespace or a hook prefix. See [WP-011](https://github.com/middag-io/middag-php-wordpress/blob/main/docs/decisions/WP-011-runtime-container-events-and-facades.md) and [Configuration & Identity](/framework/reference/adapters/wordpress/configuration).

## Demo application

`middag-io/demo-standalone` is an application: it defines no port and implements none for another package. Its host-free `domain/` types only against framework and Symfony contracts (`ConnectionAdapterInterface` behind its repositories, `AuthenticatorInterface`, `CapabilityCheckerInterface`, `ConfigResolverInterface`, `HookManagerInterface`, `MailerInterface`, `HttpClientInterface`, `TranslatorInterface`), and each of its three shells binds them for one target. See [Demo Application](/framework/reference/demo-standalone/), [DEMO-001](https://github.com/middag-io/middag-php-demo-standalone/blob/main/docs/decisions/DEMO-001-same-app-three-targets.md) and [DEMO-002](https://github.com/middag-io/middag-php-demo-standalone/blob/main/docs/decisions/DEMO-002-shell-boundary.md).

| Shell | Security ports, session and transports | What the shell binds itself |
| ----- | -------------------------------------- | --------------------------- |
| `shells/standalone` | The framework's `SessionAuthenticator`, `SessionCapabilityChecker` and `SymfonyCsrfTokenVerifier`, bound by `StandaloneApp`; Doctrine transports for `async` and `failed`, and `scheduler_default`. | `DemoComponentContext` (`HostComponentContextInterface`), `FlagFileMaintenanceGate` (`MaintenanceGateInterface`), `DemoHookfileLoader` (`HookfileLoaderInterface`), the `renderer`, `logger` and `inertia` options of `StandaloneApp::create()`, and in `config/services.php` the password hasher and, in debug or test, the capture mail transport. |
| `shells/moodle` | The adapter's authenticator, capability checker, sesskey verifier and session; `async` on `moodle-adhoc://async`, `failed` on `moodle-failed://default`. | The capability map `Kernel::CAPABILITIES` for `MoodleCapabilityMap`, the `InertiaConfiguration` as a definition its `Bootstrap::inertia()` builds over `MoodleInertiaBootstrap::configuration()`, `HelpdeskPrivacyRepository` as `PrivacyRepositoryInterface`, `NavigationRegistryInterface`, `MoodledataFilesystem` as the attachment store, a translator decorator and its own facade slot. |
| `shells/wordpress` | The adapter's authenticator, capability checker, nonce verifier and session; `async` on `wp-action-scheduler://default`, `failed` on `wp-failure://default`. | The capability map `Kernel::CAPABILITIES` for `WpCapabilityMap`, the `InertiaConfiguration` as a definition of `Kernel::services()`, `AdminUrlGenerator` as `UrlGeneratorInterface`, the personal data provider `HelpdeskPersonalData`, a translator decorator and its own facade slot. |

No shell implements, extends or decorates `AuthenticatorInterface`, `CapabilityCheckerInterface`, `CsrfTokenVerifierInterface`, `AccessGate` or `RouteAccessListener`. For each target, `tests/Shells/<Target>/SecurityBindingsTest` compiles the composition and checks that the three security ports resolve to the framework class (standalone) or the adapter class (hosts), with no decorator.
