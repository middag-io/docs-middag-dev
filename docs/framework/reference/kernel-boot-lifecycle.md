---
title: 'Kernel Boot Lifecycle — Discovery, Phases & Failure Policy'
---

# Kernel Boot Lifecycle — Discovery, Phases & Failure Policy

Reference for `middag-io/framework`'s boot pipeline: a compiled Symfony container that is the only resolver, built from discovery, framework defaults and module extensions, and frozen before modules boot. Backs [FW-012](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-012-kernel-boot-lifecycle.md) and [FW-022](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-022-container-discovery-and-facades.md). The standalone target builds all of this for you ([Standalone Runtime](./standalone-runtime)); a host adapter calls `ContainerFactory` itself.

## The boot pipeline

There are two phases, split by the compile.

**Before the compile**, the only time bindings change. `ContainerFactory::build()` runs, in this order:

1. Synthetic placeholders for what the host hands in (the container itself and host objects).
2. `ServiceDiscovery::register()`, when a project root is given.
3. `BootstrapInterface::configure($container)`: the adapter or the product registers its own services. A definition made here replaces a discovered one with the same id.
4. `FrameworkDefaults::register()`. Every default is guarded, so a binding the host or the product made wins.
5. `KernelPasses::register()`: the framework's compiler passes and Symfony's event dispatcher.

Whenever a project root is given, `config/services.php` loads right after discovery, so its definitions win over discovered ones. In the standalone composition, each module's container extension is also registered and loaded, and its `build()` adds compiler passes.

**The compile.** The container compiles at most once per boot. Circular dependencies are rejected by Symfony's own compile. Refactor a cycle rather than hiding it behind a `#[Lazy]` proxy.

**After the compile**, the container is frozen:

1. The synthetic services are set.
2. Each facade slot bound to this kernel receives the container.
3. Each module's `register()` and `boot()` run. A module can resolve services while it boots but cannot add bindings.
4. A policy the consumer supplies decides what happens when a module fails to boot.

| Phase | May | May not |
| --- | --- | --- |
| Before the compile | Declare services, add compiler passes, replace a definition | Resolve services from the container |
| After the compile | Resolve services, register hooks, use another module's services | Declare or modify a binding: the graph is frozen |

The code guard is the freeze itself: `ContainerFactory::addSynthetic()` after `build()` throws `MiddagLifecycleViolationException`, and Symfony rejects a change to a frozen builder. The rule that `register()` must not resolve and `boot()` must not bind is a discipline for module authors.

## The dumped container

`new ContainerFactory(cacheDirectory: $dir, debug: $debug)` dumps the compiled container with `PhpDumper` into a `ConfigCache` whose file name carries the environment and the debug flag. A later boot loads the dumped class without compiling or calling `configure()`. With debug on, resources are tracked and a changed source refreshes the dump; with debug off, the dump is trusted until the directory is cleared. Without a cache directory the container compiles on every boot.

