---
title: 'Writing a Host Adapter'
---

# Writing a Host Adapter

How to connect a new host to `middag-io/framework`. A host enters only through an adapter package that implements framework ports ([FW-015](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-015-hosts-are-adapters-of-framework-ports.md)). The framework never names a host namespace and never calls a host function. The Moodle and WordPress adapters are the worked examples: [Moodle](../reference/adapters/moodle/) and [WordPress](../reference/adapters/wordpress/).

## What an adapter implements

1. **The ports the host owns.** Each port class, and what it promises, is in [Adapter Port Catalog](../reference/bridge-contracts) and in [FW-024](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-024-ports-stability-and-conformance-kit.md). Where a Symfony contract is the port, the adapter writes only the transport, translator, cache adapter, HTTP decorator or session storage.
2. **`BootstrapInterface`.** It registers the host's services on the `ContainerBuilder` and names the platform. The framework passes are added after it ([Bootstrap Lifecycle](../explanation/bootstrap-lifecycle)).
3. **Component identity.** A `HostComponentContextInterface` built from the product and injected through the container. The adapter never reads the process-wide `HostContext` slot, which serves the standalone runtime only.
4. **A host event bridge.** See [Events × Hooks × Host Bridge](../reference/events-hooks-host-bridge).

Adapters supply implementations, not product wiring, and an adapter never imports proprietary code.

## Prove the ports with the conformance kit

The framework ships abstract PHPUnit test cases in a `Conformance` sub-namespace of each concern: session storage, CSRF verifier, mail transport, HTTP decorator, cache adapter, translator, connection and dialect, config, filesystem, bootstrap and more. For each piece, add one `final` subclass in the adapter's own test suite and supply the factories the case declares. The clauses are `final`, so a subclass cannot weaken them. Cut an adapter release only when they pass. PHPUnit is a `suggest` of the framework, so a production install does not need it.

## One kernel per product

Every product boots its own kernel, on every host. The adapter ships a base kernel, and each product declares one class over it:

```php
final class Kernel extends <AdapterKernel>
{
}
```

The base kernel keeps its instance per `static::class` and reaches it with `static::`, never `self::`, so a static entry point never resolves another product's kernel. Called on the adapter's base class itself, an entry point throws a `LogicException` that names the product kernel class to call. A product also declares its own facade base with `facadeSlot()`, a `ProductHookFacade`, and a `ProductModel` that uses `OwnsModelSlot` ([FW-016](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-016-statics-as-a-bounded-exception.md)).

## Serving product, main request and sub-request

The adapter decides which product serves the request from what the host received, never from the order in which kernels boot. On Moodle that is the product that owns the running entry script. On WordPress it is the product that registered the handler the host is dispatching. Until that is known, every handling is a sub-request.

- The serving product's host entry runs as `HttpKernelInterface::MAIN_REQUEST`.
- Every other `handle()` or `handleRequest()` in the request, of any product, passes `SUB_REQUEST`.
- Writers of process-wide state, such as Inertia, flash sharing and CSRF token sharing, act on the main request only.

## Version guard

Products on one site must run the same library versions. The base kernel calls `LibraryVersionGuard::check()` at boot, so the product writes no call of its own. The adapter supplies a `LibraryVersionNoticeInterface` that shows the result to administrators only: the Moodle Check API, or `admin_notices` on WordPress. A host composition refuses `NullLibraryVersionNotice`.

## Inertia

Build one immutable `InertiaConfiguration` (bundle path or version, URL generator, HTML bootstrap, mount id, shared props as closures) in the product's bootstrap, and register the framework's `InertiaRequestListener` with it. The listener is the only writer of the process-wide Inertia state. It runs on `kernel.request` for the main request, resets that state and writes the configuration. The framework's flash and CSRF listeners then share the flash messages, the errors and `csrfToken`. See [Inertia Protocol](../reference/inertia-protocol).

## Session bag keys

The host session is one per user, and products share it. Build the attribute and flash bags with keys derived from the product's component name, so one product never reads or consumes another's flash messages, validation errors or intended URL. The host's own token (the Moodle sesskey, the WordPress nonce) stays site-wide.

## Messenger middleware extension point

An adapter adds a Messenger middleware by defining a `messenger.middleware.<id>` service and inserting `['id' => '<id>']` into the `messenger.bus.default.middleware` parameter, before the container compiler reads it. The middleware joins the default stack between `failed_message_processing_middleware` and `send_message`. See [Dispatch, Handlers & Scheduling](../reference/command-bus) and [FW-008](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-008-command-bus-async-job-model.md).
