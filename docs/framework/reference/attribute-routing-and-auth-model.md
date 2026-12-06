---
title: 'framework — Attribute Routing & Auth Model Reference'
---

# Attribute Routing & Auth Model

Reference for `middag-io/framework`'s `#[Route]` and `#[Auth]` attribute model: controller shapes, how routes load, argument resolution, the access gate (login, capability, CSRF) and what stays with the host. Backs [FW-002](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-002-attribute-routing-controller-auth-model.md), [FW-019](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-019-argument-resolution-and-input.md), [FW-020](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-020-access-and-security-invariant.md) and [FW-021](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-021-session-flash-and-csrf.md).

## Attribute usage

```php
#[Route('/items', name: 'items_index', methods: ['GET'])]
#[Auth(capabilities: ['reports.view'])]
public function index(): Response { /* ... */ }

#[Route('/ping', name: 'ping', methods: ['GET'])]
#[Auth(login: false)]
public function ping(): JsonResponse { /* ... */ }
```

`#[Route]` is Symfony's `Symfony\Component\Routing\Attribute\Route`. `#[Auth]` (`Middag\Framework\Http\Attribute\Auth`) is repeatable and may target a function (a closure). Declarations are joined and every one must be granted: login is required if any declaration requires it, and the capability requirements are the union. They come from the whole path of the action: the executed method and its prototypes, the concrete class, its ancestors and the traits of all of them. An opt-out (`login: false`) counts only in the body of the concrete class, and `#[Auth]` on an interface is refused with a `LogicException`.

`#[Auth]` is not Symfony's `#[IsGranted]`. It has no voters, no expression and no subject; it declares a capability requirement that the host's checker resolves, and a refusal is always a 401 or a 403.

## How routes load

`RouteLoader` reads `#[Route]` with Symfony's own attribute class loader, so a route is built as Symfony builds it: every argument applies (`methods`, `requirements`, `defaults`, `host`, `schemes`, `condition`, `priority`, `alias`, localized paths and `env`), a class-level `#[Route]` gives the path and name prefix, and a method parameter with a default makes its placeholder optional. Two differences are deliberate: a route with a `condition` throws when it loads, not when a request reaches it, if `symfony/expression-language` is missing, and a `env` route exists only when the loader is given that environment. The `_controller` default is the array `[class, method]`.

A routed controller must be a registered service tagged `controller.service_arguments`. Add `#[AsController]`, implement `ControllerInterface`, let service discovery find its `#[Route]`, or define it in the service configuration. The loader registers nothing and refuses any other class with a `LogicException` that names it. In the standalone composition, the routes come from the controller services discovery registered. Matching is Symfony's redirecting matcher: an unknown path is a 404, another method is a 405 with `Allow`, and a trailing-slash or scheme difference is a 301.

## Controller shapes

| Mode | Base class | Notes |
|---|---|---|
| Plain action | None, or `AbstractController` | Any class under `src/` with `#[Route]` works. `AbstractController` adds Symfony-named helpers: `redirect()`, `redirectToRoute()`, `generateUrl()` and `createNotFoundException()`, plus `flash()` and `jsonResponse()`. |
| JSON API | `AbstractApiController` | Always answers JSON, with the error helpers of the `ApiResponses` trait (`errorResponse()`, `created()`, `notFound()` and the rest). |
| Inertia SPA | `AbstractController` and `InertiaAdapter::render()` | The action returns the `InertiaResponse`; the kernel turns it into the HTTP response. See [Inertia Protocol](./inertia-protocol). |

An action may also return an array, a `JsonSerializable` or another object, and the kernel answers JSON. `null` or a scalar is a `LogicException`. On a host, the controller extends the adapter's base controller, and the host template engine is adapter-side composition.

## Argument resolution

Symfony's `ArgumentResolver` fills the action's arguments by name. The framework adds its own value resolvers, with these priorities (a higher one runs first):

| Priority | Resolver | Resolves |
|---|---|---|
| 120 | Request and session | The `Request` and the `Session` |
| 110 | Inertia entry, form, form request | A class tagged `middag.inertia_entry`, a `FormInterface`, a `FormRequestInterface` |
| 100 | Backed enum, uid, date, route scalar | A route value coerced to the declared type; a value that cannot be coerced is a 404 |
| -50 | Service | A service from the controller's argument locator |
| -100 / -150 | Default, variadic | The default, or `null` for an absent nullable argument; a variadic |
| -200 / -250 | Guards | An untagged controller, and a closure that asks for a service: an explicit error |

A DTO comes from Symfony's `#[MapRequestPayload]`, `#[MapQueryString]` and `#[MapUploadedFile]`; a failed validation is the framework's 422. `#[ValidatedDto]` no longer exists. See [Form Lifecycle & Validation](./form-lifecycle-and-validation).

## Request pipeline: order and gate behaviour

For one controller action the kernel runs, in this order:

1. The router matches the route.
2. `kernel.controller`: the access gate decides login, then capability, then CSRF. The first check that fails ends the decision, so an anonymous caller gets a 401, never a capability or a validation error.
3. The CSRF token is shared with the page.
4. Route middleware `before()`, outermost first.
5. Adapter listeners, below priority 64.
6. The controller lifecycle hands the request to the controller.
7. Argument resolution, then `#[Map*]` validation.
8. The action.
9. On the way out: route middleware `after()`, and the response listeners.

Because the gate and the middleware run first, a refused request has not parsed its body or coerced a route value. The controller and the services it injects are built before the gate decides, so a constructor must do no work with effects. A refusal is raised through `RefuseController`, so the action's arguments are never resolved. The full event map is in the [request lifecycle](https://github.com/middag-io/middag-php-framework/blob/main/docs/request-lifecycle.md).

