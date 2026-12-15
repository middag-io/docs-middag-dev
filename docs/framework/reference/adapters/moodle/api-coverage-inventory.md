---
title: 'Moodle Adapter — API Coverage & Version Gates'
---

# API Coverage & Version Gates

Reference for how `middag-io/moodle` covers Moodle's APIs: the runtime version gates that let one codebase serve every supported Moodle version, the coverage registry (tiers A, B and C), and the `@api`/`@internal` classification of the adapter's host surface. Verified against `middag-php-moodle` `v2.0.0-rc.23` on 2026-12-15.

## One codebase, runtime gates

There is no branch or package per Moodle version. The adapter's support floor is Moodle 4.5; an API that only exists on newer (or older) versions is gated at runtime, either by version range or by detecting the symbol, and degrades to a defined behavior when absent.

| Mechanism                         | API                                                                                                                                                   |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Version range                     | `VersionSupport::supports($feature, $matrix)` with `['since' => 'x.y', 'until' => 'x.y']` rules; `VersionSupport::atLeast()`, `between()`, `assertMin()` |
| Symbol detection                  | `VersionSupport::symbolExists($fqcn)` (classes, interfaces and traits); `method_exists()` for single methods                                         |
| Per-definition gate               | `minMoodle` / `maxMoodle` on every `Definition/*` class, checked by `isCompatible($moodleVersion)` before a static file entry is emitted           |

## Version gates in the code

| API                              | Gate                                                                                                                                   | Behavior when unavailable                                                                                                   |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Hooks API                        | `HookDefinition` defaults to `minMoodle: '4.3'`                                                                                        | Hook entry not emitted into `db/hooks.php`                                                                                  |
| DI bridge (PSR-11 `\core\di`)    | No adapter check: the consumer's `db/hooks.php` entry for `\core\hook\di_configuration` only fires on hosts that have the hook | Nothing exported to Moodle's container; the framework container is unaffected. See [DI Bridge](./di-bridge-mechanics)        |
| Native router                    | `RouterBridgeSupport::isAvailable()`: `supports('moodle_router', ['since' => '5.1'])` and `symbolExists('core\router\route_loader_interface')` | Proxy inactive; routing only through the consumer's own entry points. See [Routing Bridge](./routing-bridge-maturity)        |
| Bootstrap 5 navbar markup        | `NavbarService`: `VersionSupport::atLeast('5.0')`                                                                                       | Bootstrap 4 attributes (`data-toggle`, `dropdown-menu-right`) instead of `data-bs-toggle`, `dropdown-menu-end`               |
| Read-replica table pinning       | `DbSupport::markTablesForPrimary()`: `method_exists($DB, 'mark_tables_for_primary')` (Moodle 5.2+)                                       | No-op                                                                                                                       |
| Check API                        | No runtime gate: the API predates the 4.5 floor                                                                                        | n/a                                                                                                                         |

## Coverage registry

Every Moodle API the boundary might touch is classified into one of three tiers, each with standard justification language:

| Tier | Name                    | Pattern                                                               | When                                                                         | Justification                                                      |
| ---- | ----------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| A    | Full integration        | `*Support`, entities, DTOs, enums, definitions, port implementations, contracts | API consumed by 2+ extensions, or a cross-cutting concern                    | "Essential to the framework: {reason}"                             |
| B    | Compatibility interface | Minimal contract or light wrapper                                     | API consumed by specific extensions; absorbs breaking changes                | "Protection interface: {reason}. Priority: {high\|medium\|low}"    |
| C    | Out of scope            | No artifact                                                           | Does not apply to the framework's purpose, or covered by its own mechanism   | "Out of scope: {reason}"                                           |

