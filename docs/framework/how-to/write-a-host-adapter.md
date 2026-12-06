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

The framework ships abstract PHPUnit test cases in a `Conformance` sub-namespace of each concern: session storage, CSRF verifier, mail transport, HTTP decorator, cache adapter, translator, connection and dialect, config, filesystem, bootstrap and more. For each piece, add one `final` subclass in the adapter's own test suite and supply the factories the case declares. The clauses are `final`, so a subclass cannot weaken them. Cut an adapter release only when they pass.
The kit classes:

| Port | Kit class (under `Middag\Framework`) |
|---|---|
| Session storage | `Http\Session\Conformance\HostSessionStorageConformanceTestCase` |
| CSRF token verifier | `Http\Security\Conformance\CsrfTokenVerifierConformanceTestCase` |
| Authenticator and capability checker | `Http\Security\Conformance\AccessConformanceTestCase`, with `AccessInvariantConformanceTestCase` and `UnknownCapabilityDeniesConformanceTestCase` |
| Mail transport | `Mail\Conformance\MailTransportConformanceTestCase` |
| HTTP client decorator | `Http\Client\Conformance\HttpClientDecoratorConformanceTestCase` |
| Cache adapter | `Cache\Conformance\CacheAdapterConformanceTestCase` |
| Translator | `Translation\Conformance\TranslatorConformanceTestCase` |
| Response emitter | `Http\Conformance\ResponseEmitterConformanceTestCase` |
| Connection and SQL dialect | `Database\Conformance\ConnectionDialectConformanceTestCase` |
| Config, maintenance gate, hookfile loader, host component context, bootstrap | `Kernel\Conformance\*ConformanceTestCase` |
| Filesystem | `Filesystem\Conformance\FilesystemConformanceTestCase` |
| Version tracker | `Database\Conformance\VersionTrackerConformanceTestCase` |
| User context, host receiver, host task failure | `Bus\Conformance\*ConformanceTestCase` |
| Router surface | `Http\Routing\Conformance\RouterSignatureConformanceTestCase` |

Rules that hold for every kit class: it is `abstract`, its clauses are `final public` methods marked `#[Test]`, and you supply only `abstract protected function create...()` factories and a few `supports...(): bool` methods that the class docblock lists. A capability method chooses between two assertions and never skips a clause. A clause uses a unique random key, id or path per run, and never relies on an empty host store. A MINOR of the framework adds new kit classes but never a clause or a factory to an existing one; that ships in a MAJOR. The kit ships in the package itself, so add `phpunit/phpunit` to your own `require-dev`.

The response emitter kit starts a child `php -S` process, because `header()` and `flush()` are ignored on the command line: you supply `hostBootstrapFile()` and `emitterExpression()`.

The framework runs every kit class against its own defaults, and against a deliberately wrong host that it must reject: a kit that passes everything would prove nothing.


## Port classes

[`API-STABILITY.md`](https://github.com/middag-io/middag-php-framework/blob/main/API-STABILITY.md#ports) holds the port matrix: every contract, its class (A to E), its promise and the default the standalone composition binds.

| Class | What it means for an adapter |
|---|---|
| A | Common port. Implement it; the standalone default and every adapter implement the same contract. A conformance test is required. |
| B | A host-side port that no standalone default can cover (a host event bridge, a condition compiler, a host session storage). Implement it when the host has the concept. |
| B1, E | `@experimental`: public and documented, but the shape waits on a second implementation and may change in a MINOR. Do not build a product on one. |
| C | A service the standalone provides. The host already solves the matter: override it, or keep the default. |
| D | A concept both hosts have and the framework has no port for (the router, host CSRF attributes, settings screens). Keep your own, labelled host-specific. |

Bind your implementations in `BootstrapInterface::configure()`. The framework registers its own defaults after it, and every default is guarded: an id you already defined wins.

## Services are private by default

Every service the framework registers is private. A host reads a service by id (`$container->get()`) only when it is a host entry, and one compiler pass, `HostVisibilityPass`, is the only place that makes one public: a definition tagged `middag.host_entry`, an id listed in the pass constructor (for an alias, since aliases carry no tags), or a facade accessor. To read one of your own services by id, tag its definition `middag.host_entry`; never call `setPublic(true)` yourself. The worker factory (`middag.worker_factory`) is a host entry, so a host cron or CLI script reads it by id.

## Host hooks in the HTTP layer

**Requests without a host session.** Bind your `HostSessionStorage` id in the parameter `middag.session.host_storage`. With it, `hostSessionActive()` gates the session listeners: when it returns `false` (a web service call, a CLI), no session is attached to the request, the flash is neither read nor consumed, and nothing starts or saves a session.

**Stateless CSRF hook.** A host CSRF verifier extends `AbstractCsrfTokenVerifier`. A request with no host session open (a web service token, an application password) is offered to your hook:

```php
protected function statelessRequestIsValid(Request $request, string $tokenId): ?bool;
```

Return `true` to accept, `false` to refuse, or `null` when it is not a stateless request of your host and the token decides. The hook runs only after the safe-method and origin checks, and the decision of when to consult it is private, so a host cannot widen it.

**Host login policy.** Bind `HostLoginPolicyInterface` when your host can require a login on a route the framework sees as public, or keeps the page to return to after login in its own store. `loginRequired(Request $request): bool` is read on every request; `rememberTarget(Request $request, string $localTarget): void` is called instead of the framework's own target path, and only when that path would have saved the target. Without a bound policy nothing changes.

## The router

The framework has no router interface. Each adapter keeps its own `RouterInterface`, `@api` of that adapter. The part every router shares is fixed by `RouterSignatureConformanceTestCase`: `register(string $name, string $path, string $controller, string $method, array $requirements = [], array $methods = []): void`, `generateUrl()` and `getRoutes(): RouteCollection`. An empty `$methods` list means any method. Generation never returns an empty string: an unknown route throws `RouteNotFoundException`.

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

Build one immutable `InertiaConfiguration` (bundle path or version, URL generator, HTML bootstrap, mount id) in the product's bootstrap, and register the framework's `InertiaRequestListener` with it. Both closures receive the current request as their last argument; none receives the container. The listener is the only writer of the process-wide Inertia state. It runs on `kernel.request` for the main request, resets that state and writes the configuration. The framework's flash and CSRF listeners then share the flash messages, the errors and `csrfToken`.

Shared props (the signed-in user, the locale) are not part of the configuration. Each is a private service that implements `SharedPropsProviderInterface::provide(Request $request): array`, autoconfigured with the tag `middag.inertia.shared_props`. The listener calls the providers once on the main request, in the order of the tag's `priority`; a value that costs anything is returned as a `Closure`, and two providers of the same key throw a `LogicException`. The keys `flash`, `errors` and `csrfToken` belong to the framework's listeners. See [Inertia Protocol](../reference/inertia-protocol).

## Session bag keys

The host session is one per user, and products share it. Build the attribute and flash bags with keys derived from the product's component name, so one product never reads or consumes another's flash messages, validation errors or intended URL. The host's own token (the Moodle sesskey, the WordPress nonce) stays site-wide.

## Messenger middleware extension point

An adapter adds a Messenger middleware by defining a `messenger.middleware.<id>` service and inserting `['id' => '<id>']` into the `messenger.bus.default.middleware` parameter, before the container compiler reads it. The middleware joins the default stack between `failed_message_processing_middleware` and `send_message`. See [Dispatch, Handlers & Scheduling](../reference/command-bus) and [FW-008](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-008-command-bus-async-job-model.md).