### Route middleware

[`#[Middleware]`](https://github.com/middag-io/middag-php-framework/blob/main/src/Http/Attribute/Middleware.php) stacks while `#[Auth]` overrides: class-level and method-level entries accumulate (class outermost, method innermost), and an id named by more than one source runs once, at its outermost position. A registrar declares middleware on the route defaults under two keys, `_middleware` and `_without_middleware`, both lists of ids; `_without_middleware` is subtracted from the whole merged list, an attribute contribution included. The broader scope wraps the narrower one: route defaults, then class, then method, then the action. See [HTTP kernel, PSR-15 edge and middleware](./psr15-bridge-and-middleware).

## The access gate

Access is decided by one function, `AccessGate::decide()`, which `RouteAccessListener` calls on `kernel.controller` at priority 128. `AccessRequirementReader` is the only code that reads `#[Auth]` and `#[Csrf]`.

**With an authenticator bound, a route without `#[Auth]` requires login.** `#[Auth(login: false)]` in the body of the concrete controller declares a route public; without an authenticator a route without `#[Auth]` is public. `AccessDefault` (`RequireLogin` or `Public`) comes from the authenticator, and a pair that disagrees fails the boot. `middag:routes:access --changed` lists the routes whose access changes because an authenticator is bound, and `--strict` makes the exit status 1 when there is one.

**A declaration whose port is missing fails the boot**, naming the route, the class and the action: `#[Auth]` with no `AuthenticatorInterface`, and a capability with no `CapabilityCheckerInterface`. What the boot cannot see (a closure) is refused at runtime: a missing authenticator is a 401 for every client and never a redirect, and a missing or throwing checker is a 403.

How a refusal is answered:

| Request kind | Response |
|---|---|
| Inertia visit | `409` with `X-Inertia-Location` set to the login URL |
| Client that expects JSON | `401` with `WWW-Authenticate` (`Session` by default; the parameter `middag.auth_challenge` sets another scheme) |
| Plain browser visit | `303` to the login URL, and the requested page is saved in the session when the request carries one |
| Refused capability | `403` with the code `forbidden` |
| Refused CSRF | `403` with the code `csrf_token_mismatch` |

**CSRF is the third check of the same function.** It runs whenever an authenticator or a session is bound, so a composition with a session and no login is protected too. A safe method passes; any other method needs a valid token and a request that does not come from another origin. A route that authenticates by token opts out with `#[Csrf(disabled: true)]`, and `middag:routes:access --strict` lists each opt-out. The token is read from the `X-CSRF-Token` or `X-XSRF-TOKEN` header or the `_token` field. A valid token from another origin is refused, and an overridden method (`_method=OPTIONS` on a POST) is not safe. The refusal is never a 419.

## What stays with the host

- **Capabilities.** The framework asks `CapabilityCheckerInterface`; the host (or the app) decides what a capability token means. The standalone `SessionCapabilityChecker` grants only the system scope, from the capabilities `login()` stored.
- **Login policy.** A host binds `HostLoginPolicyInterface` when its own settings can require a login on a route the gate grants, or keeps the page to return to in its own store.
- **Platform attributes.** An adapter registers a `kernel.controller` listener below priority 64, which runs after the gate for every dispatched route, a public one included. On Moodle the sesskey and, on WordPress, the nonce sit behind the CSRF verifier port; each adapter's own reference says how.
- **Host session and token.** A host supplies its session storage and its CSRF token behind the ports of [Adapter Port Catalog](./bridge-contracts).

## Auth session primitive

`AuthenticatorInterface` is the standalone authentication primitive. It owns session state (who is logged in), not credential verification: the application verifies credentials against its own user store, then calls `login(int|string $userId, array $attributes = [])`. `check()`, `id()`, `user()`, `logout()` and `loginPath()` round out the contract, and the id is `int|string` so a host with UUIDs needs no cast. The standalone `SessionAuthenticator` rotates the session id and the CSRF token on login, and invalidates the session on logout. Binding an implementation is what makes `#[Auth]` enforce.

## `#[Auth]` capability requirements

`#[Auth]` keeps `capabilities: list<string>` as first-class, plus a `requirements: list<CapabilityRequirement>` field:

- `CapabilityReference`  — a host-neutral `{key, host}` pair identifying a capability.
- `CapabilityRequirement`  — wraps a bare string, a `CapabilityReference`, a `CapabilityDefinitionInterface` instance, or a `CapabilityDefinitionInterface` class-string, plus free-form `options` (e.g. a Moodle `contextlevel`).
- `CapabilityDefinitionInterface`  — implemented by a host/domain object that needs to describe a capability beyond a bare string key.

`Auth::__construct()` normalizes every `capabilities` and `requirements` entry through `CapabilityRequirement::listFrom()`, then re-derives the flat string list from the result, so the two surfaces never drift apart. The access gate hands the requirements to the bound `CapabilityCheckerInterface`, which is where a host decides what a capability means.

## Anti-patterns

- Calling a host's native capability check directly instead of going through `#[Auth]` and the checker port.
- Performing auth checks in a controller constructor: it runs before the gate decides.
- Requiring a CSRF token on a `GET` route: the check exists to protect mutations.
- Opting a route out of CSRF with `#[Csrf(disabled: true)]` for anything but token-authenticated calls.
- Checking a capability inside a template instead of passing a pre-computed boolean prop.
- Swallowing `MiddagAuthorizationException` instead of letting it propagate to the kernel's exception mapping.
- Registering a `kernel.controller` listener at priority 64 or above: the container refuses it.

The host-adapter contracts that resolve user, session and capability data are listed in [Bridge Contracts](./bridge-contracts).