A host with a writable cache directory (Moodle's `localcachedir`, WordPress uploads) passes it to the factory. Do not call builder-only methods on the returned container: with a cache directory it is the dumped class.

## Service discovery

`ServiceDiscovery::register($builder, $projectRoot, $namespace, $exclude, $sourceDirectory = 'src')` registers every class under the source directory through Symfony's `FileLoader::registerClasses()`, autowired and autoconfigured, as private services.

- The namespace is the PSR-4 prefix of the directory. When it is null, `build()` reads it from the `autoload.psr-4` entry of `composer.json` that maps the directory, and fails with a `LogicException` that says how to pass it.
- `$sourceDirectory` is relative to the project root (`classes` on a Moodle plugin). An empty value, an absolute path, a stream URL or one with a `.` or `..` segment throws.
- The `exclude` globs are relative to the source directory. The default skips `Entity`, `Dto` and `Domain/Model` directories at any depth.
- Symfony's `#[Exclude]`, `#[When]` and `#[WhenNot]` decide per class, `#[AsAlias]`, `#[Lazy]`, `#[Autowire]` and `#[Target]` work as in Symfony, and a project interface with exactly one discovered implementation is aliased to it.
- There is no suffix rule. A class that cannot be autowired (a scalar constructor argument without a default, a private constructor) fails the compile with Symfony's message. Exclude it with `#[Exclude]` or a glob.
- Facade classes are never services: `register()` returns them for `KernelPasses::register()`.

## Services are private

Discovered services and framework defaults are private. They are reached by injection or through a service locator, never by id from outside. What is public: ids tagged `middag.host_entry`, the ids `HostVisibilityPass` lists (the HTTP kernel, the request stack, the validator, the logger, the hook locator and the hook manager), facade accessors, controllers and the synthetic services. A host that reads one of its own services by id tags it `middag.host_entry`. Apart from the synthetic services (`ContainerFactory`) and the test-only service locator (`TestServiceContainerPass`), only `HostVisibilityPass` calls `setPublic(true)`.

## Modules

[`AbstractModule`](https://github.com/middag-io/middag-php-framework/blob/main/src/Kernel/Module/AbstractModule.php) groups controllers, services, hooks, a container extension and compiler passes, like a Symfony bundle. A module declares itself with constants:

| Constant | Meaning |
| --- | --- |
| `MODULE_IDNUMBER` | The module's name. |
| `REQUIRES` | The modules that must be enabled and boot first. |
| `VERSION` | The module's version. |
| `HOOKS` | The `HookRegisterInterface` classes the module runs, once per boot. |

A module adds services through `getContainerExtension()` or `build(ContainerBuilder)`, never after the compile. Controllers come from service discovery (`#[Route]` is autoconfigured): a module has no `registerControllers()`, and nothing scans the module directory for them. A module's hooks are the registers it lists in `HOOKS`; a register that is not listed does not run, and a listed class that is not a register service fails the boot. A compiler pass that tags services for a framework pass uses a priority from 11 to 99.

`ModuleLoader` validates the list: a class that exists, is concrete and extends `AbstractModule`, no duplicate, every dependency listed and no cycle. It orders by `REQUIRES`, with ties keeping the list order. A disabled module, a module whose dependency is disabled and a class that is not listed bring no route, command, service or hook.

Governed module vocabulary, such as dependency cascades and distribution classes, lives in the products, not in the framework.

## Boot-failure policy

A module `boot()` failure is caught and handed to the bound `BootFailurePolicyInterface`:

| Implementation | Behaviour |
| --- | --- |
| `BootRethrowFailurePolicy` | Re-throws immediately: fail loud. This is the default. |
| `BootIsolateFailurePolicy` | Logs at `critical` and does not re-throw: the module is skipped and the rest of the boot continues. |

A consumer binds whichever fits its own governance, or writes its own. `FailedModuleRegistryInterface` (`register()`, `has()`, `all()`) records each failure with a plain `distribution` string and no opinion on its meaning, for a consumer to inspect after boot. A failure before the compile, in `configure()` or in discovery, is an ordinary PHP exception and goes through no policy. The standalone composition does not isolate: a module that fails to boot stops the application.

## Anti-patterns

| Anti-pattern | Why it is wrong |
| --- | --- |
| Resolving from the container before the compile | The graph is still being built, and the service may not exist yet. |
| Declaring a binding in `boot()` | The graph is frozen after the compile. Bindings belong before it. |
| `new Service()` in `boot()` instead of resolving it | It bypasses autowiring, testability and the facade wiring. |
| Reading a service by id without `middag.host_entry` | Services are private; tag the one a host must read. |
| Calling `setPublic(true)` yourself | Apart from the synthetic services and the test-only locator, only `HostVisibilityPass` makes a service public. |
| A circular dependency | Rejected at compile by design; refactor instead of reaching for a proxy. |
| Catching a module's `boot()` exception yourself | It hides a structural failure and bypasses the failed-module registry. |
| Using a module after its `boot()` failed | Its state is unknown; isolation means skip it, not keep partially using it. |
