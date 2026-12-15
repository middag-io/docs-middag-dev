---
title: 'Bootstrap — Built-in Features & Adapter Contracts'
---

# Bootstrap — Built-in Features & Adapter Contracts

Reference for what `middag-io/framework`'s kernel already wires at boot, and the bridge contracts a host adapter (Moodle, WordPress) must implement to plug a host in. See [Bootstrap Lifecycle & Layer Responsibilities](../explanation/bootstrap-lifecycle) for how these pieces fit together during `ContainerFactory::build()`, and [FW-012](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-012-kernel-boot-lifecycle.md) for the underlying decision.

## Built-in boot-time features

| Feature | Symbol | OSS default |
|---|---|---|
| Phased, compiled DI container (PSR-11) | `ContainerFactory` | Symfony `ContainerBuilder` |
| Service auto-discovery (every class, no suffix rule) | `ServiceDiscovery::register()` (Symfony `registerClasses()`) | Scans `{projectRoot}/src`, skipping `Entity`, `Dto` and `Domain/Model` directories |
| Single-interface auto-alias to implementation | `ServiceDiscovery::register()` | On |
| Synthetics (host globals injected post-compile) | `addSynthetic()` / `setSynthetic()` | `ContainerInterface` |
| Lazy services (ghost proxy, built on first use) | Symfony's `#[Lazy]` + Symfony `LazyServiceInstantiator` | On (no-op unless `#[Lazy]` is used) |
| Fatal boot isolation | `BootFailurePolicyInterface` | `BootRethrowFailurePolicy` when none is passed to `ContainerFactory`; `BootIsolateFailurePolicy` is opt-in |
| Real fatal-error guard (shutdown) | `Http/FatalErrorHandler` | Opt-in via `register()` |
| Resource cleanup on shutdown | `Kernel/ShutdownCleanup` | Opt-in via `register()` |
| Host maintenance gate | `MaintenanceGateInterface` | `NullMaintenanceGate` (never under maintenance), bound by the standalone composition; a host adapter binds its own |
| Facades (testable static proxy) | `AbstractFacade` (`swap()`, `clearResolvedInstance()`, `clearResolvedInstances()`) | On |
| 12-factor config | `ConfigResolverInterface` | `EnvConfigResolver`, bound by the standalone composition; a host adapter binds its own |
| Logging defaults (`#[LogChannel]` resolvable) | `FrameworkDefaults::register()` | Disabled `LoggerFactory` (every channel is a `NullLogger`) until the app rebinds it |
| Form pipeline (validation + Inertia) | `FrameworkDefaults::register()` | Bound, overridable |

## Adapter bridge contracts

An adapter plugs a specific host into the kernel by implementing the framework's ports; the full port table, with the OSS default and the Moodle and WordPress implementations of each, is in [Bridge Contracts](./bridge-contracts). The ones every host bootstrap touches at boot:

| Contract | Responsibility at boot | Moodle | WordPress |
|---|---|---|---|
| `BootstrapInterface` | Register host services in `configure()`; report `platform()` and `getProjectRoot()` | `MoodleBootstrap` | `WpBootstrap` |
| `MaintenanceGateInterface` | Report the host as upgrading or in maintenance, so the product skips booting | `MoodleMaintenanceGate` | `WpMaintenanceGate` |
| `HostComponentContextInterface` | Neutral component identity (`componentName()`, `assetVersion()`, `basePath()`) | `MoodleHostContext`, injected; the bootstrap also stores it in the `HostContext` slot, which no library reads | `WpComponentContext`, injected per plugin |

The concrete classes live in `middag-php-moodle` and `middag-php-wordpress`. A standalone app supplies its own `BootstrapInterface` (and can skip the container entirely for a worker; see [Standalone Runtime](./standalone-runtime)).
