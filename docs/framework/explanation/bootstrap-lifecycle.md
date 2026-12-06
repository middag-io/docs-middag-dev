---
title: 'Bootstrap Lifecycle & Layer Responsibilities'
---

# Bootstrap Lifecycle & Layer Responsibilities

How the MIDDAG kernel boots a product — from container registration through module boot — and how responsibility for each part of that sequence splits across the adapter, core, and product layers. See [Bootstrap — Built-in Features & Adapter Contracts](../reference/bootstrap-contracts) for the concrete feature and contract lookup tables this page assumes, and [FW-012](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-012-kernel-boot-lifecycle.md) for the decision this lifecycle enforces.

## The boot sequence

`ContainerFactory::build($bootstrap, $synthetics, $projectRoot, $namespace)` runs, in order, before the compile:

1. Synthetic placeholders for the container and whichever synthetics the caller passed in.
2. `ServiceDiscovery::register()`: every class under the source directory becomes an autowired, private service. It runs only when `$projectRoot` is not null.
3. `$bootstrap->configure($builder)`: the **adapter** registers the host's own services. A definition made here replaces a discovered one with the same id.
4. `FrameworkDefaults::register()`: the guarded default bindings. A binding the host or the product already made wins.
5. `KernelPasses::register()`: the framework's compiler passes and Symfony's event dispatcher.

Then `compile()` freezes the dependency graph, and after it the synthetic instances are set (for example the host's own database handle) and the compiled container is wired into the facade layer. With a cache directory the compiled container is dumped, and a later boot loads the dumped class without compiling. The full account is in [Kernel Boot Lifecycle](../reference/kernel-boot-lifecycle).

`bootModules($modules)` is a distinct, later step: it runs each module's `register()` and `boot()` under whichever `BootFailurePolicyInterface` was configured.

**The frozen-container invariant.** Once `compile()` has run, no code may add a definition or trigger new autowiring: the graph is frozen. The one operation still allowed post-compile is `set()` on a *synthetic*, a placeholder declared before the compile. Calling `addSynthetic()` after `build()` has completed throws `MiddagLifecycleViolationException`, so this boundary fails hard instead of silently doing nothing.

## Host context: a slot outside the container, not a synthetic

The host's bootstrap calls `HostContext::set()` once. Two things are worth making explicit:

- `HostContext` is only the **slot** where the bootstrap stores its `HostComponentContextInterface`; `get()` returns what it stored, or `null` when nothing was stored. No library reads the slot: the neutral bridge between the adapters is `HostComponentContextInterface` itself, which adapters receive by injection. The slot only keeps the value for host code that has no container at hand. It is one global slot per process, so when several host components share a process (several WordPress plugins in one request) the last write wins, and each component injects its own context instead of reading the slot.
- `HostComponentContextInterface::componentName()` and `ComponentNameResolverInterface::nativeComponent()` both surface the same underlying value — the identifier of the host component that owns the boot cycle (a Moodle frankenstyle like `local_example`, or a WordPress plugin slug) — but for different consumers. `nativeComponent()` exists purely so `BootRethrowFailurePolicy` can classify a failing class as native vs. third-party during fatal-boot isolation. `componentName()` exposes that same identity as one field of a broader neutral runtime-context descriptor (alongside `assetVersion()` and `basePath()`) that adapter helpers read through `HostContext`. The two contracts overlap only on the identifier value — they are resolved and registered independently because they serve different seams.

## Wiring a product's bootstrap

The **product** — the composition root, e.g. `local_middag` — is what chooses which bootstrap to use, in code rather than config, because it is the one piece that knows which host it runs on:

```php
// The product's AppBootstrap (illustrative)
$bootstrap = new MoodleBootstrap(...);              // the target host's adapter
$gate = new MoodleMaintenanceGate();                 // the adapter's MaintenanceGateInterface

if ($gate->isUnderMaintenance()) {
    return;                                          // host upgrading → MIDDAG does not boot
}

$factory = new ContainerFactory(
    logger: $logger,
    failurePolicy: new BootIsolateFailurePolicy($logger),   // prod: do not take the host down
);
(new FatalErrorHandler($logger, $profile, debug: false))->register();  // no white screen
$shutdown = new ShutdownCleanup($logger);
$shutdown->register();

$container = $factory->build($bootstrap, $synthetics, $bootstrap->getProjectRoot());
$factory->bootModules($modules);
```

Two things vary outside this shape:

- **Standalone** (no host at all): `StandaloneApp::create()` composes the whole boot sequence, the HTTP kernel, the console and the worker (`messenger:consume`) for you; see [Standalone Runtime](../reference/standalone-runtime) and the [tutorial](../tutorials/getting-started).
- **Where the adapter triggers this inside the host** differs by platform — a Moodle callback / `setup`, a WordPress `plugins_loaded` / `init` hook — and is the adapter's own responsibility.

## Layer responsibilities

- **Adapter:** implements the bridge contracts (see the reference doc linked above); binds `BootIsolateFailurePolicy`; registers `FatalErrorHandler` / `ShutdownCleanup`; decides where in the host it injects itself.
- **Core:** subclasses `ServiceProvider` and modules for cross-cutting concerns (signal, job, EAV, multi-tenant); binds a governed boot policy; never imports an adapter.
- **Product:** owns the `AppBootstrap` shown above — wires framework + core + adapter together, marks heavy services `#[Lazy]`, and registers `addCleanup()` for every resource it opens.

## Known limitations

- **Multi-plugin collision.** PHP does not isolate classes per plugin, so two host plugins built on these libraries, at different versions, installed on the same host will collide. The real mitigation lives at the product's build step — PHP-Scoper or Mozart prefixing the `Middag\` namespace — not in this framework. The framework keeps most state per instance, but some process-wide statics remain by design (facades, `HostContext`, the Inertia shared props; see [Architecture](./architecture)), and it does not solve the double-autoload problem itself. Whichever guide a team follows when installing two such host plugins side by side on one host needs to spell this out.
- **No global recovery around `compile()`.** `ContainerFactory::build()` has no try/catch wrapping `compile()` itself. The `FatalErrorHandler` shutdown handler covers the boot fatal, but there is no per-service, granular recovery at compile time if a single definition is broken.
