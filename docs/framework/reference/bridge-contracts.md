---
title: 'framework — Bridge Contracts (Adapter Ports)'
---

# Bridge Contracts (Adapter Ports)

The interfaces a host adapter (Moodle, WordPress, or a future host) implements to plug into `middag-io/framework`. Backs [FW-015](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-015-hosts-are-adapters-of-framework-ports.md) (hosts are adapters of the framework's ports), [FW-014](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-014-segregated-controller-role-interfaces.md) (controller roles) and [FW-023](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-023-infrastructure-services-on-symfony-contracts.md) (infrastructure services on Symfony contracts). See [Architecture](../explanation/architecture) for how these ports fit into the ecosystem.

## Rules every port follows

- **A host enters only through an adapter.** Only adapter packages call host APIs; the framework calls none (enforced by `composer check:portability`, see [Portability gate](#portability-gate)).
- **Most ports have an OSS default, and the rest are bound by the host.** The framework runs standalone with no adapter installed; an adapter only overrides a default. Six contracts have no implementation in the framework, listed in [Contracts without an OSS implementation](#contracts-without-an-oss-implementation). The standalone runtime is described in [Standalone Runtime](./standalone-runtime).
- **The consumer owns the composition root.** The product (or a standalone app) chooses the bootstrap, the adapter and the bindings. The OSS libraries ship no composition root of their own.
- **No product identity in the libraries.** Component name, asset version and base path reach the adapter at runtime through `HostComponentContextInterface`; defaults are neutral.
- **Adapters never import proprietary code.** Governed concerns live in proprietary packages downstream, which build on the same ports; an adapter is only ever handed what it must deliver to the host.

## Portability gate

`composer check:portability` runs two checks, and `composer check` (run by the framework's CI workflow) includes it:

- **Namespace axis, `deptrac.yaml`.** The `Framework` layer may depend only on `Ui`, `Symfony`, `Psr`, `Monolog`, `Nyholm`, `Doctrine`, `League`, `Sentry`, `Cron`, `PhpDocumentor` and Composer's runtime classes (`ClassLoader`, `InstalledVersions`). The conformance kits (`*\Conformance\*`) form their own layer, the only one that may name PHPUnit. A `Host` layer collects any Moodle or WordPress namespace (`core\`, `core_`, `mod_`, `local_`, `block_`, `tool_`, `WP_`, `Automattic\`), and no layer may depend on it. Deptrac runs with `--fail-on-uncovered`.
- **Host-globals axis, `bin/portability-scan.php`.** Scans `src/` line by line for Moodle globals (`global $CFG`, `$DB`, `$USER`, ...), `use` of Moodle namespaces, Moodle and WordPress host functions, hard-coded absolute paths, `$CFG->dirroot`/`wwwroot`/`dataroot`, and `require`/`include` statements. Exits 1 on any hit.

The acceptance floor is zero violations on both axes, with no exceptions allowlist.

## Contract table

Verified on 2026-12-15 against `middag-php-framework` `v2.0.0-rc.25`, `middag-php-moodle` `v2.0.0-rc.23` and `middag-php-wordpress` `v2.0.0-rc.14`. "—" means the adapter does not implement the port and the OSS default (or the consumer's own binding) applies. Since [FW-023](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-023-infrastructure-services-on-symfony-contracts.md), mail, translation and password hashing are Symfony contracts, not framework interfaces: the framework binds a Symfony default and an adapter overrides the binding.

| Contract | Home + OSS default | Moodle | WordPress |
|---|---|---|---|
| `BootstrapInterface` | `Kernel/Contract/` — the standalone runtime's own bootstrap is `@internal`; see [Standalone Runtime](./standalone-runtime) | `MoodleBootstrap` | `WpBootstrap` |
| `ConfigResolverInterface` | `Kernel/Contract/` — `EnvConfigResolver` | `MoodleConfigResolver` | `WpConfigResolver` |
| `HostComponentContextInterface` | `Kernel/Contract/` — no default: the host provides the neutral component identity (`componentName`/`assetVersion`/`basePath`); optional process-wide slot `Kernel/HostContext` | `MoodleHostContext` | `WpComponentContext` (injected, never through `HostContext`; see below) |
| `MaintenanceGateInterface` | `Kernel/Contract/` — `NullMaintenanceGate` | `MoodleMaintenanceGate` (`$CFG->upgraderunning`, `during_initial_install()`) | `WpMaintenanceGate` (`wp_is_maintenance_mode()`) |
| `HookManagerInterface` | `Kernel/Contract/` — `HookManager`, bound by the framework's defaults when nothing else is | — (`MoodleHostEventBridge` consumes the bound manager) | `HookManager`, bound by `WpBootstrap` (the string-hook registry behind the plugin's hook facade; host events still go to native WordPress hooks) |
| `ComponentNameResolverInterface` | `Kernel/Contract/` — no default | `MoodleComponentNameResolver` | `WpComponentNameResolver` |
| `HostEventBridgeInterface` | `Kernel/Contract/` — no default | `MoodleHostEventBridge` (delegates to `HookManager`) | `WpHostEventBridge` (native `do_action`; `WpBootstrap` binds the prefix `{component}/`, the class default is `middaglib/`; see [neutral defaults](./adapters/wordpress/configuration#neutral-defaults)) |
| `ConnectionAdapterInterface` (extends `RecordConnectionInterface`, which extends `ConnectionInterface`) | `Database/Contract/` — `PdoConnectionAdapter` | `MoodleConnectionAdapter` | `WpdbConnectionAdapter` |
| `SqlDialectInterface` | `Database/Contract/` — `StandardSqlDialect`, `MysqlSqlDialect`, `PostgresSqlDialect`, `PrefixingSqlDialect` | `MoodleSqlDialect` | `WpdbSqlDialect` |
| `SchemaBuilderAdapterInterface` | `Database/Contract/` — `DbalSchemaBuilderAdapter`, `MysqlSchemaBuilderAdapter`, `SqliteSchemaBuilderAdapter` | `XmldbSchemaAdapter` | `WpDbDeltaSchemaBuilderAdapter` (additive, through `dbDelta()`; built by `WpSchemaUpgrader`, not bound in the container) |
| `VersionTrackerInterface` | `Database/Contract/` — `MysqlVersionTracker` | `VersionTracker` | `VersionTracker` |
| `TransactionManagerInterface` | `Database/Contract/` — no default | `TransactionManager` | `WpTransactionManager` |
| `ConditionCompilerInterface` | `Persistence/Contract/` — no default; the host binds it | `SqlGenerator` | `WpdbConditionCompiler` |
| `ConnectionResolverInterface` | `Persistence/Contract/` — `SingleConnectionResolver` | — | `WpModelConnectionResolver` |
| `UserContextResolverInterface` | `Bus/Contract/` — `NullUserContextResolver`; `SessionUserContextResolver` for session-based standalone apps | `MoodleUserContext` | `WpUserContext` |
| `AuthenticatorInterface` | `Http/Contract/` — `SessionAuthenticator` | `MoodleAuthenticator` | `WpAuthenticator` |
| `CapabilityCheckerInterface` | `Http/Contract/` — `SessionCapabilityChecker` | `MoodleCapabilityChecker` | `WpCapabilityChecker` |
| `HostLoginPolicyInterface` | `Http/Security/Contract/` — no default: without a bound policy the access gate keeps its own behaviour | `MoodleLoginPolicy` | — |
| `ExceptionRendererInterface` | `Http/Contract/` — `DefaultExceptionRenderer` | `MoodleExceptionRenderer` | — |
| `ResponseEmitterInterface` | `Http/Contract/` — `SapiResponseEmitter` | `MoodleResponseEmitter` | `WpResponseEmitter` |
| `InputTimeZoneProviderInterface` | `Shared/Contract/` — `UtcInputTimeZoneProvider` | `MoodleInputTimeZoneProvider` | `WpInputTimeZoneProvider` |
| `FormRendererInterface` | `middag-io/ui` (`Form/Contract/`) — framework provides `InertiaRenderer` | `MformRenderer` | — (framework `InertiaRenderer`) |
| Symfony `TranslatorInterface` | `symfony/translation-contracts` — the framework binds Symfony's `Translator` through `StandaloneTranslator` | `MoodleTranslator` | `WpTranslator` |
| Symfony `MailerInterface` and `TransportInterface` | `symfony/mailer` — the framework binds `Mailer` over the `null://null` transport (`MailerFactory`), which drops mail without an error; a host transport extends `Mail/Transport/AbstractHostTransport` | `MoodleMailTransport` (`email_to_user()`) | `WpMailTransport` (`wp_mail()`) |
| Symfony `PasswordHasherInterface` | `symfony/password-hasher` — `NativePasswordHasher` | — | — |
| `ActorResolverInterface`, `OriginResolverInterface` | `Logging/Contract/` — `NullActorResolver`, `NullOriginResolver` | `MoodleActorResolver`, `MoodleOriginResolver` | `WpActorResolver`, `WpOriginResolver` |
| `SecretRedactorInterface` | `Logging/Contract/` — `DefaultSecretRedactor` | — | `WpSecretRedactor` |
| `ErrorReporterInterface`, `ProfileCollectorInterface` | `Observability/Contract/` — `NullErrorReporter`, `ProfileCollector` | — | — |

### Contracts without an OSS implementation

Six `@api` contracts have no implementation in the framework: `HostComponentContextInterface`, `ComponentNameResolverInterface`, `HostEventBridgeInterface`, `TransactionManagerInterface`, `ConditionCompilerInterface` and `HostLoginPolicyInterface`. A host adapter implements them, and a standalone app writes or omits them. `BootstrapInterface` is not in the list: the standalone runtime ships an `@internal` implementation, and each adapter ships its own. Optional collaborators that a class accepts as nullable are not in this list.

Logging and observability ports are documented in [Logging & observability](./logging-and-observability); database ports in [Database Schema & Migrations](./database-schema-and-migrations).

## Host identity in a shared process

`HostContext::set()` is a single process-wide slot that static adapter helpers outside the DI graph read through `HostContext::get()` (null when unset). It models one active host component per process, which holds for Moodle (one plugin boots per request). It does not hold for WordPress, where several plugins built on the WordPress adapter share one PHP process: each would overwrite the slot and the last write would win. WordPress consumers therefore never read `HostContext`; each plugin injects its `WpComponentContext` through its own container.

## Transactions — the Moodle mapping

`TransactionManagerInterface` (`Database/Contract/`, `@api`) has two boundaries; the one-aggregate-per-transaction policy they serve is the framework's ([FW-013](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-013-repository-persistence-boundary.md)). The Moodle adapter's `Database\TransactionManager` (`@api`) maps them onto Moodle's delegated transactions:

| Framework boundary                       | Moodle implementation                                                                                                                                                                                                                                       |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `executeAtomic(callable $operation)`     | `DbSupport::startDelegatedTransaction()`, run the operation, `allow_commit()`. On any `Throwable`: roll back and re-throw the original. A non-`Exception` `Throwable` is wrapped in a `moodle_exception` for `rollback()`, which only accepts exceptions; an exception thrown by `rollback()` itself is suppressed so the original surfaces |
| `executeGraceful(callable $operation)`   | Same start and commit. On failure it rolls back, then checks `$DB->is_transaction_started()`: if the outermost transaction has fully unwound, it **returns** the `Throwable`; if a transaction is still open (a nested boundary Moodle dooms), it re-throws, honoring Moodle's cascading rollback |

Moodle has no savepoint. A boundary opened inside an open one is a nested delegated transaction: its rollback marks the whole transaction for rollback and rethrows, and the enclosing commit then throws `dml_transaction_exception`, even when the caller caught the inner failure, so nothing written in either boundary is kept. Treat an inner failure as fatal to the enclosing transaction. After a failure, the outermost boundary rolls back (`force_transaction_rollback()`) a transaction Moodle left open, and a doomed outermost `executeGraceful()` returns the commit's `dml_transaction_exception`, not the inner failure.

Rules that apply on Moodle as on every host:

- One aggregate per transaction. Each aggregate commits on its own; coordination between aggregates goes through signals or events with eventual consistency, never a shared transaction.
- The only exception is a case where Moodle's own platform semantics force atomicity across the boundary, and it must be documented in code next to the call, with its justification.
- No automated check inspects call sites for cross-aggregate repository use inside the callable yet; the rule is enforced in review.

The WordPress adapter implements this port with `Database\WpTransactionManager` (`@api`), over the `$wpdb` connection adapter:

| Framework boundary | WordPress implementation |
| --- | --- |
| `executeAtomic(callable $operation)` | `WpdbConnectionAdapter::transaction()`: the outermost call runs `START TRANSACTION` and `COMMIT`, a nested one a savepoint; a failure rolls its own work back and is rethrown |
| `executeGraceful(callable $operation)` | The same boundary. At depth 0 it returns the `Throwable` after the rollback; inside an open transaction it rethrows, and the savepoint has undone the nested work alone, so the caller that holds the outer boundary decides |

The transaction belongs to the `$wpdb` connection, not to the plugin: a boundary another plugin opens inside it is a savepoint. Atomicity holds only for tables with a transactional engine (InnoDB); a rollback does not undo a write to a MyISAM table.

## Controller roles

`ControllerInterface` is the union of two host-neutral role interfaces, so a host composes only the roles its dispatch model runs:

| Role interface (`Http/Contract/`) | Members |
|---|---|
| `ContainerAwareInterface` | `setContainer()` |
| `RequestHandlingInterface` | `setRequest()`, `handle()` |

`interface ControllerInterface extends ContainerAwareInterface, RequestHandlingInterface {}`. The contract carries no access flag and no access role: an action declares login and capabilities with `#[Auth]`, and the access gate decides before the controller runs. Authentication itself is a port, `AuthenticatorInterface` (see the [contract table](#contract-table)).

| Package | Page/kernel controller base | REST/API base |
|---|---|---|
| framework | `AbstractController` (implements `ControllerInterface`) | `AbstractApiController extends AbstractController` |
| `middag-php-moodle` | `AbstractController extends` the framework `AbstractController` `implements MoodleControllerInterface`, which extends `ControllerInterface` and adds `preHandle()`, the course and enrolment check of `require_login($course, $cm)` | `AbstractApiController extends AbstractController` |
| `middag-php-wordpress` | `AbstractWpController extends` the framework `AbstractController` | `AbstractWpRestController implements ContainerAwareInterface` only, the container role of the framework; a listed controller adds the adapter's `RestControllerInterface` itself — the WordPress REST registration model (`register_rest_route` with a `permission_callback` per endpoint) has no single `handle()` cycle, so it shares no inheritance chain with the kernel controllers |

The framework grows no WordPress-REST-shaped surface; the REST contract stays in the adapter.

## Mail — Symfony Mailer over a host transport

Mail follows [FW-023](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-023-infrastructure-services-on-symfony-contracts.md): the framework declares no mail interface or message object of its own. Code sends a Symfony Mime `Email` through Symfony's `MailerInterface`, and the host decides delivery by binding a `TransportInterface`.

- **Default.** When nothing else is bound, the framework binds `Mailer` over the transport built by `Mail/MailerFactory` from `MailerFactory::DEFAULT_DSN`, `null://null`: mail is dropped without an error, because a standalone install has no mail server. The framework never reads mail credentials from the environment; a component that wants SMTP or an API transport passes its own DSN to `MailerFactory`.
- **Host transport.** An adapter extends `Mail/Transport/AbstractHostTransport` (`@api`) and implements `deliver(Email $email, Envelope $envelope)`. Before `deliver()` runs, the base class refuses a message that is not an `Email`, an envelope recipient outside `acceptedRecipients()` (a Bcc header counts as an envelope recipient), and a subject or header value containing CR or LF, so nothing is sent or partly sent on a refusal. Symfony's `MessageEvent`, `SentMessageEvent` and `FailedMessageEvent` still fire.
- **Adapters.** The Moodle adapter binds `MoodleMailTransport` (over `email_to_user()`) with a `MailerInterface` over it; the WordPress adapter binds `WpMailTransport` (over `wp_mail()`).
- **Conformance.** `Mail/Conformance/MailTransportConformanceTestCase` is the kit a host transport runs in its own test suite.

## Observability — error reporting and profiling ports

`Observability/` holds two ports that an adapter is **not required to implement** — any layer (adapter, downstream package, product, or a standalone consumer) can bind an implementation, and the OSS ships a working default either way.

- **`Observability/Contract/ErrorReporterInterface`** — `report(Throwable $throwable, array $context = []): void`, the seam for shipping errors to an external tracker so kernel and domain code never depend on a vendor SDK directly. Implementations must **never throw** — error reporting is best-effort telemetry, not something that should ever break the request it's reporting on. OSS implementations: `NullErrorReporter` (the default, discards) and `SentryErrorReporter` — usable once the consumer installs `sentry/sentry` (a composer `suggest`, never a framework dependency). The host initialises the SDK itself; without an initialised SDK, Sentry's own capture functions are a no-op, so binding `SentryErrorReporter` without a DSN configured is harmless.
- **`Observability/Contract/ProfileCollectorInterface`** — the sink for runtime profiling events: `record(category, label, context, durationMs)`, `events()`, `reset()`. Categories are free-form strings (`bus`, `hook`, `query`, …). The OSS implementation `ProfileCollector` holds events in-memory for the lifetime of the request, plus a concrete-only `byCategory()` convenience method that isn't part of the contract itself. Three consumers are already wired in-tree: `Bus/Middleware/ProfilingMiddleware` records every dispatched message under `bus` (timed in a `finally` block, so a failed dispatch still shows up), `Kernel/Manager/HookManager` records fired filters/actions under `hook` (opt-in, via `setProfileCollector()`), and `Http/FatalErrorHandler` records shutdown fatals under `fatal`. No shipped adapter records under `query` today. Bind one collector instance and inject it everywhere to get a single timeline a dev profiler or debug bar can read back.
