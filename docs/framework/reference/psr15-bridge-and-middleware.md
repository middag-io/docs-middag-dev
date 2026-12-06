---
title: 'HTTP kernel, PSR-15 edge and middleware'
---

# HTTP kernel, PSR-15 edge and middleware

The HTTP kernel is Symfony's own `HttpKernel`. There is no kernel class of the framework's own. A request passes through the `kernel.*` events, and the framework's pieces are listeners on those events. PSR-15 is an optional edge in front of the kernel, for a product that composes PSR-15 middleware. [FW-001](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-001-psr15-http-kernel-boundary.md) records the choice. The events in order, with the priority of each listener, are in the [request lifecycle](https://github.com/middag-io/middag-php-framework/blob/main/docs/request-lifecycle.md).

## Entry and exit

`HttpKernelFactory::register()` registers the kernel once, through `KernelPasses::register()`. A host enters at Symfony's `HttpKernelInterface`:

1. Build one `Request` at the entry point. This is the only place that reads the PHP globals; no class of the framework builds a request from them.
2. Call `handle($request)`.
3. Pass the response to `ResponseEmitterInterface::emit()`. `SapiResponseEmitter` calls `Response::send()`, so a `StreamedResponse` or a `BinaryFileResponse` streams.
4. Call `terminate($request, $response)`. `handle()` never does it.

In the standalone composition, `StandaloneApp::run()` does these four steps ([Standalone Runtime](./standalone-runtime)). A host adapter does them in its own entry point.

The kernel is built with `handleAllThrowables`, so a PHP `Error` in a controller is a 500 that reaches the renderer and the log. `handle()` with `$catch` set to false catches nothing, as in Symfony.

## The optional PSR-15 edge

`Psr15RequestHandler` adapts the Symfony kernel to PSR-15's `RequestHandlerInterface`. It converts the PSR-7 request in and the response out, calls `handle()` as a main request that catches, and never calls `terminate()`; that stays with the host.

A PSR-7 response cannot stream, so the edge buffers a `StreamedResponse`. Streaming code enters through the HttpFoundation entry instead. Controllers keep working with HttpFoundation `Request` and `Response`; a controller's signature is not the public handler signature of the edge.

`MiddlewareDispatcher` composes PSR-15 `MiddlewareInterface` instances around an inner handler, typically the `Psr15RequestHandler`. Each call builds its delegates from the configured queue, so handling one request does not consume the configuration for the next.

## Listeners on the kernel events

Each listener is a plain class declared with `#[AsEventListener]`, which is the single source of the event, the method and the priority. The ones a developer meets:

| Event | Listener | Role |
| --- | --- | --- |
| `kernel.request` | `CorsListener` | Answers the preflight of a route with `#[Cors]`, before authentication and before the router. |
| `kernel.request` | `RequestSessionListener`, `FlashShareListener` | Attach the one Symfony `Session` to the request and share flash messages and flashed validation errors. |
| `kernel.controller` | `RouteAccessListener` | The access gate: login, then capability, then CSRF. See [Attribute Routing & Auth Model](./attribute-routing-and-auth-model). |
| `kernel.controller` | `RouteMiddlewareListener` | The first phase of route middleware. |
| `kernel.view` | `ControllerResultListener` | An array, a `JsonSerializable` or another object returned by an action becomes JSON. `null` or a scalar is a `LogicException`, so a forgotten `return` is an error. |
| `kernel.response` | `RouteMiddlewareListener`, `InertiaResponseListener`, `CorsListener` | The second phase of route middleware, the 303 upgrade and `Vary: X-Inertia`, and the CORS response headers. |
| `kernel.exception` | `WrappedExceptionUnwrapListener`, `ValidationFailedListener`, `ExceptionRenderListener` | Unwrap a Messenger wrapper, answer a failed validation, and render the error envelope. |

`ErrorListener` is Symfony's, and writes the status and the one log line; the renderer never logs.

## Route middleware

A route can carry its own middleware chain, in two phases. [`RouteMiddlewareInterface`](https://github.com/middag-io/middag-php-framework/blob/main/src/Http/Contract/RouteMiddlewareInterface.php) has:

```php
public function before(Request $request): ?Response;
public function after(Request $request, Response $response): Response;
```

- There is no `process($request, $next)`.
- `before()` runs on `kernel.controller`, after the access gate and before the arguments are resolved, outermost first. The first `Response` refuses the request, so a refused request has not parsed its body or coerced a route value.
- `after()` runs on `kernel.response`, innermost first, on error responses too. When `before()` refuses, the outer middleware still get `after()`.
- Route middleware works on HttpFoundation types, not PSR-7, and does not run through `MiddlewareDispatcher`.

Controllers declare the chain with the repeatable [`#[Middleware]`](https://github.com/middag-io/middag-php-framework/blob/main/src/Http/Attribute/Middleware.php) attribute on the class (outermost) or the action (innermost). A registrar can also declare it in the route defaults. `RouteMiddlewareStack` merges both sources. A middleware is a service found through the locator `middag.route_middleware_locator`; a class that implements the interface is tagged for you. An id that is not a class, does not implement the interface or is not a registered service fails when the routes load, so a misdeclared chain never runs the action unprotected.

## Per-route CORS

There is no global preflight. A route called from another origin declares [`#[Cors]`](https://github.com/middag-io/middag-php-framework/blob/main/src/Http/Attribute/Cors.php), and its `headers` must list every non-simple request header the client sends. A preflight from an origin or for a method the policy does not allow gets a 204 with no CORS headers. A request without an `Origin` header is not a CORS request and gets no CORS header, even from a wildcard policy. In the standalone composition, the `cors` option supplies one global policy for routes without `#[Cors]`; it never answers a preflight.

## Extension points for an adapter

An adapter registers its own listeners and subscribers with the tags of the event dispatcher, and its own value resolvers with `controller.argument_value_resolver`. A `kernel.controller` listener at priority 64 or above is refused when the container compiles: that range belongs to the framework's gate and route middleware. A platform check, such as a CSRF opt-out or a nonce, runs below 64, after the gate accepted the request. An adapter does not reimplement the order of the gate, the middleware and the arguments.

## Framework-owned types at the public surface

Symfony, PSR and Monolog stay inside the framework. Where a consumer would otherwise import a vendor attribute, the framework publishes its own and reuses the vendor machinery behind it:

| Framework type (`@api`) | Vendor type it stands in for | Why |
| --- | --- | --- |
| [`#[LogChannel]`](https://github.com/middag-io/middag-php-framework/blob/main/src/Logging/Attribute/LogChannel.php) | Monolog bundle `#[WithMonologChannel]` | A `(module, channel)` tuple that works without the Monolog bundle. See [Logging & observability](./logging-and-observability). |

Some vendor types cross into consumer code by design: controllers work with HttpFoundation `Request` and `Response`, `#[Route]` is Symfony's routing attribute, and form and request rules accept Symfony Validator `Constraint` objects.
