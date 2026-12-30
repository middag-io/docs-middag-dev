---
title: 'wordpress adapter — Controller Bases'
---

# Controller Bases

Reference for the two controller bases in `middag-io/wordpress`. Backs [WP-001](https://github.com/middag-io/middag-php-wordpress/blob/main/docs/decisions/WP-001-wordpress-page-controller-base.md) (WordPress HTTP integration) and builds on [FW-014](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-014-segregated-controller-role-interfaces.md) (segregated controller role interfaces). The surfaces that dispatch to these controllers are in [Routing Surfaces](./routing-surfaces).

Neither base carries access code. Login, capabilities and CSRF are declared with the framework's `#[Auth]` and `#[Csrf]` and decided by the framework's access gate in the plugin's kernel. A controller needs no base at all: an attribute-routed REST controller or a page controller can be a plain class. The bases add helpers.

## Bases across the ecosystem

| Layer | Page-controller base | REST/API base | REST ↔ page |
| --- | --- | --- | --- |
| Framework | `Http\Controller\AbstractController` implements `ControllerInterface` | `AbstractApiController extends AbstractController` | REST extends page |
| Moodle adapter | `Http\Controller\AbstractController` implements `MoodleControllerInterface` | `AbstractApiController extends AbstractController` | REST extends page |
| WordPress adapter | `Http\Controller\AbstractWpController extends` the framework `AbstractController` | `Http\Controller\AbstractWpRestController` implements the framework `ContainerAwareInterface` | separate |

The framework `ControllerInterface` is the union of two role interfaces (`ContainerAwareInterface` and `RequestHandlingInterface`) and carries no host types, so a host base can implement one role without the other.

## Page base

`AbstractWpController` (`@api`, abstract) is the base for pages served through the admin and front surfaces. It inherits the framework `AbstractController` surface and its helpers (`redirect()`, `redirectToRoute()`, `redirectBack()`, `flash()`, `response()`, `container()`) and adds:

| Member | Behaviour |
| --- | --- |
| `render(string $component, array $props = []): Response` (protected) | the Inertia response of a component, built by the `InertiaAdapter` of the controller's subscribed services; returned, never emitted. Throws `LogicException` when no adapter is available |

```php
#[Auth(capabilities: ['notes.view'])]
final class NotesAdminController extends AbstractWpController
{
    public function __construct(private readonly NoteService $notes) {}

    #[Route('/notes', name: 'notes.index', methods: ['GET'])]
    public function index(): Response
    {
        return $this->render('Notes/Index', ['notes' => $this->notes->open()]);
    }
}
```

A capability inherited from an ancestor's `#[Auth]` is checked with that declaration's `instanceId` (none means a global check), never with the `instanceId` of a nearer declaration ([WP-005](https://github.com/middag-io/middag-php-wordpress/blob/main/docs/decisions/WP-005-capability-object-id-resolution.md)). WordPress has no Moodle-style context: for an object-scoped key of the capability map the `context` is ignored, and any other key is denied unless its `context` is `system` and its `instanceId` is `0`.

## REST base

`AbstractWpRestController` (`@api`, abstract) implements the framework `ContainerAwareInterface` and no other role. A class that extends it is autoconfigured with the plugin's container. Pair it with `RestControllerInterface` for listed routes, or use `#[Route]` on its actions.

| Member | Behaviour |
| --- | --- |
| `setContainer(ContainerInterface $container): ?ContainerInterface` | stores the container and returns the previous one; called by the container |
| `container(): ContainerInterface` (protected, final) | the stored container; `LogicException` when none was set |
| `getBody(Request $request): array` (protected) | the decoded JSON or form payload, or `[]` |
| `sanitizedText()`, `sanitizedKey()`, `sanitizedEmail()`, `sanitizedTextarea()`, `sanitizedHtml()` (protected) | one payload value through `sanitize_text_field()`, `sanitize_key()`, `sanitize_email()`, `sanitize_textarea_field()` or `wp_kses_post()`; each takes `(Request $request, string $key, string $default = '')` |
| `validateRequired(array $data, array $fields): ?WP_REST_Response` (protected) | `null` when every field is present and not blank, else `RestResponse::validationError()` |

The readers take the Symfony `Request` the action received, never `WP_REST_Request::get_param()`. For typed input, prefer `#[MapRequestPayload]` with a DTO that carries validation constraints.

`Http\Response\RestResponse` (`@api`) builds a `WP_REST_Response` for code that answers WordPress directly.

- **A success** (`success()`, `created()` and `paginated()`) is `{success: true, data, meta, message, errors}`: `errors` is always `null`, and `meta` has the page only in `paginated()`. `noContent()` is a `204` with no body.
- **An error** has the one form of every error of the plugin, `{success: false, error, message, request}`. `error` is the code, and `request` is the id of the request, the same as in the header `X-Request-Id` and in the log. `errors`, by field, and `detail` are there only when there is something to say.

| Method | Status | `error` | Also in the body |
| --- | --- | --- | --- |
| `validationError()` | 422 | `validation_failed` | `errors` |
| `unauthorized()` | 401 | `unauthorized` | `detail`, when given |
| `forbidden()` | 403 | `forbidden` | `detail`, when given |
| `notFound()` | 404 | `not_found` | |
| `conflict()` | 409 | `conflict` | `detail`, when given |
| `rateLimit()` | 429 | `rate_limited` | `detail`, and the header `Retry-After` |
| `internalError()` | 500 | `server_error` | |
| `error()` | 400, or the one given | the one given | `errors` and `detail`, when given |

The constants `RestResponse::ERR_*` hold these codes, which come from the framework's `ErrorCode` ([Exception Hierarchy](../../exception-hierarchy#how-the-kernel-maps-a-throwable)).

An action of the kernel returns an array, a `JsonSerializable` or a Symfony `Response`, never a `WP_REST_Response`; the same holds for the result of `validateRequired()`, so an action validates its input with `#[MapRequestPayload]` instead. Refusals of the gate and exceptions have the same form of error ([Routing Surfaces](./routing-surfaces#dispatch)).

## Why the bases do not share a parent

- A REST route is registered with WordPress and dispatched by `WpRestKernel`, which hands the converted request to the plugin's framework kernel. A REST controller has no use for the page lifecycle (request role, redirects, flash) of `AbstractController`.
- The framework role interfaces let a REST base compose a single role, the container, without faking the page lifecycle.
