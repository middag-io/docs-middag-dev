---
title: 'moodle adapter — Routes and Controllers'
---

# Add routes and controllers

**Goal:** serve pages and JSON routes from your plugin's entry script, declare them with attributes, protect each one with a capability, accept forms posted with the sesskey, take typed input, accept web-service tokens, and check access from code that runs outside a route.

**Prerequisites:**

- A plugin with a kernel and a composition root, as built in [Getting started with the Moodle adapter](/framework/tutorials/moodle/getting-started). This guide calls it **Acme Notes**, component `local_acmenotes`, kernel `local_acmenotes\app\Kernel`, composition root `local_acmenotes\app\Bootstrap`.
- A capability map with the keys this guide uses, `notes.view` and `notes.manage`, mapped to `local/acmenotes:view` and `local/acmenotes:manage` of `db/access.php`.

The framework's router is the plugin's router on every Moodle version. Routes are paths under the plugin's entry script: `/local/acmenotes/index.php/notes/3`. There are two controller bases:

| Base | Answers | Refusal |
| --- | --- | --- |
| `Http\Controller\AbstractController` | HTML in Moodle's page layout, redirects, Inertia pages | a visitor is redirected to Moodle's login page; `403` without the capability |
| `Http\Controller\AbstractApiController` | JSON on every request | `401` and `403` as JSON |

## 1. Write a page controller

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\http;

use local_acmenotes\domain\NoteService;
use Middag\Framework\Http\Attribute\Auth;
use Middag\Moodle\Http\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

#[Auth(capabilities: ['notes.view'])]
#[Route(name: 'acmenotes_')]
final class NoteController extends AbstractController
{
    public function __construct(
        private readonly NoteService $notes,
    ) {}

    #[Route('/', name: 'index', methods: ['GET'])]
    public function index(): Response
    {
        $title = get_string('pluginname', 'local_acmenotes');
        $this->setPageTitle($title);
        $this->setPageHeading($title);
        $this->setUrlFromRoute('acmenotes_index');

        $items = '';
        foreach ($this->notes->open() as $note) {
            $url = $this->generateUrl('acmenotes_show', ['id' => $note['id']]);
            $items .= '<li><a href="' . s($url) . '">' . s($note['title']) . '</a></li>';
        }

        return $this->render('<ul>' . $items . '</ul>');
    }

    #[Route('/notes/{id}', name: 'show', requirements: ['id' => '\d+'], methods: ['GET'])]
    public function show(string $id): Response
    {
        $note = $this->notes->find((int) $id) ?? throw $this->createNotFoundException();
        $this->setPageTitle($note['title']);
        $this->setUrlFromRoute('acmenotes_show', ['id' => $id]);

        return $this->render('<p>' . s($note['title']) . '</p>');
    }
}
```

- The class-level `#[Route(name: ...)]` prefixes every route name: `index` becomes `acmenotes_index`. A class-level path (`#[Route('/admin', name: ...)]`) prefixes every path the same way.
- Every argument of Symfony's `#[Route]` works as in Symfony. Always give `methods`: a route without them answers any method.
- `render()` wraps the content in Moodle's header and footer. It sets up `$PAGE` first: the system context unless the action set another with `setContext()` or `setCourse()`, the title, the heading and the page URL. Set the URL with `setUrlFromRoute()` or `setPageUrl()`; otherwise it is the route named `index`, and the site home when there is none.
- A route capture reaches the action as the named argument `$id`.

Add the controller to `Bootstrap::CONTROLLERS`, so the router loads its routes:

```php
public const array CONTROLLERS = [NoteController::class, NoteApiController::class];
```

Discovery makes the controller a service and injects its constructor arguments.

## 2. Pick the entry scripts

Every entry script hands the request to the same kernel and router, so each answers every route; URLs are generated under the entry of the request.