Admission to tier A requires 2+ real call sites, a wrapper that follows the [support pattern](./support-class-inventory), entities and DTOs that follow the [host domain layout](../../module-layout-convention#moodle-adapter-host-domain-surface), an updated [boundary allowlist](./boundary-whitelist), and, when the integration is non-trivial (DI, routing), its own decision record. A tier B interface is promoted to A once it has 3+ distinct operations or 2+ consuming extensions. The registry is reviewed by event (a new Moodle major version, a new extension, a product-discovery gap), not on a calendar.

### Tier A — 43 APIs

Access/Capability, Authentication, Backup/Restore, Cache, Config, Context, Course/Category/Cohort, DML, Enrolment, Events, External Services/Web Services, File, Form, Grade, Groups, Hooks, HTML Writer, Logging, Message, Navigation, Output/Rendering, Page, Plugin, Privacy (GDPR), Role, Session, Settings (Admin), String/i18n, Task, Upgrade, URL, User, Version, Preference, Calendar, Lock, Custom Fields, Check, Notification, Time, Competency, Routing (5.1+), DI (PSR-11, 4.4+).

All are available on the 4.5 floor except the gated rows in the table above. The registry was reconstructed when the legacy plugin had 38 wrappers; the adapter now has 42 (see [Support Layer](./support-class-inventory)).

### Tier C — out of scope

| #   | API                    | Justification                                                                                                                  |
| --- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| C01 | DDL (data definition)  | Persistence goes through the framework's repositories and schema adapter; tables live in `install.xml`                         |
| C02 | Deprecation            | The framework has its own deprecation model, independent of Moodle's `debugging()`                                             |
| C03 | Search (global search) | Global-search indexing is the extension's responsibility, through `\core_search\base` directly                                 |

## `@api` / `@internal` classification {#api-internal-classification}

Every class in `src/` carries an explicit stability tag. The default for the host domain surface is `@api`: extensions and external plugins consume the typed wrappers directly, so treating them as internal would be fiction. A class opts out with an explicit `@internal` tag.

| Area                                                                                                                             | Tag         | Notes                                                                                                                                                         |
| -------------------------------------------------------------------------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Domain/*` entities, DTOs, enums and `Contract/` interfaces; `Domain/AbstractMoodleEntity`                                       | `@api`      | Includes `CalendarEventDto` and `NotificationDto`                                                                                                             |
| Task and platform DTOs                                                                                                           | `@api`      | `Domain/Task/AdhocTaskDto`, `RunningTaskDto`, `ScheduledTaskDto`, `TaskSummaryDto`, `Domain/Platform/PluginDto`: the `@api` services return them               |
| `Domain/*` service implementations                                                                                               | `@api`      | `EnrolmentService`, `FileService`, `GroupService`, `MessageService`, `PlatformService`, `AdhocService`, `ScheduledService`, `UserService`: `final`, registered by name; type your code against their `Contract/` interface |
| `Definition/`, `Settings/` (DSL, `SettingsResolver`, `SettingsNamingPolicy`), `Privacy/Contract/`, `Domain/File/Contract/FileAreaHandlerInterface` | `@api`      | Safe to import directly; `Domain/Backup/Contract/BackupStepsProviderInterface` is `@internal`                                                                                                                                       |
| `Support/*Support`, `Support/Moodle`                                                                                             | `@api`      | Includes `DiBridgeSupport` and `RouterBridgeSupport`; except `CrudConventionResolver` (`@internal`)                               |
| `Runtime/Kernel`, `Runtime/MoodleBootstrap`, `Database/TransactionManager`, `Bus/MoodleHostEventBridge`, the `Http/Controller` bases, `Security/MoodleCapabilityChecker`, `Security/MoodleCapabilityMap`, `Http/Security/MoodleAuthenticator`, `Output/NavbarService`, `Output/AbstractBlock`, `Form/DraftFileValueMapper` | `@api`      | The consumer's composition root drives them, or the consumer names or extends them                                                                                                                  |
| Wiring built by the container or the kernel (`MoodleConfigResolver`, `MoodleConnectionAdapter`, `MoodleSqlDialect`, `MoodleMaintenanceGate`, `ContainerFactory`), the router and route loader, the Inertia bridge, `Form/Mform*`, `Output/Widget`, the `Http/Security` listeners and helpers | `@internal` | Bind or consume them through the framework port or the local `Contract/` interface, never by importing the concrete class                                     |

An `@api` class is part of the supported surface defined in [Versioning and compatibility](/libraries/reference/versioning-and-compatibility): from `2.0.0` a breaking change goes through deprecation in a MINOR and removal in the next MAJOR, never a silent rename. `API-STABILITY.md` in each library repository lists the surface.

## Enforcement state

| Check                                                                       | State                                                                    |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Every type carries exactly one of `@api` or `@internal`; `@experimental` is refused | **coded** — `tests/Tooling/ApiStabilityTagTest.php` (`everyTypeInSrcCarriesExactlyOneStabilityTag`) and `tests/Architecture/NoExperimentalTagTest.php` |

Not in the table: Tier A admission is a review judgment, and keeping `@internal` classes out of other packages' code is consumer code, which this package cannot check (MDL-001).

---

Decision records: MDL-002 and MDL-005 in [`middag-php-moodle/docs/decisions`](https://github.com/middag-io/middag-php-moodle/tree/main/docs/decisions).
