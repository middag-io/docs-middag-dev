---
title: 'wordpress adapter — REST Controllers and Routes'
---

# Add REST controllers and routes

**Goal:** expose REST routes from your plugin under its own namespace, take typed input, protect each route with a capability, call the routes from the browser with a nonce, and accept stateless credentials.

**Prerequisites:**

- A plugin with a kernel, as built in [Getting started with the WordPress adapter](../../tutorials/wordpress/getting-started). This guide calls it **Acme Notes**, component `acme-notes`, kernel `Acme\Notes\Core\Kernel`.
- A capability map in `WpPluginOptions` with the keys this guide uses, `notes.view` and `notes.manage`, mapped to `acme_notes_view` and `acme_notes_manage` ([The capability map](../../reference/adapters/wordpress/configuration#the-capability-map)).

The adapter has two ways to declare routes. Both put the routes under `{component}/v1` and share one access model: the framework's access gate reads `#[Auth]` and `#[Csrf]`, and no controller writes a permission callback.

| Style | Controller | Registrar |
| --- | --- | --- |
| Listed | implements `RestControllerInterface` and returns `RestRoute` objects from `routes()` | `RestRouteRegistrar` |
| Attributes | carries the Symfony `#[Route]` attribute on its actions | `RestRouteAttributeRegistrar` |

## 1. List the routes of a controller

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\Api;

use Acme\Notes\Domain\NoteService;
use Middag\Framework\Http\Attribute\Auth;
use Middag\WordPress\Http\Contract\RestControllerInterface;
use Middag\WordPress\Http\Controller\AbstractWpRestController;
use Middag\WordPress\Http\Routing\RestRoute;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Response;

#[Auth(capabilities: ['notes.view'])]
final class NoteController extends AbstractWpRestController implements RestControllerInterface
{
    public function __construct(
        private readonly NoteService $notes,
    ) {}

    public function routes(): array
    {
        return [
            new RestRoute('/notes', 'GET', 'index'),
            new RestRoute('/notes/(?P<id>\d+)', 'GET', 'show'),
        ];
    }

    /** @return list<array<string, mixed>> */
    public function index(): array
    {
        return $this->notes->open();
    }

    public function show(string $id): Response
    {
        $note = $this->notes->find((int) $id);

        return $note === null
            ? new JsonResponse(['message' => 'Note not found.'], Response::HTTP_NOT_FOUND)
            : new JsonResponse($note);
    }
}
```

- A `RestRoute` takes a WordPress route pattern, one HTTP method and the name of the action. A capture `(?P<id>...)` reaches the action as the named argument `$id`, a string.
- An action returns an array, a `JsonSerializable` or a Symfony `Response`. An array becomes a JSON response.
- An action reads input from its arguments: route captures, `Symfony\Component\HttpFoundation\Request $request` for the query (`$request->query`) and headers, and `#[MapRequestPayload]` for the body ([step 3](#_3-take-typed-input)). It never calls `WP_REST_Request::get_param()`.

Discovery makes the controller a service, and a `RestControllerInterface` is tagged as a REST controller automatically.

## 2. Or declare routes with attributes

An attribute-routed controller needs no interface and no base class:

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\Api;

use Middag\Framework\Http\Attribute\Auth;
use Symfony\Component\Routing\Attribute\Route;

final class StatusController
{
    /** @return array{ok: bool} */
    #[Route('/status', methods: ['GET'])]
    #[Auth(login: false)]
    public function status(): array
    {
        return ['ok' => true];
    }

    /** @return array{note: string, pinned: bool} */
    #[Route('/notes/{id}/pin', requirements: ['id' => '\d+'], methods: ['POST'])]
    #[Auth(capabilities: ['notes.manage'])]
    public function pin(string $id): array
    {
        return ['note' => $id, 'pinned' => true];
    }
}
```

Paths use Symfony placeholders; the registrar translates `/notes/{id}` with its requirement into `/notes/(?P<id>\d+)`. Always give `methods`: a `#[Route]` without them takes every method.

Tag the controller as a REST controller in your kernel's `services()`:

```php
use Acme\Notes\Api\StatusController;
use Middag\WordPress\Runtime\WpBootstrap;

protected static function services(ContainerBuilder $builder): void
{
    $builder->getDefinition(StatusController::class)->addTag(WpBootstrap::REST_CONTROLLER_TAG);
}
```

## 3. Take typed input

Map the request body onto a DTO with `#[MapRequestPayload]`. The DTO declares its own validation:

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\Api\Dto;

use Symfony\Component\Validator\Constraints as Assert;

final readonly class StoreNoteInput
{
    public function __construct(
        #[Assert\NotBlank]
        #[Assert\Length(max: 190)]
        public string $title = '',
    ) {}
}
```

Add a route to the controller of step 1:

```php
use Acme\Notes\Api\Dto\StoreNoteInput;
use Symfony\Component\HttpKernel\Attribute\MapRequestPayload;

// in routes():
new RestRoute('/notes', 'POST', 'store'),

#[Auth(capabilities: ['notes.manage'])]
public function store(#[MapRequestPayload] StoreNoteInput $input): JsonResponse
{
    $note = $this->notes->create(sanitize_text_field($input->title));

    return new JsonResponse($note, Response::HTTP_CREATED);
}
```

A body the DTO refuses answers `422` with the framework's error envelope (`"error": "validation_failed"`). An anonymous caller gets `401` first: the gate runs before the payload is read.

## 4. Register the routes and grant the capabilities

Add the controllers on `rest_api_init` in `wire()`:

```php
use Acme\Notes\Api\NoteController;
use Acme\Notes\Api\StatusController;
use Middag\WordPress\Http\Routing\RestRouteAttributeRegistrar;
use Middag\WordPress\Http\Routing\RestRouteRegistrar;

protected function wire(): void
{
    $this->on('rest_api_init', static function (): void {
        $listed = static::get(RestRouteRegistrar::class);
        $listed->addController(NoteController::class);
        $listed->register();

        $attributes = static::get(RestRouteAttributeRegistrar::class);
        $attributes->addController(StatusController::class);
        $attributes->register();
    });
}
```

The routes now live under `/wp-json/acme-notes/v1/`.

How the gate reads `#[Auth]`:

- **Login by default.** An action with no `#[Auth]` anywhere requires login.
- **Join, never override.** The class-level and method-level declarations are joined: `store()` needs `notes.view` (class) and `notes.manage` (method).
- **Opt out in the controller's own body.** `#[Auth(login: false)]` on an action opens it, as `status()` does.
- **Name a capability.** A route that requires login and names no capability fails the container build. There is no "any logged-in user" route.

The keys are domain keys of your capability map; WordPress checks the mapped capability with `current_user_can()`, never a role. A key the map does not hold is denied at runtime with `403`, and the PHP error log gets a `warning` that names it; the build does not catch it. Declare the map in `plugin()`, and grant the capabilities on activation from the same registrar whose `declared()` list feeds the map:

```php
use Middag\WordPress\Runtime\WpPluginOptions;
use Middag\WordPress\Security\CapabilityRegistrar;
use Middag\WordPress\Security\WpCapabilityMap;

protected static function plugin(): WpPluginOptions
{
    return new WpPluginOptions(
        pluginFile: \dirname(__DIR__, 2) . '/acme-notes.php',
        componentName: 'acme-notes',
        tablePrefix: 'acme_notes_',
        capabilities: new WpCapabilityMap(
            ['notes.view' => 'acme_notes_view', 'notes.manage' => 'acme_notes_manage'],
            self::capabilities()->declared(),
        ),
    );
}

private static function capabilities(): CapabilityRegistrar
{
    return new CapabilityRegistrar([
        'administrator' => ['acme_notes_view', 'acme_notes_manage'],
        'editor' => ['acme_notes_view'],
    ]);
}

protected static function onActivate(): void
{
    self::capabilities()->register();
}

protected static function onDeactivate(): void
{
    self::capabilities()->unregister();
}
```

### Check a capability on one object

To check a WordPress meta capability on one object, list the key as object-scoped in the map (the third argument of `WpCapabilityMap`) and give the object id through a capability requirement's `instanceid` option or the `#[Auth]`'s `instanceId`. That id is fixed where it is declared: the gate never reads it from the URL, and `0` checks the capability globally. A key that is not object-scoped is checked globally, and a requirement that gives it a scope (a context other than `system`, or an instance id) is denied. For the object named in the URL, load it in the action, check `current_user_can($capability, $id)` and answer `403` yourself.

## 5. Call a route from the browser

A request that uses the WordPress login cookie carries the `wp_rest` nonce. WordPress itself treats a cookie request without a nonce as anonymous, so a protected route answers `401`, and it refuses a wrong nonce with its own `403 rest_cookie_invalid_nonce`.

```php
$this->on('admin_enqueue_scripts', static function (): void {
    wp_enqueue_script('acme-notes-admin', plugins_url('assets/admin.js', ACME_NOTES_FILE), ['wp-api-fetch'], ACME_NOTES_VERSION, true);
    wp_localize_script('acme-notes-admin', 'acmeNotes', [
        'root' => esc_url_raw(rest_url('acme-notes/v1/')),
        'nonce' => wp_create_nonce('wp_rest'),
    ]);
});
```

```js
const response = await fetch(`${acmeNotes.root}notes`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', 'X-WP-Nonce': acmeNotes.nonce },
  body: JSON.stringify({ title: 'Call the bank' }),
})
```

A script that uses the `wp-api-fetch` package sends the header without extra code. A public write that takes no cookie credential, such as a webhook, declares `#[Auth(login: false)]` and `#[Csrf(disabled: true)]` on its action.

## 6. Accept bearer tokens

A stateless caller needs no nonce; the capability still applies.

- **Application passwords** work as WordPress ships them: send `Authorization: Basic` with the user's login and application password.
- **Bearer tokens.** The adapter ships no token code. A token plugin authenticates the request through WordPress's `determine_current_user` filter. Your plugin then confirms the token to the adapter with `WpPluginOptions::$bearerTokenCheck`, a closure that returns the id of the user the token of this request authenticated, or `null`:

```php
protected static function plugin(): WpPluginOptions
{
    return new WpPluginOptions(
        pluginFile: \dirname(__DIR__, 2) . '/acme-notes.php',
        componentName: 'acme-notes',
        tablePrefix: 'acme_notes_',
        capabilities: self::capabilityMap(), // your WpCapabilityMap, as in step 4
        // AcmeTokens is your token code: the user its determine_current_user filter set, or null.
        bearerTokenCheck: static fn (): ?int => AcmeTokens::authenticatedUserId(),
    );
}
```

The adapter treats the request as stateless only when the returned id is the current user, so the token itself set the user. Without the closure, an `Authorization: Bearer` header is never stateless, and a cookie request that carries one still needs the nonce. A confirmed bearer token is accepted from any origin; an application password from a browser page of another origin is refused.

## 7. Answer cross-origin requests

CORS headers come only from the route's framework `#[Cors]` attribute, never from WordPress's default echo of any origin:

```php
use Middag\Framework\Http\Attribute\Cors;

#[Route('/status', methods: ['GET'])]
#[Auth(login: false)]
#[Cors(origins: ['https://app.example.org'])]
public function status(): array
```

A preflight to such a route is answered before the gate decides.

## Check the access of every route

`WpRouteAccessReport::rows()` lists the access of every REST, admin and front route registered when it runs. Read it with `Kernel::get(WpRouteAccessReport::class)` in a WP-CLI command of your own, after the routes are registered.

## What can go wrong

- **The plugin is inert after you add a route.** The container build failed, usually because a route requires login and names no capability. The PHP error log names the action.
- **A route answers `403` for everyone.** Its `#[Auth]` names a key the capability map does not hold. The PHP error log has a `warning` that names the key.
- **`The REST controller "..." must be a service ... tagged "middag.rest_controller"`.** An attribute-routed controller is not tagged, or a listed controller is excluded from discovery. Tag it in `services()` as in step 2.
- **The routes answer `404` with `rest_no_route`.** `wire()` did not add the controller, or the kernel did not boot. Check the `rest_api_init` callback and the `plugins_loaded` action.
- **An administrator gets `403`.** The administrator role lacks the mapped capability. Grant it in `onActivate()` and reactivate the plugin.
- **A logged-in user gets `401` from JavaScript.** The request has no `wp_rest` nonce, so WordPress dropped the cookie user. Send `X-WP-Nonce`.
- **A write answers `403 rest_cookie_invalid_nonce`.** The nonce is stale or belongs to another action. Create it with `wp_create_nonce('wp_rest')`.
- **A write answers `403 csrf_token_mismatch`.** The user was authenticated by a credential that is neither the login cookie with its nonce nor a stateless one (an SSO cookie, for example). Send the `wp_rest` nonce, or confirm the token with `bearerTokenCheck`.
- **A route answers `500` with `server_error`.** The action threw. The exception is logged through the plugin's logger, the PHP error log by default.
- **`#[Route]` declares a field WordPress cannot honour.** `host`, `schemes`, `condition`, `options`, `locale`, `format`, `stateless` and `alias` are refused at registration.

## Reference

- [Routing Surfaces](../../reference/adapters/wordpress/routing-surfaces#rest): both REST registrars, the permission callback and the dispatch.
- [Controller Bases](../../reference/adapters/wordpress/controller-bases#rest-base): `AbstractWpRestController` members.
- [Routing & Auth Attributes](../../reference/attribute-routing-and-auth-model): the framework's `#[Route]`, `#[Auth]`, `#[Csrf]` and `#[Middleware]`.
