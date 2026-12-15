---
title: 'Coming from Laravel'
---

# Coming from Laravel

How the concepts a Laravel developer knows map to each library. Each library fills only its own section. Related: [Documentation minimum](./documentation-minimum), [PHP Libraries](../).

## ui

`middag-io/ui` has no Laravel API: it describes pages as JSON and never renders, routes or validates. A Laravel developer who knows Inertia will recognise most of the wire, because the first-party client, `@middag-io/react`, reads it over Inertia. The client choice is [UI-003](https://github.com/middag-io/middag-php-ui/blob/main/docs/decisions/UI-003-first-party-client-stack.md); the contracts do not assume it.

| Laravel and Inertia | In `middag-io/ui` | What differs |
| ------------------- | ----------------- | ------------ |
| `Inertia::render('Page', $props)` | A `PageContract`, built by `PageBuilder` or `CrudBuilder`, is the page prop the renderer sends. | `ui` only builds the value object; the Inertia response is `middag-io/framework`'s renderer or a host adapter's. The page is a typed contract (meta, regions, blocks), published as JSON Schema, not free-form props. |
| Shared data (`HandleInertiaRequests::share()`) | `SharedProps`: `auth`, `theme`, `flash`, `errors`, `csrfToken`, `locale`, `scope`, `navigation`. | The typed slots are strict and published in `schema/shared-props.json`; the root stays open for a host's or a plugin's own keys. |
| `$errors` and error bags | `FormErrors`, and `FormErrorBags` when the request carried `X-Inertia-Error-Bag`. | A field error may be a string or a `FieldMessage` with a translation key; `_` holds form-level errors. `ui` validates nothing: the server fills the map. |
| Session flash | `FlashMessages`: a non-empty list of strings per level (`success`, `error`, `info`, `warning`). | The text is data: `ui` neither escapes nor interprets it, and drops a non-string value instead of casting it. |
| `__('key', ['count' => 3])` | `Translatable`: `{key, domain, params?}`. | `params` are keyed by the bare name (`count`), not `:count`; `ui` resolves no translation. |
| Deferred props (`Inertia::defer()`) | The `deferred` flag of a block, or `meta.lazyProp` with `meta.whenVisible`. | They are renderer-neutral loading hints on a block; a client that does not support one renders the block as usual. |

**Escaping.** Blade escapes output by default; `ui` escapes nothing. Escaping on screen belongs to the client and the host templates, and `markdown_panel` content is trusted HTML. See [Security](https://github.com/middag-io/middag-php-ui/blob/main/API-STABILITY.md#security).

**Static points.** `ui` has no static mutable state: the builders' static factories return new instances, and the value objects are immutable.

## framework

The rule: a Laravel name in `middag-io/framework` means the Laravel behaviour, or the difference is listed here. Where a record lists no difference, the behaviour is Laravel's.

| API | What is the same | What differs | Record |
| --- | ---------------- | ------------ | ------ |
| Facade | `swap()`, `getFacadeAccessor()`, the per-class `$cached` switch; a swapped instance is what later resolutions return. | Only facade accessors can be swapped, and `swap()` checks the type. `getFacadeAccessor()` is `public static`. No Mockery helpers. Clearing a swap restores the accessor. A slot that already holds another container is cleared and rebound, with a warning. | [FW-022](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-022-container-discovery-and-facades.md) |
| `FormRequest` | `AbstractFormRequest::input()` merges query and body, the body wins; trim then `''` to `null`, except password fields. | Rules are Symfony constraints. Authorization is `#[Auth]` on the action, with no `authorize()`. A failure is a 422 body or an Inertia flash and a 303 back, with no `$redirect` properties. Files are not part of the input. Normalization is scoped to `input()`, not global middleware. | [FW-019](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-019-argument-resolution-and-input.md) |
| `validated()` | Returns only the declared fields. | A failure throws `MiddagValidationException`. | [FW-019](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-019-argument-resolution-and-input.md) |
| Flash with redirect | A message is one-shot: read once, then gone. | The flash is Symfony's `FlashBag`: `add()` appends. `AbstractController::flash()` writes it. Validation errors live in a separate store that survives one redirect. After PUT, PATCH and DELETE on an Inertia request the redirect is a 303. | [FW-021](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-021-session-flash-and-csrf.md), [FW-006](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-006-inertia-spa-bridge.md) |
| Model | Events, global and local scopes, casts, `newCollection()`. | Events fire in `save()` and `delete()`, and `updating` fires on every update (no dirty tracking). Soft delete and after-commit dispatch are not shipped. Casts have no object cache, and date casts return `DateTimeImmutable`. `addGlobalScope()` applies to subclasses, and a closure scope needs a string id. | [FW-013](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-013-repository-persistence-boundary.md) |
| `Collection` | `map()` and `filter()` keep keys, `each()` stops on `false`, `contains()` forms, `pluck()`. | Immutable, and a closed subset of Laravel's methods. The raw builder returns a list of arrays, not a collection of `stdClass`. | [FW-013](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-013-repository-persistence-boundary.md) |
| Route middleware | A class that acts before and after the action. | `#[Middleware]` takes class-strings, has no `$next`, no `only` or `except`, and runs in two phases around argument resolution. | [FW-001](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-001-psr15-http-kernel-boundary.md) |

**Static points**

State is per instance. Static mutable state exists only on a closed list, and each point has a reset or override seam:

- the Inertia configuration and its request-scoped shared props;
- the Model slot: the connection resolver, the cast container, the event dispatcher, the scopes and the listeners;
- the facade slot: the container, its resolved instances and its swaps;
- the host identity, the environment hint, the debug tracer and two caches derived from code.

An architecture test fails on any new static point, on a listed point that has left `src/`, and on a listed seam that is not a public static method. Each host product boots its own kernel and scopes the Model and facade slots with its own, so two products in one process never share them. See [FW-016](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-016-statics-as-a-bounded-exception.md).

## Moodle adapter

The rule: a Laravel name in `middag-io/moodle` does what Laravel's does, or the difference is written in [`API-STABILITY.md`](https://github.com/middag-io/middag-php-moodle/blob/main/API-STABILITY.md#static-entry-points). The adapter adds no Laravel API of its own; the facade and the Model are the framework's.

**Static points**

Moodle calls a plugin from `lib.php` callbacks, hooks, tasks and CLI scripts, which receive no container, so the adapter has a closed list of static entry points:

- the product kernel: `final class Kernel extends \Middag\Moodle\Runtime\Kernel`, whose static methods reach the instance of that product class only; a static call on the base throws;
- the product's facade base, which extends the framework's `AbstractFacade` and declares its own slot; the adapter ships no facade;
- `Support\Moodle`, a static aggregator that returns a fresh, stateless `*Support` wrapper per call, for procedural code.

Domain code is never required to use them: inside the container, inject the framework contract instead. See [MDL-026](https://github.com/middag-io/middag-php-moodle/blob/main/docs/decisions/MDL-026-container-boot-and-host-visibility.md).

## WordPress adapter

The rule: a Laravel name in `middag-io/wordpress` does what Laravel's does, or the difference is written in [`API-STABILITY.md`](https://github.com/middag-io/middag-php-wordpress/blob/main/API-STABILITY.md#facades-swap-and-the-model-slot). The adapter adds no Laravel API of its own; the facade and the Model are the framework's.

**Static points**

WordPress calls a plugin from hook callbacks, shortcodes, `uninstall.php` and WP-CLI commands, which receive no container, so the adapter has a closed list of static entry points:

- the plugin kernel: `final class Kernel extends \Middag\WordPress\Runtime\WpKernel`, whose static methods (`init()`, `get()`, `handle()`, `activate()`, `deactivate()`, `uninstall()`) reach the instance of that plugin class only; a static call on the base throws;
- the plugin's facade base, which extends the framework's `AbstractFacade` and declares its own slot, its hook facade in that slot, and its Model base with `OwnsModelSlot`; the adapter ships no facade;
- the `@api` classes of `Support\`, stateless static seams over WordPress functions.

`Kernel::get()` reads only facade accessors and the ids the plugin lists in `hostEntries()`. Domain code is never required to use them: inside the container, inject the framework contract instead. See [WP-011](https://github.com/middag-io/middag-php-wordpress/blob/main/docs/decisions/WP-011-runtime-container-events-and-facades.md).

## Demo application

`middag-io/demo-standalone` shows the Laravel-shaped APIs of the framework in one application that runs on the three targets. See [Demo Application](/framework/reference/demo-standalone/).

| Laravel | In the demo |
| ------- | ----------- |
| `FormRequest` with `rules()` | `CreateTicketRequest` extends `AbstractFormRequest` with a `rules()` array on `POST /api/tickets`; access is `#[Auth]` on the action, not `authorize()`. |
| Eloquent model | The models of `domain/Persistence/Model/` extend the abstract `HelpdeskModel`, on the framework's `Model`, with `$fillable`, `$hidden`, a global scope through `#[ScopedBy]` and a `CastsAttributes` cast. Only the repositories touch them; the rest of the domain receives entities. |
| Service provider and package discovery | `HelpdeskModule` registers `domain/`, which carries its own routes (`#[Route]`), translations and schema (`#[Table]`); each shell lists the module instead of a provider. |
| Facades | None in `domain/`: hooks come by injection of `HookManagerInterface`. Each host shell declares its own facade slot, because a plugin never uses the default one. |
| `queue:work` | `composer worker:consume` (`messenger:consume async scheduler_default`) on the standalone target; Moodle's cron or Action Scheduler on the hosts. |
| Task scheduling | `#[RecurringCommand(cron: '*/5 * * * *')]` on `SweepSlaCommand` and `#[RecurringCommand(every: '1 day')]` on `RemindStaleTicketsCommand`. |
| The Vite helper | The `InertiaConfiguration` of each host shell reads the Vite manifest of `ui/dist/` and renders the entry script and stylesheet tags under the plugin's URL. |
