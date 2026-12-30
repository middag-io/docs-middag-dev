---
title: 'wordpress adapter — Routing Surfaces'
---

# Routing Surfaces

Reference for how `middag-io/wordpress` routes requests into a plugin and decides access. Backs [WP-007](https://github.com/middag-io/middag-php-wordpress/blob/main/docs/decisions/WP-007-http-entry-and-emission.md) (HTTP entry and emission) and [WP-008](https://github.com/middag-io/middag-php-wordpress/blob/main/docs/decisions/WP-008-rest-authorization-and-public-routes.md) (REST authorization and public routes). The controller classes behind these surfaces are in [Controller Bases](./controller-bases); the plugin kernel that wires them is in [Configuration & Identity](./configuration#the-plugin-kernel).

## The three surfaces

Every surface is namespaced by the plugin's component name, so two plugins in one request never share a REST root, a menu slug or a query variable. Every surface runs the request through the plugin's framework HTTP kernel, so routing, argument resolution, `#[Middleware]` and the access gate are the framework's.

| Surface | Registrar | WordPress mechanism | Namespacing | Entry |
| --- | --- | --- | --- | --- |
| **REST** | `Http\Routing\RestRouteRegistrar` (listed routes) or `Http\Routing\RestRouteAttributeRegistrar` (`#[Route]`) | `register_rest_route()`, only through `WpRestKernel::registerRoute()` | `{component}/{version}`, default version `v1` | the route's callback, `WpRestKernel::handle()` |
| **Admin** | `Admin\AdminRouteRegistrar` with the routes of `Http\Routing\WpRouter` | `add_menu_page()` / `add_submenu_page()` | menu slug `{component}`, submenus `{component}-{suffix}` | `Kernel::handle()` on `admin_init` |
| **Front** | `Http\Routing\PublicRouteRegistrar` | rewrite rules and a query variable | query variable `{component}_route` | `Kernel::handle()` on `template_redirect` |

The adapter registers every registrar in the plugin's container; the plugin reads them with `Kernel::get()` in `wire()`. Without these hooks, no route is served:

```php
protected function wire(): void
{
    $this->on('rest_api_init', static function (): void {
        $rest = static::get(RestRouteRegistrar::class);
        $rest->addController(NoteController::class);
        $rest->register();
    });
    $this->on('init', static function (): void {
        $front = static::get(PublicRouteRegistrar::class);
        $front->addRoute('note', '/notes/{id}', NotePageController::class, 'show', ['id' => '\d+'], ['GET']);
        $front->register();
    }, 5);
    $this->on('admin_menu', static function (): void {
        static::get(WpRouter::class)->scanAnnotations(static::container(), NotesAdminController::class);
        static::get(AdminRouteRegistrar::class)->register(
            new MenuPage('Notes', 'Notes', 'notes.view', routeBase: '/notes'),
            [new SubMenuPage('reports', 'Reports', 'Reports', '/notes/reports', 'notes.report')],
        );
    });
    $this->on('admin_init', static fn () => static::handle());          // admin entry
    $this->on('template_redirect', static fn () => static::handle());   // front entry
}
```

## Access

Every surface asks the framework's access gate. The gate reads the action's `#[Auth]` and `#[Csrf]`, checks login against the user WordPress resolved, capabilities through `WpCapabilityChecker` over the plugin's `WpCapabilityMap`, and CSRF through `WpNonceVerifier`.

- **Login by default.** A route without `#[Auth]` requires login. Only `#[Auth(login: false)]` opens a route, and it counts only in the concrete controller's own body (on the action, or on the class when nothing else protects the action).
- **Declarations join.** The `#[Auth]` of the class, its ancestors, its traits and the method are joined, never overridden: login is required if any requires it, and the capabilities are the union.
- **A capability is a domain key.** `#[Auth(capabilities: ['notes.manage'])]` names a key of the plugin's capability map, which maps it to the plugin's own WordPress capability, checked with `current_user_can()`. An unmapped key is denied, with a `warning` in the plugin's log that names the key.
- **A route that requires login names a capability.** A REST route that requires login and declares no capability fails the container build; a front route like that is refused at run time with a `LogicException` from `PublicRouteRegistrar::addRoute()`. So no route is open to every logged-in user by accident.
- **Object id.** The object id of a meta capability is the requirement's `instanceid` option, else the `instanceid` of its capability definition's options, else the declaring `#[Auth]`'s `instanceId`; `0` is a global check. A key that is not listed as object-scoped in the capability map is checked globally only: a declaration that gives it an object id, or a context other than `system`, is denied.
- **CSRF** is the nonce: `wp_rest` on REST, the route's token id on pages. `#[Csrf(disabled: true)]` turns it off for an action that takes no cookie credential, such as a public webhook.

A refusal is the framework's: `401 unauthorized`, `403 forbidden` or `403 csrf_token_mismatch`. How it reaches the client depends on the request:

- A JSON client, every REST request among them, gets the framework's error envelope with that status.
- A browser request in the admin gets the error as an admin notice inside the admin chrome.
- A browser request on the front gets a minimal page in the style of `wp_die()`, except a `401`: that one is a `302` to `wp_login_url()`, whose `redirect_to` is the path and query the browser requested (a site in a subdirectory comes back to `/blog/orders/42`), never a header value.
- Every error response is `no-store`.

`Http\Routing\WpRouteAccessReport::rows()` (`Kernel::get(WpRouteAccessReport::class)`) lists the access of every admin, front and REST route registered when it runs. WP-CLI fires no `admin_menu`, so a console that lists the routes calls `scanAnnotations()` first.

## REST

Two registrars, one authorization model. Both register every route through `WpRestKernel::registerRoute()`, the only caller of `register_rest_route()`.

| Registrar | Controller | Routes |
| --- | --- | --- |
| `RestRouteRegistrar` | implements `Http\Contract\RestControllerInterface`; usually extends `AbstractWpRestController` | `routes(): list<RestRoute>`, each `new RestRoute($path, $method, $action)` with a WordPress route pattern (captures as `(?P<name>...)`) |
| `RestRouteAttributeRegistrar` | any class with the Symfony `#[Route]` attribute | `#[Route]` paths with Symfony placeholders and requirements, translated to WordPress patterns; a route without `methods` takes every method |

- Each registrar takes `addController(string $class)` and `register()`; call both on `rest_api_init`. `getNamespace()` returns `{component}/{version}`. The constructor's `$apiVersion` defaults to `v1`.
- A REST controller is a service tagged `middag.rest_controller` (`WpBootstrap::REST_CONTROLLER_TAG`). A `RestControllerInterface` gets the tag automatically; an attribute-routed controller is tagged in the kernel's `services()`. A controller without the tag is a `LogicException` at registration.
- `RestRouteAttributeRegistrar` refuses a `#[Route]` field WordPress cannot honour (`host`, `schemes`, `condition`, `options`, `locale`, `format`, `stateless`, `alias`) with a `LogicException` naming the action and the field.
- The action is a public instance method. A route that requires login and names no capability is refused at registration too.

### Permission callback

`WpRestKernel::authorize()` is the `permission_callback` of every route. It converts the request once and asks the gate:

| Outcome | Result |
| --- | --- |
| granted | `true` |
| login required | `WP_Error('unauthorized', ..., ['status' => 401])` |
| capability denied | `WP_Error('forbidden', ..., ['status' => 403])` |
| CSRF rejected | `WP_Error('csrf_token_mismatch', ..., ['status' => 403])` |

The client receives each of these refusals as `{"success": false, "error": "<code>", "message": "...", "request": "<id>"}`. An error that WordPress itself writes on a route of the plugin, such as an expired nonce or a broken JSON body, has the same fields and keeps WordPress's `code` and `data` beside them, because the scripts of WordPress read them.

It never throws: a failure while deciding is logged and answers `forbidden`. WordPress may call it again, so it has no side effect beyond logging.

- **Cookie writes need the `wp_rest` nonce**, in the `X-WP-Nonce` header or the `_wpnonce` parameter. WordPress itself drops the cookie user of a REST request that carries no nonce.
- **Stateless writes** need no nonce: an application password, or a bearer token that the plugin's `WpPluginOptions::$bearerTokenCheck` confirms, with no login cookie. The capability still applies. A browser header that names another origin is still refused for an application password; a confirmed bearer token is accepted from any origin.
- **CORS** headers come only from the route's `#[Cors]`, never from WordPress's echo of any origin. A preflight to a route with `#[Cors]` is answered before the gate decides.

### Dispatch

`WpRestKernel::handle()` hands the converted request to the plugin's framework HTTP kernel, whose access listener calls the same gate again.

- Action arguments come from the framework's argument resolver: route captures as named arguments, `Symfony\Component\HttpFoundation\Request` for the request, `#[MapRequestPayload]` and `#[MapQueryString]` for typed input, and `WP_REST_Request` for the WordPress object. An action never reads `get_param()`.
- An action returns a Symfony `Response` or a value the framework turns into one: an array or a `JsonSerializable` becomes a `JsonResponse`. The response goes back to WordPress as a `WP_REST_Response`.
- An exception becomes the framework's error envelope, `{"success": false, "error": "<code>", "message": "...", "request": "<id>"}`, with its status: `422 validation_failed` for a payload the mapper refuses, `500 server_error` for an unexpected throwable. An anonymous caller gets `401` before the payload is read, never `422`.

## Admin

`Admin\AdminRouteRegistrar` turns a wp-admin menu into one entry.

- `register(MenuPage $main, array $subPages)` adds the menu page and its submenus. `new MenuPage($pageTitle, $menuTitle, $capabilityKey, $icon = '', $position = null, $routeBase = '/')` and `new SubMenuPage($slugSuffix, $pageTitle, $menuTitle, $routeBase = '/', $capabilityKey = null)`. A capability key is a key of the plugin's map; a sub-page with a null key uses the main page's. The menu receives the mapped WordPress capability, and an unmapped key is a `LogicException`.
- `menuSlug()` and `submenuSlug($suffix)` return the slugs; `pageHookSuffixes()` returns the hook suffixes for an `admin_enqueue_scripts` guard.
- The page's routes are the routes of `WpRouter`, the collection the kernel matches. `WpRouter::scanAnnotations($container, $class)` loads a controller's `#[Route]` attributes; the controller must be a service of that container. `WpRouter` also implements Symfony's URL generator: alias `UrlGeneratorInterface` to it in `services()` to generate URLs by route name.

`Kernel::handle()` on `admin_init` runs `handleEarlyRequest()`:

- It acts only on `admin.php` with a page slug this plugin registered, never in `admin-post.php` or `admin-ajax.php`, and handles the request once. The request's path is the `route` query value, or the page's route base.
- A page owns its route base and the paths below it; the longest route base decides. A path outside the requested page's route base answers `404` before the gate.
- The gate decides once on the page's capability key joined with the action's `#[Auth]` and `#[Csrf]`.
- A safe request on a path of the page that matches no route renders the plugin's `AdminPageFallbackInterface`, bound in `services()`; without one, or for a `POST`, the entry answers `404` (or `405` when the path takes other methods).
- A `200` HTML page for a plain `GET` sends its headers on `admin_init` and its body inside the admin shell. A redirect, a download, JSON, an error or an Inertia response is emitted on `admin_init` and ends the request. The `url` of an Inertia page is the URL the browser is on, `admin.php?page=...&route=...` with its query, so the client requests the same page again; routing still matches on the route path.

## Front

`Http\Routing\PublicRouteRegistrar` serves front-end routes through the rewrite system.

- `addRoute(string $name, string $path, string $controller, string $method, array $requirements, array $methods)` takes a Symfony path, the controller and its action, the captures' requirements and the HTTP methods, never empty. Call it before `register()`, on `init`.
- `register()` adds the rewrite rules, the query variable and a `redirect_canonical` filter that keeps a matched path from a canonical redirect; it hooks no dispatcher, and it flushes the rewrite rules when their fingerprint changed or one of them is missing. `Kernel::handle()` on `template_redirect` is the only front dispatcher.
- WordPress's rewrite rule is only the trigger: the route runs when WordPress matched that rule for this plugin, never because a query variable names it, and Symfony takes the captures from the path.
- Access is the action's `#[Auth]`. A public `POST` still needs the nonce unless the action also declares `#[Csrf(disabled: true)]`.
- Front routes need pretty permalinks; the `permalink-structure` diagnostic warns on plain permalinks.

## Callbacks outside the kernel

An `admin_post_*` or `wp_ajax_*` handler, a menu callback, a shortcode or a filter that returns domain data names a domain action that carries `#[Auth]` and asks `Security\WpCallbackGate`:

```php
$this->on('admin_post_acme_approve', static function (): void {
    static::get(WpCallbackGate::class)->enforce(NoteActions::class, 'approve', WpSurface::Admin, ['POST']);
    // ... runs only on a grant
});
$this->shortcode('acme_notes', static fn (): string => static::get(WpCallbackGate::class)
    ->isGranted(NoteActions::class, 'list', WpSurface::Front) ? render_notes() : '');
```

- `enforce($controller, $action, $surface, $methods, $nonceOnSafeMethod = null)` answers `405` for a method outside the list, then ends a refusal with `wp_die()` (`401`, `403`). For an action that checks CSRF with a safe method in the list, pass `nonceOnSafeMethod` explicitly (`false` for a page that only renders), or it throws `LogicException`.
- `isGranted($controller, $action, $surface)` answers `false`, so the callback returns its empty value.
- `decide(...)` returns the framework's `AccessOutcome` without ending the request.
- A GET action link is built with `WpNonceVerifier::actionUrl($url, $tokenId)` and enforced with `nonceOnSafeMethod: true`.

The library gates the user callbacks it registers the same way: `PrivacyRegistrar` runs a personal-data exporter or eraser only when the gate grants it, and `SettingsPageRegistrar` checks the mapped capability on the `options.php` save and gates the page callback ([Definitions and settings](../../../how-to/wordpress/settings)). `WpCallbackGate` decides no REST request: serve REST data from a route of the kernel, not from a `register_rest_field()` callback.
