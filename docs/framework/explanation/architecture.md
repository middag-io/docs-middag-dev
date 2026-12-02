---
title: 'framework — Architecture'
---

# Architecture

`middag-io/framework` (the `middag-io/middag-php-framework` Composer package) is the host-agnostic kernel at the center of the MIDDAG PHP ecosystem — DI, HTTP, routing, a command bus, an immutable query builder, forms, logging, an Inertia bridge, and a typed exception hierarchy, wrapped over Symfony, PSR, Monolog and Inertia under one coherent API. Apache-2.0 licensed.

It exists to decouple a business domain from whatever platform hosts it: controllers, forms, queries and services are written against contracts, and the same code then runs standalone, inside Moodle, or inside WordPress by swapping a thin adapter underneath it. The payoff is testability, portability, and a domain that survives platform upgrades.

## What the framework is, and is not

**Is:**

- **A host-agnostic kernel** — DI, HTTP, routing, a command bus, an immutable query builder, forms, logging, an Inertia bridge, and a typed exception hierarchy, under one coherent API over Symfony, PSR, Monolog and Inertia.
- **Contract-first** — every host-facing capability is an interface, and most have an OSS default, so the framework runs with no adapter installed at all. Seven contracts have no default (the bootstrap, the two component contracts, the host event bridge, the transaction manager, the signal dispatcher and the condition compiler); they are listed in [Bridge Contracts](../reference/bridge-contracts#contracts-without-an-oss-implementation).
- **Its own Active-Record layer**, Eloquent-*like* but not Eloquent — host-agnostic, built on `ConnectionAdapterInterface`. Full API-surface comparison: [Active Record ↔ Eloquent Compatibility](../reference/active-record-eloquent-compatibility).

**Is not:**

- **A host.** It never knows Moodle or WordPress — that knowledge lives entirely in adapters.
- **The governed domain engine.** Reliable event delivery (Signal + outbox), the governed job record (attempt history, correlation, deduplication and audit), EAV and multi-tenancy are `middag-io/core`, a proprietary package layered on top, with internal libraries of its own. The durable transport, the retry policies and the cron engine are in the framework. The framework ships only the generic seam — for example the `SignalDispatcherInterface` contract — the outbox implementation itself is core.
- **A framework that hides the domain.** The goal is the opposite: a domain free of the host's constraints, not one wrapped in new ones.

Five design promises run through everything below: the domain is absolute (plain PHP objects, no mandatory framework base class), the host is a detail (Ports & Adapters), persistence is isolated to infrastructure, DX doesn't cost architectural purity (DI + Facades implemented as real proxies, not magic globals), and named host events reach whatever hook system a host uses through an adapter (`HostEventBridgeInterface`).

## The four pillars (dependency rings)

The ecosystem is **Hexagonal (Ports & Adapters)**, arranged in four rings. Dependency only ever points downward.

```
┌─ Pillar 4 — Composition Root (Product) ── the products (see the table below) ──────┐
│  Aggregate Roots, vertical slices, the business. Wires everyone in composer.json.  │
└───────────────┬───────────────────────────────────┬──────────────────────────────┘
                │ imports                            │ imports
        ┌───────▼────────┐                  ┌────────▼─────────┐
        │ Pillar 3 — CORE │                  │ Pillar 2 — ADAPTERS│
        │ (internal)     │                  │ (OSS)            │
        │ Signal/outbox, │                  │ middag-php-moodle│
        │ Job, EAV,      │                  │ middag-php-      │
        │ multi-tenant   │                  │ wordpress        │
        │ (+ internal    │                  │ ($DB/$wpdb wrap) │
        │  libraries)    │                  │                  │
        └───────┬────────┘                  └────────┬─────────┘
                │ imports                            │ imports
                └──────────────┬─────────────────────┘
                       ┌───────▼─────────────────────────────────┐
                       │ Pillar 1 — OSS Foundation                │
                       │ middag-php-framework  ──▶  middag-php-ui  │
                       │ (Ports: contracts, kernel, query, forms) │
                       └──────────────────────────────────────────┘
```

| Pillar | Repositories | What it is | Dependency rule |
|--------|--------------------------------------------------------|------------|-----------------|
| **1. OSS Foundation** | `middag-php-framework`, `middag-php-ui`; with them, outside the rings, `middag-php-demo-standalone` | The **Ports**: contracts, DI, HTTP, query, forms, bus, hooks. The demo is the pillar's runnable example application and proof harness. | `framework` wraps Symfony/PSR/Monolog (not zero-dep — see below). `ui` is pure PHP (`require: php` only). The demo depends on `framework` and `ui`; nothing depends on the demo. |
| **2. OSS Adapters** | `middag-php-moodle`, `middag-php-wordpress` | The **Adapters**: implement the bridge contracts by talking to `$DB`/`$wpdb`. | Depend on `middag-php-framework` (and `middag-php-ui`) + the platform. Never import proprietary code — they stay OSS. |
| **3. CORE (internal, proprietary)** | `middag-php-core` and other internal libraries | The business engine: governed Signal + outbox, async Job, EAV, multi-tenant (`core`), with supporting internal libraries. Not free open source. | `core` requires `middag-php-framework`, `middag-php-ui` and internal libraries of its own. It does not require the adapters: its host layer under `src/Adapter/<Host>/` uses them, and the product installs the adapter for its host. `core` declares both adapters in `suggest`, with the reason "required by `src/Adapter/<Host>/` on that host"; the product still installs and pins the adapter. `conflict` ranges for adapter MINORs that `core` does not support are optional. Everything outside that host layer programs against the Pillar 1 interfaces. |
| **4. Composition Root** | `moodle-local_middag`, `wp-plugin-middag`, `wp-plugin-middag-account` | The real modular monolith: Aggregate Roots, vertical slices. | The only pillar that wires everything: imports framework + core + a specific adapter. |

### OSS and internal libraries

The pillars carry two kinds of library, and the difference is a rule, not a label.

- **OSS (Apache-2.0):** `middag-php-ui`, `middag-php-framework`, `middag-php-moodle`, `middag-php-wordpress` and `middag-php-demo-standalone`. Free to use, documented in full on this hub.
- **Internal (proprietary):** `middag-php-core` and other internal libraries. They are not free open source. Their documentation lives in their own repositories. Of `middag-php-core`, this hub publishes only the API that products and third-party extensions need ([Documentation publication](/libraries/reference/publication)).
- **Product features are not in the OSS libraries.** Governed event delivery, the governed job record with audit, EAV, multi-tenancy and every product feature live in the internal libraries or in the products. An OSS library ships the generic seam (a contract, an OSS default), never the product behavior behind it.
- The OSS libraries form one version family (shared MAJOR) with one lifecycle, separate from the products' and from the internal libraries' own lines ([Versioning and compatibility](/libraries/reference/versioning-and-compatibility)).
- The demo (`middag-php-demo-standalone`) sits with Pillar 1, outside the dependency rings, as a complete example application. Its coverage ledger tracks every `@api` symbol of `ui` and `framework`: covered by a demo test or end-to-end spec, proved by the host adapters, or a gap with its reason. The adapters are out of its scope: the demo runs with no host.
- This hub is the normative architecture of the OSS libraries. A `docs/architecture.md` (or similar) in an OSS repository is a pointer to this page, not a second copy.

### The boundary invariant

```
core (proprietary) ──imports──▶ framework (OSS) ──imports──▶ ui (OSS)
       ▲ never back ──────────────────┘ never back ────────────────┘
```

OSS libraries never import `core`/proprietary code. If OSS code needs governed pub/sub, async jobs, EAV or multi-tenancy, it belongs to core instead — the framework exposes only the **contract** (for example `Bus\Contract\SignalDispatcherInterface`); the outbox/Signal implementation is core.

Because the adapters are independent OSS libraries written against the same contracts, the ecosystem is a real pluggable platform: a community `middag-php-magento` or `middag-php-drupal` adapter is architecturally possible without touching this framework at all.

### What Pillar 1 actually depends on

Pillar 1 is not zero-dependency across the board — only `middag-php-ui` is:

- **`middag-php-ui` — pure PHP.** `composer.json require` is `php: ^8.3`, nothing else. Grepping `Moodle|wpdb|PDO|Database\\|CommandBus|Illuminate|Symfony\\` in its `src/` returns empty — it is the one truly zero-dependency pillar.
- **`middag-php-framework` — wraps Symfony.** It does not reinvent DI, routing or validation: it wraps **Symfony** (`dependency-injection`, `http-foundation`, `http-kernel`, `routing`, `messenger`, `validator`, `serializer`, `cache`, `uid`, `clock`, `http-client`), **PSR** (3 log, 7/15/17/18 HTTP, 11 container, 16 simple cache, 20 clock), **Monolog** and `nyholm/psr7` under one coherent, Symfony-like API. It requires `middag-php-ui` as well. `illuminate/database`, `doctrine/dbal`, `symfony/doctrine-messenger`, `league/flysystem` and `sentry/sentry` appear only as composer `suggest` entries, never as a `require`.
- **Vendor types stay inside.** At its public boundaries the framework exposes PSR-15/PSR-7 and its own types. Where a consumer would otherwise import a vendor type, the framework publishes its own name and reuses the vendor machinery behind it: `#[Lazy]` (shadows Symfony DI's), `MiddagDoctrineTransport` (an empty `final` subclass of Symfony's `DoctrineTransport`), `TransportInterface`/`MessageBusInterface` (empty extensions of Symfony Messenger's), `#[LogChannel]` (instead of Monolog's `#[WithMonologChannel]`). The full list and the deliberate exceptions are in [PSR-15 Bridge & Middleware](../reference/psr15-bridge-and-middleware).

Pillar 1's agnosticism is about **not knowing the host** (Moodle/WP), not about being vendor-free. The framework has heavy dependencies; what it never has is a `use Moodle\` or a `global $DB`.

For where a new interface, enum or extension point physically lives inside any OSS lib's `src/`, see [Module Layout Convention](../reference/module-layout-convention). For the bridge contracts an adapter must implement to plug a host in, see [Bridge Contracts](../reference/bridge-contracts).

## The UI-agnostic guardrail

The presentation layer must stay agnostic of where data comes from or where it goes. The UI builders (`middag-php-ui`'s `Block/`, `Page/`, `Table/`, `Form/`, `Navigation/`, `Region/`, `Action/`) describe **what** to render — never **how** the data arrived nor where it goes next.

**Forbidden in `middag-php-ui`:** importing `Database`, `Connection`, `CommandBus`/Bus, `PDO`, the query builder, or any HTTP kernel.

Translation to the wire (the Inertia v3 protocol) is a **framework** seam, not a UI one: the framework consumes the UI contract and emits the Inertia protocol, in `Http/Inertia/` and `Form/Renderer/InertiaRenderer` (an implementation of `Middag\Ui\Form\FormRendererInterface`).

```
[ middag-php-ui ]            [ middag-php-framework ]              [ host ]
 Block/Page/Form    ──▶   Http/Inertia/  +  Form/Renderer/   ──▶   browser
 (pure contract)          (consumes contract, emits wire v3)
        │
        └── NEVER knows Database / Bus / Connection / PDO
```

Rule of thumb: if presentation logic needs to know about a query or the bus, the boundary has been violated — move the decision to the controller/handler in the framework and hand the UI only the ready data.

## Async convergence and events

- **One bus.** `Bus/MessageBus` handles both `CommandBus` (CQRS, sync) and async dispatch via `MessageBusInterface` (Symfony Messenger) plus transport routing. The container's default `async` transport is `InMemoryTransport`; a durable Doctrine transport ships for standalone hosts ([Standalone Runtime](../reference/standalone-runtime)). Governed Signal + outbox is **core**.
- **Host events.** `HostEventBridgeInterface` is the `@api` synchronous bridge for named events, implemented by the adapters (`MoodleHostEventBridge` over `HookManager`, `WpHostEventBridge` over native `do_action()`), paired with a per-instance `HookManager` (priority filters/actions, profiling). See [Hooks — Public Surface and Naming](../reference/hooks-public-surface). Post-commit outbox dispatch is core.

## Locked architectural decisions

A handful of cross-cutting decisions are treated as settled for the whole ecosystem, not just this repository:

- **The framework defines interfaces; adapters implement the kernel pattern** — never the reverse.
- **`ExtensionInterface` narrowed to `ModuleInterface`** (`Kernel/Module/`). The richer MIDDAG Extension concept and its loaders are core; adapters only ever know the bare `ModuleInterface` (OSS).
- **The QueryBuilder is immutable**; execution belongs to the adapter, via `ConnectionAdapterInterface`.
- **Async convergence is one sync bus + async via Messenger + routing.** Signal/outbox stays core.
- **Neutral host identity via `HostComponentContextInterface`** (`componentName`/`assetVersion`/`basePath`), received by injection. The bootstrap also stores it in the `HostContext` slot (`set()`/`get()`, with `get()` returning null when unset), which no library reads; the slot only serves host code that has no container at hand. This is distinct from `ComponentNameResolverInterface` (boot-failure classification) — the two overlap only on the component identifier.

## Known OSS boundaries — seams, not bugs

These are intentionally unresolved at the OSS layer: the seam exists, but the resolution belongs to a tier above. They are boundaries by design, not gaps waiting to be filled in this repository.

| Boundary | OSS seam that exists | Who resolves it |
|----------|----------------------|-----------------|
| Multi-plugin collision (same host, different versions) | Per-instance state, with the bounded statics listed below | Product (PHP-Scoper/Mozart at build) |
| No built-in rate limiting | `#[Middleware]` (+ composer `suggest symfony/rate-limiter`) | Adapter/Product/Core |
| Input sanitisation not centralised (validation only) | `AbstractFormRequest::rules()` / `#[ValidatedDto]` | Controller/Adapter |
| Host namespaces kept out of the framework; the domain layers of the tiers above are not linted here | `composer check:portability` (deptrac for host namespaces + `bin/portability-scan.php` for host globals) in the framework's CI | Framework for the host boundary — see [Portability gate](../reference/bridge-contracts#portability-gate); Product/Core for their own domain layers |
| Forward-only migrations (no `down()`) | `MigrationRunner::onUpgrade()` — see [Database Schema & Migrations](../reference/database-schema-and-migrations) | Adapter (xmldb/dbDelta) |
| No service-locator guard (Facades are service locators) | Discipline + `composer check` | PR convention / internal PHPStan rule |
| Outbox (post-commit) + governed job records | `SignalDispatcherInterface`/`MessageBusInterface`, retry/attempt seams | **Core**, by design |

### Bounded statics

The framework keeps state per instance, with one bounded exception: static facades and composition-root statics, which exist because some callers run outside the DI graph (host callbacks, static adapter helpers, attribute-driven entry points). Every one of them has a reset or swap seam for tests and long-running workers.

| Static state | Where | Lifetime | Reset / override seam |
|---|---|---|---|
| Facade container and resolved instances | `Kernel/Facade/AbstractFacade` | boot | `setFacadeContainer()`, `swap()`, `reset()` |
| Active host component context | `Kernel/HostContext` | boot (one slot per process) | `set()`, `reset()`; `get()` returns null when unset |
| Inertia URL generator, asset version, bootstrap HTML and app id | `Http/Inertia/InertiaAdapter`, `InertiaVersionManager`, `InertiaFactory` | boot | the setters |
| Inertia shared props | `Http/Inertia/InertiaManager::$shared` | request (written by `ShareFlashMiddleware` and `VerifyCsrfMiddleware`) | `InertiaManager::flush()`; a long-running worker must call it between requests |
| Active Record connection and cast resolvers, cast instances | `Persistence/Model` | boot | `setConnectionResolver()`, `setConnection()`, `setCastResolver()` (clears the cast instances) |
| Debug logger and config reader | `Shared/Util/Debug` | boot | `setRuntime()`, `resetRuntime()` |
| Reflection cache | `Http/Resolver/MethodParameterResolver` | process | pure cache of immutable reflection results |

Nothing resets these slots automatically: a test or a long-running worker calls the seam itself.

`HostContext` is a single slot per process. That is safe when one host component boots per request (Moodle); it is not safe when several components share a process (several WordPress plugins built on the WordPress adapter), so WordPress consumers never read `HostContext` and inject `WpComponentContext` through their own container instead. Everything else — `HookManager`, the container, the bus, loggers, repositories — is per instance.

### Contextual binding (native Symfony DI — no framework code involved)

"Same interface, different implementation depending on who asks" — for example, a read replica only for `ReportRepository`, the primary connection for everything else — needs **no new framework code**. The DI engine is Symfony's `ContainerBuilder`, which has native contextual binding; the wiring is product config, not a framework feature:

```php
// The default (autowiring/alias) gives the primary connection to everyone;
// only ReportRepository receives the read replica.
$container->getDefinition(ReportRepository::class)
    ->setArgument('$connection', new Reference('connection.replica'));
```

The framework keeps single-interface auto-aliasing as the common case; contextual binding is a product opt-in on top of it.

### Ownership map — who owns what

> Legend: **[FW]** Framework (OSS) · **[ADAPTER]** host adapter · **[CORE]** proprietary core · **[PRODUCT]** composition root · **[UI]** `middag-io/ui`.

- **[FW] Framework (OSS):** auth (`#[Auth]`, agnostic, no `symfony/security`) · CSRF · CORS (`CorsMiddleware`) · Inertia (version-skew, props) · logging (`RotatingStreamHandler`, secret redaction default-on) · errors (`mapThrowable` + status-mapped `MiddagException`, opt-in `FatalErrorHandler`, debug renderer default-off) · command bus (+ `InMemoryTransport`, standalone `DoctrineTransportFactory`, `CommandWorker`, `StandaloneRuntime`) · API surface (`#[Route]`, `AbstractFormRequest`/`#[ValidatedDto]`, null-safe `toArray`) · schema (`SchemaBuilder`, forward-only `MigrationRunner`, `transaction`) · infra ports with OSS defaults (`Clock`, `Filesystem`/`LocalFilesystem`, `Mailer`/`NullMailer`, `Session`, `EnvConfigResolver`, `Translator`/`FallbackTranslator`, PSR-16 cache, `FlashBag`) · `#[TrustedOutput]`.
- **[ADAPTER] Adapter:** host-capability auth · input sanitisation (e.g. undoing WP's magic-quotes slashing) · assets/url/i18n catalog/native REST · host cache pool · log base path · host error translation · native filesystem/mailer · host schema (xmldb/dbDelta) + table prefix · uninstall/roles.
- **[CORE] Core (proprietary):** governed event delivery · async jobs · EAV query engine · multi-tenancy — the governed domain infrastructure built on top of this OSS, opt-in; the framework never imports it.
- **[PRODUCT] Product (composition root):** per-route rate limiting · single-run lock (`symfony/lock`) · CORS wiring · slugifier · vault/secrets · Redis driver · seeders · E2E · timezone policy · settings memoisation.
- **[UI] `middag-io/ui`:** `FormRendererInterface` / field contracts (rendered to the wire by the framework).

### Service discovery and HTTP attribute composition

**One OSS service-discovery engine, plus a bridge contract.** The framework ships `ServiceProvider` (static, PascalCase suffix conventions) — the default wired by `ContainerFactory::build()` for standalone/framework boots — and publishes the `ServiceLoaderInterface` contract for host-integrated engines. The richer instance engine that actually backs adapters (snake_case conventions, cache + self-pruning + DI tagging, plugin discovery hook, boot-failure policy) is an adapter/core concern living downstream (for example core's `ServiceLoader`, which Moodle's `MoodleServiceLoader` subclasses) — never in the OSS framework. The same split applies to *module* and *facade* discovery: the OSS keeps only the `ServiceLoaderInterface` / `ModuleLoaderInterface` / `FacadeLoaderInterface` contracts, not the host implementations.

**Route discovery is opt-in.** `RouteLoader` (`@api`) reads `#[Route]` attributes into a `RouteCollection`: `loadRoutes()` for one controller, `discoverRoutes()` for every controller with a route under some directories. The `HttpKernel` itself only receives a pre-built collection, so the host calls the loader (or registers routes by hand) before it builds the kernel. Compiled-route caching is not shipped: discovery runs on every request.

**`#[Auth]` overrides, `#[Middleware]` stacks.** Both attributes read the method then the class, but with opposite merge rules: `#[Auth]` is *override* (a method-level attribute replaces the class-level one — first non-empty wins), while `#[Middleware]` is *stacking* (class-level and method-level accumulate, class outermost, method innermost, each in declaration order). Effective request order: route match → auth flags (+ `applyPlatformAuth()`) → OSS login gate → `preHandle()` → parameter resolution → [registrar middleware → class middleware → method middleware → action]. Full detail: [Routing & Auth Attributes](../reference/attribute-routing-and-auth-model).

**Request validation has two styles, one resolver chain.** A controller validates input either by type-hinting an `AbstractFormRequest` subclass (declarative `rules()` returning a `field => Symfony Constraint` map, validated as an `Assert\Collection` over the input array) or by marking a parameter `#[ValidatedDto]` (a plain class whose properties carry `#[Assert\*]`; `ValidatedDtoResolver` reads the input via the shared `RequestPayload`, hydrates it into the typed object — snake_case input to camelCase properties, scalar coercion — then validates the object). Both throw `MiddagValidationException` (HTTP 422) before the action runs, and both share one error-map shape. The DTO stays a plain, reusable class with no framework base class: the same properties can also carry `#[Field]` (form schema), so one DTO can be the single source of truth for both shape and validation. Reach for the array style for dynamic/loosely-shaped input; reach for the DTO for a typed contract.

## See also

- [Module Layout Convention](../reference/module-layout-convention) — the 3-tier rule for where a new file lives inside any OSS lib's `src/`.
- [Bridge Contracts](../reference/bridge-contracts) — the full table of contracts a host adapter implements.
- [Active Record ↔ Eloquent Compatibility](../reference/active-record-eloquent-compatibility) — the persistence layer's public API surface.
- [Pre-PR Boundary Checklist](../how-to/pre-pr-boundary-checklist) — what to verify before opening a PR against any OSS lib in this ecosystem.
