---
title: 'Moodle Adapter — Routing Bridge & Component Maturity'
---

# Routing Bridge Component Maturity

Reference for the Moodle adapter's (`middag-io/moodle`, [middag-php-moodle](https://github.com/middag-io/middag-php-moodle)) routing: which pieces are the framework's own router adapted to Moodle, which are the bridge to Moodle's native router, and the code-verified maturity of each. Verified against `middag-php-moodle` `v2.0.0-rc.23` on 2026-12-15.

## The model

The framework's router is the **primary** router for every controller, on every Moodle version. Moodle ships its own router (Slim 4 and FastRoute, entry point `/r.php`, classes under `core\router`), already present in Moodle 5.0 builds. The adapter gates its bridge to that router at Moodle 5.1; on 5.1+ the native router can optionally receive thin proxy routes that forward to the same framework kernel, so both paths converge on one dispatch.

- Discovery is by namespace convention: Moodle scans the **consumer plugin's** `route\api\*` and `route\controller\*` namespaces (files under `classes/route/api/`). The proxies live there, not in this package.
- Availability is version-gated: `RouterBridgeSupport::isAvailable()` is `false` below 5.1 (routing only through the consumer's own entry points) and `true` on 5.1+ when `core\router\route_loader_interface` exists.
- What does not change: the consumer's entry points (`index.php`, `ajax.php`, and any webhook endpoint) stay primary; existing controllers need no change; the framework container keeps resolving controllers; Moodle's own middleware pipeline is fixed and outside this decision.
- An extension that specifically needs Moodle's middleware (CORS, `wstoken`), visibility only in the Mobile App, or a place in Moodle's native OpenAPI spec may write a Moodle-native route itself, outside the framework kernel, and reach framework services through the [DI bridge](./di-bridge-mechanics).

On 5.1+, the consumer's OpenAPI spec is reachable through Moodle's native Swagger UI (`getOpenapiJsonUrl()`, `getOpenapiYamlUrl()`).

## Component maturity at a glance

| Component | File(s) | Status | Notes |
|---|---|---|---|
| Framework's own router | `src/Http/Routing/MoodleRouter.php`, `src/Http/Routing/RouteLoader.php` | **Coded, always active** | Not part of the native-router bridge at all — this is the framework's primary routing mechanism, adapted to the Moodle host. Active regardless of Moodle version. |
| `RouterBridgeSupport::isAvailable()` | `src/Support/RouterBridgeSupport.php` | **Coded, active** | Checks `VersionSupport::supports('moodle_router', FEATURE_MATRIX)` (gated `since => '5.1'`) plus `VersionSupport::symbolExists('core\router\route_loader_interface')`. |
| `RouterBridgeSupport::register()` | same | **Coded, active (correct no-op)** | Moodle 5.1+ auto-discovers routes from the *consumer plugin's* `route\api\*`/`route\controller\*` namespaces — there is nothing for this OSS adapter to register programmatically. This is accurate behavior, not an unfinished implementation. |
| `RouterBridgeSupport::getOpenapiJsonUrl()` / `getOpenapiYamlUrl()` | same | **Coded, active** | Take the plugin component (`local_example`) and build `$CFG->wwwroot` + `/<plugin dir>/index.php/api/openapi.json` (or `.yaml`). No availability guard inside these methods themselves — the caller is expected to check `isAvailable()` first. |
| `RouterBridgeSupport::proxyRequest()` | same | **Coded, active, `@api`** | Forwards the full request; see "`proxyRequest()` behaviour" below. |

## `MoodleRouter` / `RouteLoader` — the framework's own router

Independent of the native-router bridge and never a stub:

- `MoodleRouter` (`Middag\Moodle\Http\Routing\MoodleRouter`, implements `Middag\Moodle\Http\Contract\RouterInterface`) is a Symfony Routing–based router and is `@internal`: the kernel builds one per product and hands it out as `RouterInterface`, which extends Symfony's `UrlGeneratorInterface`. It holds a `RouteCollection`, owns one `RequestContext` built from `$CFG->wwwroot` (never from the `Host` header), adds no default route, no `/404` route and no global requirement, and generates URLs through `PluginAwareUrlGenerator`; `generateUrl()` throws Symfony's routing exception for an unknown route.
- Its base URL is the product's entry script (`/local/example/index.php`), which the entry passes to `Kernel::handle($baseUrl)`, so the adapter never hardcodes a product.
- `RouteLoader` decorates the framework's loader, which reads `#[Route]` through Symfony's attribute loader, so every argument of the attribute works as in Symfony; a route that declares no `methods` answers any method, as in Symfony. It also detects external-plugin controllers by namespace and injects `_plugin_base` (`ajax.php` for `AbstractApiController` subclasses, `index.php` otherwise) so `PluginAwareUrlGenerator` produces correct cross-plugin URLs.

Confusing this pair with the Moodle-native-router bridge (because of the `MoodleRouter` name) is a common misreading — they are unrelated mechanisms.

## `proxyRequest()` behaviour

`RouterBridgeSupport` is `@api`: a consumer calls it from its route proxy classes under `classes/route/api/`, directly or through `Support\Moodle::routerBridge()`.

`proxyRequest(string $kernel, object $request, object $response, string $path = ''): ResponseInterface` forwards the PSR-7 request Moodle's router passes to the route to the product kernel class `$kernel` (`Kernel::handleRequest()`), the same controllers, authorization and middleware as a request to the plugin's own entry point.

- **What is forwarded:** the whole request: method, query string, headers, cookies, parsed and raw body, uploaded files, attributes, protocol version and server params. An attribute whose name starts with `_` is reserved by the kernel and is not forwarded.
- **What changes:** the URI path becomes `/api/{path}`, still encoded, so the framework router decodes it once. `SCRIPT_NAME` and `SCRIPT_FILENAME` are emptied, `PHP_SELF` is set to the forwarded path and `ORIG_SCRIPT_NAME` is removed, so no base path is derived from `r.php`.
- **What it repairs:** Moodle's router changes the request first. The proxy rebuilds the query params from the raw URI query string and re-parses a form body Moodle emptied.
- **No streaming:** the response is converted with the PSR-7 bridge, so a `StreamedResponse` is buffered and a `BinaryFileResponse` is read from the file. Serve a download or a stream from the plugin's own entry.
- **The response:** status and reason phrase, every header value (a header the kernel sets replaces the host header of the same name; other host headers stay) and the body stream are copied onto the response Moodle supplied. A failure of the bridge gives the framework's error envelope with status 500 and no detail; the detail goes to the plugin's error log, never to the client.

Limits on `r.php` that the proxy cannot lift:

- Moodle core intercepts `Authorization: Bearer` on `r.php`, so the header never reaches the kernel. Token clients call the plugin's own endpoint (`<plugin>/index.php/api/...`).
- Moodle adds `Access-Control-Allow-Origin: *` itself and the native route declares no `OPTIONS` method, so a CORS preflight never reaches the kernel and its CORS rules do not apply. Cross-origin clients that need them call the plugin's own endpoint.

`tests/Support/RouterBridgeSupportCoverageTest.php` covers the forwarding.

## Version-guard cross-reference

Ties to the native-router row of the [version gates](./api-coverage-inventory#version-gates-in-the-code): `VersionSupport::supports('moodle_router', ['since' => '5.1'])` and `VersionSupport::symbolExists('core\router\route_loader_interface')`, via `RouterBridgeSupport::isAvailable()`. That guard governs `RouterBridgeSupport`; it does not gate the framework's own router (`MoodleRouter`/`RouteLoader`), which has no Moodle-version dependency of its own.

## Enforcement state

| Clause                                                                       | Verification                                                                 | State       |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ----------- |
| The framework router (`MoodleRouter`, `RouteLoader`) stays primary           | This page                                                                    | **coded**   |
| `RouterBridgeSupport` works on Moodle 5.1+                                   | `tests/Support/RouterBridgeSupportCoverageTest.php` | **coded**   |
| Availability gated below 5.1                                                 | `RouterBridgeSupport::isAvailable()`                                         | **coded**   |

---

Decision record: MDL-017 in [`middag-php-moodle/docs/decisions`](https://github.com/middag-io/middag-php-moodle/tree/main/docs/decisions).