| Script | First line | Use |
| --- | --- | --- |
| `index.php` | none | pages and form posts, with the Moodle session |
| `ajax.php` | `define('AJAX_SCRIPT', true);` | JSON routes called from the browser, with the Moodle session |
| `api.php` | `define('NO_MOODLE_COOKIES', true);` | JSON routes for token clients, without a session ([step 6](#_6-accept-web-service-tokens)) |

Each script then loads `config.php` and `lib.php` and calls `\local_acmenotes\app\Kernel::handle();`. Generate a URL with `$this->generateUrl($route, $params)` in a controller, or with `Kernel::routing()->generateUrl($route, $params)` anywhere else.

## 3. Declare who may call each route

How the gate reads `#[Auth]`:

- **Login by default.** An action with no `#[Auth]` anywhere requires login. The guest user counts as not logged in.
- **Join, never override.** The class-level and method-level declarations are joined: an action with `#[Auth(capabilities: ['notes.manage'])]` in `NoteController` needs `notes.view` and `notes.manage`.
- **Opt out in the controller's own body.** `#[Auth(login: false)]` on an action opens it. It cannot also name a capability.
- **Keys, not capabilities.** The keys are domain keys of the plugin's `MoodleCapabilityMap`; the gate checks the mapped capability with `has_capability()` in the system context. A key the map does not know is denied, for administrators too, and the plugin's logger records a `warning` that names it.

```php
// In Bootstrap: domain key => Moodle capability of db/access.php.
public const array CAPABILITIES = [
    'notes.view' => 'local/acmenotes:view',
    'notes.manage' => 'local/acmenotes:manage',
];
```

The map refuses a core capability (`moodle/...`) and two keys on one capability: a key maps to a capability the plugin owns.

With `$CFG->forcelogin` on, a page opened with `#[Auth(login: false)]` asks for the login like any other page. A route of an `AbstractApiController` stays open, as Moodle's external functions declared without login do.

`#[Auth]` also takes `context` and `instanceId` for a capability checked in another context, but the id is fixed where it is declared: the gate never reads it from the URL. For the course or activity named in the URL, load it in the action and check the capability yourself.

## 4. Accept a form post

Every request that is not `GET`, `HEAD` or `OPTIONS` must carry the session's sesskey, in a `sesskey` field, in the query, or in the `X-CSRF-Token` or `X-XSRF-TOKEN` header. You declare nothing for it: the gate checks it before the action runs and refuses a missing or wrong one with `403` and the code `csrf_token_mismatch`.

```php
use Symfony\Component\HttpFoundation\Request;

// In NoteController.

#[Route('/notes/new', name: 'create', methods: ['GET'])]
#[Auth(capabilities: ['notes.manage'])]
public function create(): Response
{
    return $this->render(
        '<form method="post" action="' . s($this->generateUrl('acmenotes_store')) . '">'
        . '<input type="hidden" name="sesskey" value="' . s(sesskey()) . '">'
        . '<input type="text" name="title" required>'
        . '<button type="submit">' . s(get_string('savechanges')) . '</button>'
        . '</form>',
    );
}

#[Route('/notes', name: 'store', methods: ['POST'])]
#[Auth(capabilities: ['notes.manage'])]
public function store(Request $request): Response
{
    $this->notes->create(clean_param((string) $request->request->get('title', ''), PARAM_TEXT));
    $this->flash('success', get_string('changessaved'));

    return $this->redirectToRoute('acmenotes_index');
}
```

The flash message lives in the plugin's session until a page reads it. A browser script that posts to a route sends the sesskey in a header; the adapter also sets it in the `XSRF-TOKEN` cookie on pages that share the token, which Inertia sends back as `X-XSRF-TOKEN`.

A public write that takes no session, such as a webhook receiver, declares `#[Auth(login: false)]` and `#[Csrf(disabled: true)]` (`Middag\Framework\Http\Attribute\Csrf`) on its action.

## 5. Take typed JSON input

Map the request body onto a DTO with `#[MapRequestPayload]`. The DTO declares its own validation:

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\http\dto;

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

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\http;

use local_acmenotes\domain\NoteService;
use local_acmenotes\http\dto\StoreNoteInput;
use Middag\Framework\Http\Attribute\Auth;
use Middag\Moodle\Http\Controller\AbstractApiController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\HttpKernel\Attribute\MapRequestPayload;
use Symfony\Component\Routing\Attribute\Route;

#[Auth(capabilities: ['notes.view'])]
#[Route('/api', name: 'acmenotes_api_')]
final class NoteApiController extends AbstractApiController
{
    public function __construct(
        private readonly NoteService $notes,
    ) {}

    #[Route('/notes', name: 'index', methods: ['GET'])]
    public function index(): JsonResponse
    {
        return $this->jsonResponse(['data' => $this->notes->open()]);
    }

    #[Route('/notes', name: 'store', methods: ['POST'])]
    #[Auth(capabilities: ['notes.manage'])]
    public function store(#[MapRequestPayload] StoreNoteInput $input): JsonResponse
    {
        $id = $this->notes->create(clean_param($input->title, PARAM_TEXT));

        return $this->jsonResponse(['data' => ['id' => $id]], Response::HTTP_CREATED);
    }
}
```

Keep DTOs out of discovery: they are data, not services. Add their folder to the exclusions of `ServiceDiscovery::register()` in the composition root (`'http/dto'`). A body the DTO refuses answers `422` with the error envelope (`"error": "validation_failed"`). A caller who is not logged in gets `401` first: the gate runs before the body is read.

## 6. Accept web-service tokens

A client without a browser session authenticates with a token of a Moodle external service the plugin declares. Declare the service in `db/services.php`, then accept its tokens in the composition root, after `MoodleBootstrap::configure()`:

```php
use Middag\Moodle\Http\Security\MoodleAuthenticator;

$builder->getDefinition(MoodleAuthenticator::class)
    ->setArgument('$acceptedTokenServices', ['acmenotes_api']);
```

Serve the token routes from a cookieless entry, `api.php`:

```php
<?php

define('NO_MOODLE_COOKIES', true);

require_once __DIR__ . '/../../config.php';
require_once __DIR__ . '/lib.php';

\local_acmenotes\app\Kernel::handle();
```

The client sends the token as `Authorization: Bearer <token>` or as the `wstoken` query parameter. A token is read only on an entry without Moodle cookies, and only for a service in the list; the request is then stateless and needs no sesskey. The capabilities of `#[Auth]` still apply to the token's user.

```bash
curl -s -H 'Authorization: Bearer 0123456789abcdef' https://moodle.example.test/local/acmenotes/api.php/api/notes
```

## 7. Check access outside a route

A `lib.php` callback, a `pluginfile` function or a navigation callback runs outside the kernel, so no route protects it. Ask the gate for the access of an action instead:

```php
use local_acmenotes\http\NoteController;
use Middag\Framework\Http\Security\AccessOutcome;

if (\local_acmenotes\app\Kernel::decideForAction(NoteController::class, 'index') !== AccessOutcome::Granted) {
    return false;
}
```

The gate reads the action's `#[Auth]` and never calls it. [File Areas & Pluginfile Routing](/framework/reference/adapters/moodle/file-areas-pluginfile-routing) applies it to a file area, and [Connect to Moodle hooks, callbacks and events](/framework/how-to/moodle/hooks-and-events) to a navigation callback.

On Moodle 5.1 and later, a class under `classes/route/api/` can also forward Moodle's own router (`r.php`) to the kernel with `RouterBridgeSupport::proxyRequest()`. The plugin's entry scripts stay the primary path; see [Routing Bridge Maturity](/framework/reference/adapters/moodle/routing-bridge-maturity) for what the bridge forwards and what `r.php` keeps from the kernel.

## What can go wrong

- **The route answers `404`.** The controller is not in `Bootstrap::CONTROLLERS`, the path or method does not match, or the web server does not pass the path after the script to PHP.
- **A code change to a route has no effect.** The compiled container is trusted until the plugin version changes. Purge the caches (`php admin/cli/purge_caches.php`) or raise the version.
- **A route answers `403` for everyone.** Its `#[Auth]` names a key the capability map does not hold, or the mapped capability is not installed. The plugin's logger records the unmapped key.
- **A form post answers `403` with `csrf_token_mismatch`.** The request carries no sesskey, or a stale one. Print `sesskey()` into the form, or send it in a header.
- **A token client gets `401`.** The token belongs to a service that is not in `$acceptedTokenServices`, or the request reached `index.php`, which reads the session and ignores tokens. Call `api.php`.
- **`#[Auth(login: false)] opens the route to everyone, so it cannot also declare capabilities or requirements`.** An opt-out names a capability. Drop one of them.
- **A visitor is redirected to the login page from a page marked `#[Auth(login: false)]`.** The site has `forcelogin` on. Serve the route from an `AbstractApiController`, or turn `forcelogin` off.
- **A route answers `500`.** The action threw. With Moodle's developer debugging shown, the JSON envelope of a 5xx carries a `debug` member; otherwise the detail is in the logs.

## Reference

- [Routing Bridge Maturity](/framework/reference/adapters/moodle/routing-bridge-maturity): the framework's router on Moodle and the bridge to Moodle's router.
- [Routing & Auth Attributes](/framework/reference/attribute-routing-and-auth-model): `#[Route]`, `#[Auth]`, `#[Csrf]` and the order of the gate.
- [Reference — Moodle Adapter](/framework/reference/adapters/moodle/#public-surface): the controller bases and the security classes.
